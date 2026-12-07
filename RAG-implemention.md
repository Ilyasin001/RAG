Stack: 
    -   python
    -   LangChain
    -   Qdrant / Chroma 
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
    - pull the url into a function 
    - use bs4 to parse the content from that page
    - langchain to create a document 
    - collect metadata for the document (more metadata = more specific and intelligent)

Step two: Chunking
chunking ensures the document ingested into the model isn't too large to prevent diluting the signal with "noise" / too much information for the model sift through
    - use a text splitter to correctly seperate paragraphs and sections within the ingested document
    - use chunk overlaps 
    - loop between all scripts, split the documents into chunks and store them in an array/memory

Step three: Embedding
lists of numbers representing the meaning of text (semantic co-ordinates) stored in vector databases
    - initialise the vector database client for connection 
    - index scripts locally in another file/folder
    - ensure the scripts being indexed exist and are correct format
    - define where the data lives (locally or in .env)
