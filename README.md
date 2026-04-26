# Document Assistant Project - Implementation Report

This project is a multi-agent document processing system built with LangChain and LangGraph. The assistant automatically classifies user intents into "QA", "Summarization", or "Calculation" paths, fetches matching simulated documents using keyword or amount-based lookups, tracks a summary memory, and provides responses enforced directly with Pydantic schemas. 

## Implementation Decisions

1. **Routing and Architecture:** A multi-node StateGraph was designed so that all inputs pass through an initial `classify_intent` LLM call. This LLM determines the user's ultimate goal, routing them along a predefined node edge (`qa_agent`, `summarization_agent`, or `calculation_agent`).
2. **Tooling Design for Calculations:** Unlike simple Q&A bots, this architecture intercepts mathematical statements and delegates them to an explicit `eval`-based sandbox via the `create_calculator_tool`. This offloads unreliable LLM arithmetic to deterministic Python execution while ensuring harmful shell code cannot be executed (only numbers and raw mathematical operators).
3. **Pydantic Prompt Configuration:** Using explicitly defined `.with_structured_output()` ensures our LangChain agent nodes don't return raw strings, but parsed objects conforming exactly to schemas. 

## State and Memory Architecture

State and memory rely natively on **LangGraph state passing** mixed with checkpointers to persist historical memory.

* **AgentState Schema List:** State is tracked in an `AgentState(TypedDict)` object configured with a reducer `operator.add` to keep a running ledger (`actions_taken`) sequentially of the nodes traversed in any one response cycle.
* **Persistent Sessions (InMemorySaver):** By passing an instance of `InMemorySaver` when compiling the workflow `workflow.compile(checkpointer=checkpointer)`, LangGraph automatically maps the state context onto a `thread_id` that is persisted across execution sequences in the terminal session, meaning the LLM maintains a historical view of retrieved `active_documents`.
* **State Evolution (Update Memory):** Every agent (whether qa, summarization, or calculation) eventually flows into the `update_memory` node. This node prompts the LLM to rewrite and summarize the conversation history, then updates the persistent state object so future requests are not swamped with raw token limits but instead a curated historical memory.

## Ensuring Structured Outputs 

LangChain's integration with Python Pydantic structures (`BaseModel`) are strictly enforced throughout our sub-networks. The project leverages `llm.with_structured_output(Schema)` to bind execution to specific output formats:
* **UserIntent Schema:** Constrains the classification node to only return literals (`"qa"`, `"summarization"`, `"calculation"`, `"unknown"`) along with a `0.0` - `1.0` confidence float.
* **Agent Outputs:** Depending on the route (Q&A vs Calculation vs Summarization), the graph binds output constraints into `AnswerResponse`, `CalculationResponse`, or `SummarizationResponse` models. For example, `CalculationResponse` guarantees the presence of a specific `float` result variable and string explanation.

## Example Conversations

The assistant handles complex queries seamlessly out-of-the-box utilizing its available toolsets. 

**Example 1: Question and Answering**
> *User:* Find my invoice for TechStart and tell me the total amount?
> *Assistant Intent:* qa 
> *Tools Used:* `['document_search']`
> *Response:* I found Invoice #12346 for TechStart Inc. The total amount due is $69,300.00.

**Example 2: Summarization**
> *User:* Can you summarize the Service Agreement for Healthcare Partners LLC?
> *Assistant Intent:* summarization
> *Tools Used:* `['document_search', 'document_reader']`
> *Response:* The Service Agreement with Healthcare Partners LLC started on January 1, 2024. The total contract value is $180,000 for a duration of 12 months (monthly fee: $15,000). Key services include Document Processing Platform Access, 24/7 Support, and analytics.

**Example 3: Mathematical Tool Chains**
> *User:* Calculate the difference in totals between the Global Corp invoice and the TechStart invoice.
> *Assistant Intent:* calculation
> *Tools Used:* `['document_search', 'calculator']`
> *Response:* The Global Corp invoice (INV-003) totals $214,500, and the TechStart invoice (INV-002) totals $69,300. Their difference is $145,200. I used the calculator tool (`214500 - 69300`) to determine this value.

## Running the Application 

To test out these features yourself:
1. Ensure `OPENAI_API_KEY` is placed in `starter/.env`
2. Navigate into `starter/` and setup the virtual environment. 
3. Run the application: `python main.py`
