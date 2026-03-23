# Porting MiroFish to Elixir

This document outlines how MiroFish's multi-agent AI prediction engine could be ported from its current Python/Flask + Vue 3 stack to an Elixir-based backend while preserving the existing frontend and external service integrations.

## Why Elixir?

MiroFish's architecture involves long-running simulations with thousands of concurrent agents, real-time status polling, subprocess-based IPC, and thread-safe task management — all areas where Elixir and the BEAM VM excel:

- **Massive concurrency**: BEAM processes are lightweight (~2KB each), making it natural to model each simulated agent as its own process rather than relying on thread pools or subprocesses.
- **Fault tolerance**: OTP supervisors can restart crashed agent processes without taking down the system, replacing the manual error-handling and retry logic currently spread across services.
- **Real-time communication**: Phoenix Channels and LiveView replace the current polling-based async task pattern with push-based WebSocket updates.
- **Built-in distribution**: Simulations can span multiple nodes out of the box via Erlang distribution, without custom IPC protocols.

---

## Architecture Mapping

### Current Stack → Elixir Equivalents

| Python/Flask Component | Elixir Equivalent | Notes |
|------------------------|-------------------|-------|
| Flask (web framework) | Phoenix Framework | Routes, controllers, JSON API |
| Flask Blueprints | Phoenix Router scopes | `/api/graph`, `/api/simulation`, `/api/report` |
| `threading.Thread` for async tasks | `Task.async` / GenServer | OTP processes replace threads |
| `TaskManager` singleton with locks | GenServer + ETS | No locks needed — message passing is inherently serialized |
| `SimulationRunner` subprocess + IPC | Supervised GenServer tree | Each simulation is a process tree |
| `SimulationIPCClient` (JSON pipes) | Direct message passing | Eliminates IPC serialization overhead |
| OpenAI SDK (`openai` Python) | Tesla/Req HTTP client | OpenAI-compatible REST calls |
| Zep Cloud SDK | Tesla/Req HTTP client | REST API wrapper |
| CAMEL-AI OASIS library | Custom Elixir implementation or Python interop | See "OASIS Simulation" section |
| PyMuPDF (PDF parsing) | Elixir ports or NIFs wrapping a C library | Or call Python via Port |
| Pydantic models | Ecto embedded schemas | Validation and casting |
| `python-dotenv` | Application config + `runtime.exs` | Mix config system |
| `logging` module | Elixir `Logger` | Built-in, structured logging |
| File-based JSON persistence | Ecto + SQLite/Postgres or file-based | See "Data Persistence" section |
| `flask-cors` | `CORSPlug` | Plug middleware |
| `concurrently` (npm) | Phoenix serves API; frontend separate | Or use Bandit/Cowboy for static |

---

## Project Structure

```
mirofish_elixir/
├── lib/
│   ├── mirofish/
│   │   ├── application.ex          # OTP Application (supervision tree root)
│   │   ├── repo.ex                 # Ecto Repo (if using database)
│   │   │
│   │   ├── graph/                  # Knowledge graph domain
│   │   │   ├── project.ex          # Project schema + context
│   │   │   ├── ontology_generator.ex
│   │   │   ├── graph_builder.ex    # Zep API integration
│   │   │   ├── text_processor.ex
│   │   │   └── file_parser.ex
│   │   │
│   │   ├── simulation/             # Simulation domain
│   │   │   ├── manager.ex          # SimulationManager GenServer
│   │   │   ├── runner.ex           # SimulationRunner GenServer
│   │   │   ├── agent_process.ex    # Individual agent as a process
│   │   │   ├── agent_supervisor.ex # DynamicSupervisor for agents
│   │   │   ├── profile_generator.ex
│   │   │   ├── config_generator.ex
│   │   │   └── platform/
│   │   │       ├── twitter.ex
│   │   │       └── reddit.ex
│   │   │
│   │   ├── report/                 # Report generation domain
│   │   │   ├── react_agent.ex      # ReACT reasoning loop
│   │   │   ├── report_logger.ex
│   │   │   └── chat.ex
│   │   │
│   │   ├── zep/                    # Zep Cloud client
│   │   │   ├── client.ex           # HTTP wrapper
│   │   │   ├── tools.ex            # SearchResult, InsightForge, etc.
│   │   │   ├── paging.ex           # Cursor-based pagination
│   │   │   └── entity_reader.ex
│   │   │
│   │   ├── llm/                    # LLM integration
│   │   │   ├── client.ex           # OpenAI-compatible API client
│   │   │   └── response_parser.ex  # JSON extraction, <think> stripping
│   │   │
│   │   ├── tasks/                  # Async task tracking
│   │   │   ├── task_manager.ex     # GenServer replacing TaskManager
│   │   │   └── task.ex             # Task schema
│   │   │
│   │   └── uploads/                # File management
│   │       └── storage.ex
│   │
│   └── mirofish_web/
│       ├── endpoint.ex             # Phoenix Endpoint
│       ├── router.ex               # Route definitions
│       ├── channels/
│       │   ├── user_socket.ex
│       │   ├── task_channel.ex     # Real-time task progress
│       │   └── simulation_channel.ex
│       └── controllers/
│           ├── graph_controller.ex
│           ├── simulation_controller.ex
│           └── report_controller.ex
│
├── config/
│   ├── config.exs                  # Compile-time config
│   ├── dev.exs
│   ├── prod.exs
│   └── runtime.exs                 # Runtime config (env vars)
│
├── test/
│   ├── mirofish/
│   └── mirofish_web/
│
├── mix.exs                         # Project definition
├── Dockerfile
└── docker-compose.yml
```

