# blood-agent — agent guide

Application-layer building blocks for agents written in Blood: agent loop, tool registry, memory, RAG retrieval and DAG workflows — one package, exported by module.

## Rules for AI agents using this package
- Namespace per module: `blood_agent.<module>`. No imports; call qualified names.
- Zero dependencies. Minimum Blood version: 0.0.21 (tested 0.0.21 / 0.0.22, pre-alpha). Deterministic, no hidden state.
- Counter variables need types: `let i: i64 = 0` (else `untyped_literal`).
- String interpolation `"${expr}"`; no `+` concatenation, use `push`.
- Verify with `blood test` — inline tests are the specification.
- Install: `blood pkg add github:monikalnbo/blood-agent@v0.1.0`.
- License APACHENC-1.0 source-available.

## Module index (find functions by module, then by name)
| `blood_agent.agent` | `agent.blood` | 38 public items |
| `blood_agent.tools` | `tools.blood` | 38 public items |
| `blood_agent.memory` | `memory.blood` | 39 public items |
| `blood_agent.rag` | `rag.blood` | 19 public items |
| `blood_agent.workflow` | `workflow.blood` | 22 public items |

## Public API by module

### `blood_agent.agent`

- `pub enum Role`
- `pub fn Role.name(role: Role) -> str`
- `pub struct Message`
- `pub fn Message.system(content: str) -> Message`
- `pub fn Message.user(content: str) -> Message`
- `pub fn Message.assistant(content: str) -> Message`
- `pub fn Message.tool_call(content: str, tool_name: str, tool_args: str) -> Message`
- `pub fn Message.tool_result(tool_name: str, content: str) -> Message`
- `pub fn Message.render(message: Message) -> str`
- `pub enum ModelOutput`
- `pub fn ModelOutput.answer(text: str) -> ModelOutput { ModelOutput.Answer(text.clone()) }`
- `pub fn ModelOutput.call(tool_name: str, tool_args: str) -> ModelOutput`
- `pub enum ToolOutcome`
- `pub fn ToolOutcome.ok(text: str) -> ToolOutcome { ToolOutcome.Ok(text.clone()) }`
- `pub fn ToolOutcome.error(text: str) -> ToolOutcome { ToolOutcome.Error(text.clone()) }`
- `pub fn ToolOutcome.is_ok(outcome: ToolOutcome) -> bool`
- `pub fn ToolOutcome.text(outcome: ToolOutcome) -> str`
- `pub enum StopReason`
- `pub fn StopReason.name(reason: StopReason) -> str`
- `pub enum StepResult`
- `pub fn StepResult.is_stopped(result: StepResult) -> bool`
- `pub struct Config`
- `pub fn Config.default() -> Config`
- `pub fn Config.new(max_steps: u64, max_retries: u64, backoff_base_ms: u64) -> Config`
- `pub fn Config.backoff_ms(config: Config, attempt: u64) -> u64`
- `pub struct ToolSpec`
- `pub struct Agent`
- `pub fn Agent.new(config: Config) -> Agent`
- `pub fn Agent.with_system(config: Config, system_prompt: str) -> Agent`
- `pub fn Agent.register_tool(mut agent: Agent, name: str, description: str) -> bool`
- `pub fn Agent.has_tool(agent: Agent, name: str) -> bool`
- `pub fn Agent.tool_names(agent: Agent) -> Vec<str>`
- `pub fn Agent.push_user(mut agent: Agent, content: str)`
- `pub fn Agent.history_len(agent: Agent) -> u64 { agent.history.len() }`
- `pub fn Agent.is_stopped(agent: Agent) -> bool { agent.stopped.is_some() }`
- `pub fn Agent.transcript(agent: Agent) -> str`
- `pub fn Agent.step(mut agent: Agent, output: ModelOutput, handler: (str, str) -> ToolOutcome) -> StepResult`
- `pub fn Agent.run(mut agent: Agent, model: (Vec<Message>) -> ModelOutput, handler: (str, str) -> ToolOutcome) -> StopReason`

### `blood_agent.tools`

