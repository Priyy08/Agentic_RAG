# Agentic RAG LangGraph Workflow
Advanced LangGraph based Agentic RAG Workflow based which automatically decides whether to use normal LLM Call or query vector DB based on  user query itself

-> It is an langgraph based agentic ai workflow which binds the Main LLM to an vector rectriever tool at starting point which acts as a router which decides how to give responses to an submitted user query either only by llm itself or an rag vector DB in case LLM thinks they don't have access to particular information about the query, this feature allows context aware response with power of RAG & Smart decision making.