---

## Key Porting Details

### 1. Async Task Pattern → GenServer + Phoenix Channels

The current architecture uses a `TaskManager` singleton with Python threads and client-side polling. Elixir replaces this entirely:

**Current (Python):**
```python
# Start async work
task_id = task_manager.create_task("graph_build")
thread = threading.Thread(target=build_graph, args=(task_id,))
thread.start()
return {"task_id": task_id}

# Client polls every 2 seconds
# GET /api/graph/task/{task_id}
```

**Elixir equivalent:**
```elixir
defmodule Mirofish.Tasks.TaskManager do
  use GenServer

  def start_task(task_type, work_fn) do
    task_id = UUID.uuid4()
    GenServer.cast(__MODULE__, {:start, task_id, task_type, work_fn})
    {:ok, task_id}
  end

  def get_status(task_id) do
    GenServer.call(__MODULE__, {:status, task_id})
  end

  # Internal: spawns a monitored Task process
  def handle_cast({:start, task_id, task_type, work_fn}, state) do
    task = Task.Supervisor.async_nolink(Mirofish.TaskSupervisor, fn ->
      work_fn.(task_id)
    end)
    {:noreply, Map.put(state, task_id, %{type: task_type, ref: task.ref, progress: 0})}
  end
end
```

**Push-based progress via Phoenix Channels:**
```elixir
# Instead of polling, broadcast progress updates
defmodule MirofishWeb.TaskChannel do
  use Phoenix.Channel

  def join("task:" <> task_id, _params, socket) do
    {:ok, assign(socket, :task_id, task_id)}
  end
end

# From anywhere in the application:
MirofishWeb.Endpoint.broadcast("task:#{task_id}", "progress", %{
  progress: 45,
  message: "Building graph edges..."
})
```

This eliminates the polling loop on the frontend and reduces latency. The existing REST endpoints can be kept for backward compatibility alongside Channels.

### 2. Simulation Engine → OTP Process Tree

The current simulation uses Python subprocesses with JSON-based IPC (`simulation_ipc.py`). In Elixir, each simulation becomes a supervised process tree:

```
SimulationSupervisor (DynamicSupervisor)
└── Simulation_abc123 (GenServer - coordinates rounds)
    ├── TwitterPlatform (GenServer)
    │   ├── Agent_1 (GenServer)
    │   ├── Agent_2 (GenServer)
    │   └── ... (up to 1000+)
    └── RedditPlatform (GenServer)
        ├── Agent_1 (GenServer)
        ├── Agent_2 (GenServer)
        └── ...
```

```elixir
defmodule Mirofish.Simulation.Runner do
  use GenServer

  def start_link(%{simulation_id: id} = opts) do
    GenServer.start_link(__MODULE__, opts, name: via(id))
  end

  def handle_cast(:run_round, %{round: n, max_rounds: max} = state) when n < max do
    # Fan out to all agents concurrently
    tasks = for agent <- state.agents do
      Task.async(fn -> Agent.act(agent, state.environment) end)
    end

    actions = Task.await_many(tasks, :timer.minutes(5))

    # Broadcast round results
    MirofishWeb.Endpoint.broadcast("simulation:#{state.id}", "round_complete", %{
      round: n,
      actions: actions
    })

    {:noreply, %{state | round: n + 1}}
  end
end
```

