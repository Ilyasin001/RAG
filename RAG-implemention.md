Stack: 
    -   python : programming language 
    -   LangChain : framework for building agents 
    -   Qdrant / Chroma : 
    -   Sentence Transformers
    -   LLM API
    -   Streamlit

Tech stack explained :
    - Langchain: framework which controls the stages of an llms architecture.
    - Qdrant & Chroma: the vector databases which store embeddings and finds the most similar ones quickly.
    - Sentence Transformers: libraries whic hturn text into embeddings
    - LLM API: recieves the prompt and formulates a response (lets model use info it hasnt processed)
    - Streamlit: library for web UIs without frontend code

Rag system is fined tuned on a specific data set and to give answers based on that data set
- can be used to make ai agents specialised in one field, based on the data it is fed 
it cannot give answers on questions related to things outside its data set 

Regular Architecture of a RAG system: 

Documents -> Chunking -> Embeddings -> Vector Database -> Retriever -> LLM -> Answer + Soruces 

RAG Architecture For Q&A systems:
    -   Q&A w/o RAG :   Prompt -> LLM -> Output
    -   Q&A w RAG :    Query -> Retriever --(Documents)--> Prompt -> LLM -> Output

initialize project : " uv init" 

dependecies : 
    -   langchain-openai
    -   langchain-qdrant
    -   qdrant-client
    -   langchain-text-splitters
    -   beautifulsoup4 

Step one: Data Ingestion