- `pub enum TypeTag`
- `pub fn TypeTag.name(tag: TypeTag) -> str`
- `pub struct Param`
- `pub fn Param.required(name: str, type_tag: TypeTag, description: str) -> Param`
- `pub fn Param.optional(name: str, type_tag: TypeTag, description: str) -> Param`
- `pub fn Param.describe(param: Param) -> str`
- `pub struct Tool`
- `pub fn Tool.new(name: str, description: str) -> Tool`
- `pub fn Tool.add_param(mut tool: Tool, param: Param) -> bool`
- `pub fn Tool.param(tool: Tool, name: str) -> Option<Param>`
- `pub fn Tool.describe(tool: Tool) -> str`
- `pub struct Arg`
- `pub fn Arg.text(name: str, value: str) -> Arg`
- `pub fn Arg.integer(name: str, value: i64) -> Arg`
- `pub fn Arg.number(name: str, value: f64) -> Arg`
- `pub fn Arg.bool(name: str, value: bool) -> Arg`
- `pub fn arg_value(args: Vec<Arg>, name: str) -> Option<str>`
- `pub enum ValidationKind`
- `pub fn ValidationKind.name(kind: ValidationKind) -> str`
- `pub struct ValidationError`
- `pub fn ValidationError.describe(error: ValidationError) -> str`
- `pub fn validate(tool: Tool, args: Vec<Arg>) -> Option<ValidationError>`
- `pub enum ToolResult`
- `pub fn ToolResult.ok(text: str) -> ToolResult { ToolResult.Ok(text.clone()) }`
- `pub fn ToolResult.error(text: str) -> ToolResult { ToolResult.Error(text.clone()) }`
- `pub fn ToolResult.is_ok(result: ToolResult) -> bool`
- `pub fn ToolResult.text(result: ToolResult) -> str`
- `pub fn ToolResult.render(result: ToolResult) -> str`
- `pub struct Registry`
- `pub fn Registry.new() -> Registry { Registry { tools: [] } }`
- `pub fn Registry.register(mut registry: Registry, tool: Tool) -> bool`
- `pub fn Registry.contains(registry: Registry, name: str) -> bool`
- `pub fn Registry.lookup(registry: Registry, name: str) -> Option<Tool>`
- `pub fn Registry.len(registry: Registry) -> u64 { registry.tools.len() }`
- `pub fn Registry.list_names(registry: Registry) -> Vec<str>`
- `pub fn Registry.describe_all(registry: Registry) -> str`
- `pub fn Registry.validate_call(registry: Registry, name: str, args: Vec<Arg>) -> Option<ValidationError>`
- `pub fn Registry.call(registry: Registry, name: str, args: Vec<Arg>, handler: (str, Vec<Arg>) -> ToolResult) -> ToolResult`

### `blood_agent.memory`

- `pub struct Message`
- `pub fn Message.new(role: str, content: str) -> Message`
- `pub fn Message.is_system(m: Message) -> bool { m.role == "system" }`
- `pub struct History`
- `pub fn History.new() -> History`
- `pub fn History.push(mut h: History, role: str, content: str)`
- `pub fn History.push_message(mut h: History, m: Message)`
- `pub fn History.len(h: History) -> u64 { h.messages.len() }`
- `pub fn History.is_empty(h: History) -> bool { h.messages.is_empty() }`
- `pub fn History.clear(mut h: History) { h.messages.clear() }`
- `pub fn History.get(h: History, i: u64) -> Option<Message>`
- `pub fn History.messages(h: History) -> Vec<Message>`
- `pub fn History.total_chars(h: History) -> u64`
- `pub fn History.truncate_count(mut h: History, keep_recent: u64) -> u64`
- `pub fn History.truncate_chars(mut h: History, max_chars: u64) -> u64`
- `pub fn History.summarize(h: History) -> str`
- `pub fn History.compact(mut h: History, keep_recent: u64) -> bool`
- `pub struct KvMemory`
- `pub fn KvMemory.new() -> KvMemory`
- `pub fn KvMemory.set(mut kv: KvMemory, key: str, value: str)`
- `pub fn KvMemory.get(kv: KvMemory, key: str) -> Option<str>`
- `pub fn KvMemory.contains(kv: KvMemory, key: str) -> bool`
- `pub fn KvMemory.delete(mut kv: KvMemory, key: str) -> bool`
- `pub fn KvMemory.keys(kv: KvMemory) -> Vec<str>`
- `pub fn KvMemory.len(kv: KvMemory) -> u64 { kv.pairs.len() }`
- `pub fn KvMemory.is_empty(kv: KvMemory) -> bool { kv.pairs.is_empty() }`
- `pub fn KvMemory.clear(mut kv: KvMemory) { kv.pairs.clear() }`
- `pub fn dot(a: Vec<f64>, b: Vec<f64>) -> f64`
- `pub fn norm(a: Vec<f64>) -> f64 { sqrt(dot(a, a)) }`
- `pub fn cosine(a: Vec<f64>, b: Vec<f64>) -> f64`
- `pub struct MemoryEntry`
- `pub struct ScoredMemory`
- `pub struct SemanticMemory`
- `pub fn SemanticMemory.new() -> SemanticMemory`
- `pub fn SemanticMemory.add(mut mem: SemanticMemory, text: str, embedding: Vec<f64>)`
- `pub fn SemanticMemory.len(mem: SemanticMemory) -> u64 { mem.entries.len() }`
- `pub fn SemanticMemory.is_empty(mem: SemanticMemory) -> bool { mem.entries.is_empty() }`
- `pub fn SemanticMemory.clear(mut mem: SemanticMemory) { mem.entries.clear() }`
- `pub fn SemanticMemory.search(mem: SemanticMemory, query: Vec<f64>, k: u64) -> Vec<ScoredMemory>`