**Benefits over subprocess approach:**
- No JSON serialization overhead for IPC — direct message passing
- Agent crashes are isolated and auto-restarted by supervisors
- Pause/resume is trivial — send messages to the GenServer
- Memory is shared within the BEAM, not duplicated across processes

### 3. OASIS Library Interop

CAMEL-AI OASIS (`camel-oasis`) is a Python-only library with no Elixir equivalent. Three strategies:

#### Option A: Elixir Port (Recommended for Production)

Run OASIS as a long-lived Python process communicating via Erlang Ports:

```elixir
defmodule Mirofish.Simulation.OasisPort do
  use GenServer

  def init(_) do
    port = Port.open({:spawn, "python3 -u oasis_bridge.py"}, [
      :binary, :exit_status, {:packet, 4}
    ])
    {:ok, %{port: port, pending: %{}}}
  end

  def handle_call({:run_simulation, config}, from, state) do
    ref = make_ref()
    msg = Jason.encode!(%{command: "run", config: config, ref: inspect(ref)})
    Port.command(state.port, msg)
    {:noreply, put_in(state.pending[ref], from)}
  end

  def handle_info({port, {:data, data}}, %{port: port} = state) do
    %{"ref" => ref, "result" => result} = Jason.decode!(data)
    GenServer.reply(state.pending[ref], {:ok, result})
    {:noreply, update_in(state.pending, &Map.delete(&1, ref))}
  end
end
```

This is the path of least resistance — it reuses existing OASIS code while the rest of the system benefits from Elixir.

#### Option B: Full Elixir Reimplementation

Rewrite the agent behavior, platform simulation, and action models in Elixir. This is substantial work but yields the best performance and integration:

- Agent personas → Elixir structs with behavior modules
- Platform actions → Pattern-matched message handlers
- LLM-driven decisions → Async HTTP calls from each agent process

#### Option C: NIF Binding (Not Recommended)

Calling Python via NIFs risks scheduler blocking and crashes that can take down the entire BEAM. Avoid this approach.

### 4. LLM Client

The current `LLMClient` wraps the OpenAI SDK. In Elixir, use a lightweight HTTP client:

```elixir
defmodule Mirofish.LLM.Client do
  @moduledoc "OpenAI-compatible LLM client"

  def chat(messages, opts \\ []) do
    config = Application.get_env(:mirofish, :llm)

    body = %{
      model: opts[:model] || config[:model],
      messages: messages,
      temperature: opts[:temperature] || 0.7,
      max_tokens: opts[:max_tokens] || 4096
    }

    body =
      if opts[:json_response],
        do: Map.put(body, :response_format, %{type: "json_object"}),
        else: body

    Req.post!(config[:base_url] <> "/chat/completions",
      json: body,
      headers: [{"authorization", "Bearer #{config[:api_key]}"}],
      receive_timeout: 120_000
    ).body
    |> get_in(["choices", Access.at(0), "message", "content"])
    |> strip_think_tags()
  end

  def chat_json(messages, opts \\ []) do
    messages
    |> chat(Keyword.put(opts, :json_response, true))
    |> Jason.decode!()
  end

  defp strip_think_tags(text) do
    Regex.replace(~r/<think>.*?<\/think>/s, text, "")
  end
end
```

### 5. Zep Cloud Integration

The Zep Python SDK becomes a thin HTTP client module. Zep's API is REST-based, so no SDK is needed:

```elixir
defmodule Mirofish.Zep.Client do
  def create_graph(name) do
    post("/graphs", %{name: name})
  end

  def add_episodes(graph_id, episodes) do
    post("/graphs/#{graph_id}/episodes", %{episodes: episodes})
  end

  def get_nodes(graph_id, opts \\ []) do
    get("/graphs/#{graph_id}/nodes", query: opts)
  end

  def get_edges(graph_id, opts \\ []) do
    get("/graphs/#{graph_id}/edges", query: opts)
  end

  # Cursor-based pagination (replacing zep_paging.py)
  def fetch_all(fetch_fn, opts \\ []) do
    max_items = Keyword.get(opts, :max_items, 2000)
    do_fetch_all(fetch_fn, nil, [], max_items)
  end

  defp do_fetch_all(_fetch_fn, _cursor, acc, max) when length(acc) >= max, do: acc
  defp do_fetch_all(fetch_fn, cursor, acc, max) do
    case fetch_fn.(cursor) do
      %{"items" => [], "next_cursor" => nil} -> acc
      %{"items" => items, "next_cursor" => next} ->
        do_fetch_all(fetch_fn, next, acc ++ items, max)
    end
  end

  defp post(path, body), do: request(:post, path, json: body)
  defp get(path, opts), do: request(:get, path, opts)

  defp request(method, path, opts) do
    config = Application.get_env(:mirofish, :zep)
    Req.request!(
      method: method,
      url: config[:base_url] <> path,
      headers: [{"authorization", "Api-Key #{config[:api_key]}"}]
    ) |> then(& &1.body)
  end
end
```