### `blood_agent.rag`

- `pub fn chunk_text(text: str, size: u64, overlap: u64) -> Vec<str>`
- `pub fn dot(a: Vec<f64>, b: Vec<f64>) -> f64`
- `pub fn norm(a: Vec<f64>) -> f64 { sqrt(dot(a, a)) }`
- `pub fn cosine(a: Vec<f64>, b: Vec<f64>) -> f64`
- `pub fn normalize(a: Vec<f64>) -> Vec<f64>`
- `pub const DEMO_DIM: u64 = 128`
- `pub fn embed_text(text: str, dim: u64) -> Vec<f64>`
- `pub fn demo_embedding(text: str) -> Vec<f64>`
- `pub struct Document`
- `pub struct ScoredDocument`
- `pub struct Index`
- `pub fn Index.new() -> Index`
- `pub fn Index.add(mut idx: Index, id: str, text: str, embedding: Vec<f64>)`
- `pub fn Index.add_text_demo(mut idx: Index, id: str, text: str, size: u64, overlap: u64, dim: u64) -> u64`
- `pub fn Index.len(idx: Index) -> u64 { idx.docs.len() }`
- `pub fn Index.is_empty(idx: Index) -> bool { idx.docs.is_empty() }`
- `pub fn Index.clear(mut idx: Index) { idx.docs.clear() }`
- `pub fn Index.search(idx: Index, query_vec: Vec<f64>, k: u64) -> Vec<ScoredDocument>`
- `pub fn Index.search_text_demo(idx: Index, query: str, k: u64, dim: u64) -> Vec<ScoredDocument>`

### `blood_agent.workflow`

- `pub struct Node`
- `pub fn Node.new(id: str, name: str, deps: Vec<str>, retries: u64) -> Node`
- `pub fn Node.simple(id: str, name: str) -> Node`
- `pub enum NodeStatus`
- `pub fn NodeStatus.name(status: NodeStatus) -> str`
- `pub struct NodeResult`
- `pub struct Report`
- `pub fn Report.error(report: Report) -> str { report.error.clone() }`
- `pub fn Report.result_count(report: Report) -> u64 { report.results.len() }`
- `pub fn Report.is_success(report: Report) -> bool`
- `pub fn Report.result_at(report: Report, index: u64) -> Option<NodeResult>`
- `pub fn Report.result(report: Report, id: str) -> Option<NodeResult>`
- `pub fn Report.count(report: Report, status: NodeStatus) -> u64`
- `pub fn Report.to_text(report: Report) -> str`
- `pub struct Workflow`
- `pub fn Workflow.new() -> Workflow`
- `pub fn Workflow.node_count(workflow: Workflow) -> u64 { workflow.nodes.len() }`
- `pub fn Workflow.has_node(workflow: Workflow, id: str) -> bool`
- `pub fn Workflow.add_node(mut workflow: Workflow, node: Node) -> bool`
- `pub fn Workflow.topo_order(workflow: Workflow) -> Option<Vec<str>>`
- `pub fn Workflow.validate(workflow: Workflow) -> str`
- `pub fn Workflow.run(`