### 6. ReACT Report Agent

The ReACT loop (`report_agent.py`, ~2570 lines) maps naturally to a recursive Elixir function:

```elixir
defmodule Mirofish.Report.ReactAgent do
  @max_tool_calls 5

  def generate(simulation_id, graph_id) do
    plan = plan_sections(simulation_id)

    sections =
      Enum.map(plan, fn section ->
        {section.title, generate_section(section, graph_id, 0)}
      end)

    compile_report(sections)
  end

  defp generate_section(section, graph_id, tool_calls)
       when tool_calls >= @max_tool_calls do
    synthesize(section)
  end

  defp generate_section(section, graph_id, tool_calls) do
    case reason(section) do
      {:tool_call, tool, args} ->
        result = execute_tool(tool, args, graph_id)
        section = append_observation(section, result)
        generate_section(section, graph_id, tool_calls + 1)

      {:final_answer, content} ->
        content
    end
  end

  defp execute_tool(:search, args, graph_id) do
    Mirofish.Zep.Tools.search(graph_id, args.query)
  end

  defp execute_tool(:insight_forge, args, graph_id) do
    Mirofish.Zep.Tools.insight_forge(graph_id, args.query)
  end

  # ... panorama, interview
end
```

### 7. File Parsing

PDF parsing requires calling into a C or Python library. Options:

```elixir
# Option A: Shell out to Python (simplest)
defmodule Mirofish.Uploads.FileParser do
  def extract_text(path) do
    case Path.extname(path) do
      ext when ext in [".txt", ".md", ".markdown"] ->
        File.read!(path)

      ".pdf" ->
        {output, 0} = System.cmd("python3", ["-c", """
        import fitz
        doc = fitz.open('#{path}')
        print('\\n'.join(page.get_text() for page in doc))
        """])
        output
    end
  end

  def split_into_chunks(text, chunk_size \\ 500, overlap \\ 50) do
    text
    |> String.graphemes()
    |> Enum.chunk_every(chunk_size, chunk_size - overlap, :discard)
    |> Enum.map(&Enum.join/1)
  end
end

# Option B: Use an Elixir PDF library (e.g., pdf2text NIF)
```

### 8. Data Persistence

The current system uses JSON files on disk. Two paths forward:

#### Keep File-Based (Minimal Change)
```elixir
defmodule Mirofish.Uploads.Storage do
  @base_path "uploads"

  def save_project(%Project{} = project) do
    path = Path.join([@base_path, "projects", project.id, "project.json"])
    File.mkdir_p!(Path.dirname(path))
    File.write!(path, Jason.encode!(project))
  end

  def load_project(id) do
    Path.join([@base_path, "projects", id, "project.json"])
    |> File.read!()
    |> Jason.decode!(keys: :atoms)
    |> then(&struct(Project, &1))
  end
end
```

#### Migrate to Ecto + SQLite/Postgres (Recommended)
```elixir
defmodule Mirofish.Graph.Project do
  use Ecto.Schema
  import Ecto.Changeset

  @primary_key {:id, :string, autogenerate: false}
  schema "projects" do
    field :name, :string
    field :status, Ecto.Enum, values: [:created, :ontology_generated, :graph_building, :graph_completed, :failed]
    field :ontology, :map
    field :analysis_summary, :string
    field :graph_id, :string
    field :simulation_requirement, :string
    field :total_text_length, :integer, default: 0
    timestamps()
  end
end
```

Using Ecto adds query capabilities, migrations, and transactional safety that the current JSON approach lacks.

### 9. Configuration

```elixir
# config/runtime.exs
config :mirofish, :llm,
  api_key: System.fetch_env!("LLM_API_KEY"),
  base_url: System.get_env("LLM_BASE_URL", "https://api.openai.com/v1"),
  model: System.get_env("LLM_MODEL_NAME", "gpt-4o-mini")

config :mirofish, :zep,
  api_key: System.fetch_env!("ZEP_API_KEY")

config :mirofish, :simulation,
  default_max_rounds: String.to_integer(System.get_env("OASIS_DEFAULT_MAX_ROUNDS", "10")),
  twitter_actions: ~w(CREATE_POST LIKE_POST REPOST FOLLOW DO_NOTHING QUOTE_POST),
  reddit_actions: ~w(LIKE_POST DISLIKE_POST CREATE_POST CREATE_COMMENT DO_NOTHING FOLLOW)

config :mirofish, :report_agent,
  max_tool_calls: 5,
  max_reflection_rounds: 2,
  temperature: 0.5
```

---

## Supervision Tree

```
Application
├── Mirofish.Repo (if using Ecto)
├── Mirofish.Tasks.TaskManager (GenServer — tracks async task state)
├── Mirofish.Tasks.TaskSupervisor (Task.Supervisor — runs async work)
├── Mirofish.Simulation.Supervisor (DynamicSupervisor — simulation trees)
├── MirofishWeb.Endpoint (Phoenix — HTTP + WebSocket)
└── MirofishWeb.PubSub (Phoenix.PubSub — broadcast infrastructure)
```

---

## Migration Strategy

A phased approach minimizes risk and allows incremental validation:

### Phase 1: API Shell + Task System
- Set up Phoenix project with matching REST routes
- Implement `TaskManager` GenServer and Phoenix Channels
- Wire up the existing Vue frontend to the new API
- Keep Python OASIS running via Erlang Ports

### Phase 2: Core Services
- Port `LLMClient`, `ZepClient`, `FileParser`
- Implement `OntologyGenerator`, `GraphBuilderService`
- Port `ProjectManager` (file-based or Ecto)
- Port `EntityReader` and profile/config generators

### Phase 3: Simulation Engine
- Build agent process tree with `DynamicSupervisor`
- Port platform logic (Twitter/Reddit action models)
- Replace subprocess IPC with direct BEAM messaging
- Or keep OASIS via Port and wrap it in GenServer

### Phase 4: Report Agent + Chat
- Port ReACT reasoning loop
- Port Zep tools (search, insight_forge, panorama, interview)
- Implement streaming chat via Phoenix Channels

### Phase 5: Production Hardening
- Add telemetry and metrics (`:telemetry` + Prometheus)
- Implement rate limiting for LLM calls
- Add connection pooling for HTTP clients
- Deploy with releases (`mix release`) instead of `mix run`

---

## Dependencies (mix.exs)

```elixir
defp deps do
  [
    # Web
    {:phoenix, "~> 1.7"},
    {:phoenix_live_view, "~> 1.0"},        # Optional: for admin dashboard
    {:bandit, "~> 1.0"},                    # HTTP server
    {:cors_plug, "~> 3.0"},

    # HTTP client
    {:req, "~> 0.5"},

    # JSON
    {:jason, "~> 1.4"},

    # Database (optional, if migrating from file-based)
    {:ecto_sql, "~> 3.11"},
    {:ecto_sqlite3, "~> 0.17"},            # Or {:postgrex, "~> 0.19"}

    # Utilities
    {:uuid, "~> 1.1"},

    # Testing
    {:mox, "~> 1.1", only: :test},

    # Observability
    {:telemetry_metrics, "~> 1.0"},
    {:telemetry_poller, "~> 1.0"}
  ]
end
```

---

## What You Gain

| Concern | Python/Flask | Elixir/Phoenix |
|---------|-------------|----------------|
| Concurrent agents | Thread pool or subprocesses | Millions of lightweight processes |
| Fault tolerance | Try/except, manual recovery | Supervisor auto-restart |
| Real-time updates | Client-side polling | Phoenix Channels (WebSocket push) |
| Task isolation | Shared memory + locks | Isolated process heaps, no locks |
| Horizontal scaling | Multiple Docker containers | Erlang distribution across nodes |
| Hot code upgrades | Restart required | Hot code loading via releases |
| Simulation IPC | JSON over pipes | Native message passing |
| Memory per agent | ~1-10 MB (Python process) | ~2 KB (BEAM process) |

## What You Lose

- **OASIS library**: No Elixir equivalent exists; requires reimplementation or Python interop via Ports
- **Python ML ecosystem**: Libraries like PyMuPDF, charset-normalizer have no Elixir equivalents — use Ports/NIFs
- **Team familiarity**: Elixir/OTP has a steeper learning curve for teams without functional programming experience
- **LLM SDK ecosystem**: Python has first-class SDKs from all LLM providers; Elixir requires HTTP-level integration (though OpenAI-compatible APIs make this straightforward)
