## What are chunking strategies, and how do you choose the right chunk size

- Chunking for RAG means cutting a big document into smaller pieces, called chunks, so that an AI system can find the right piece at the right time and answer our question correctly.

# What is RAG?

RAG = Retrieval + Augmented + Generation.

- Retrieval means finding.
- Augmented means adding something extra.
- Generation means writing the answer.

- So, RAG is a system that first finds the useful information, then adds that information to our question, and then lets the AI model write the answer using it.

# What is a chunk?

- A chunk is a small piece of text that we cut out from a bigger document.
- In simple words, if the document is a long chocolate bar, a chunk is one square of it.

## Why do we need chunking?

Reason 1: The model has a limited context window.

- A model can only read a limited amount of text at once. This limit is called the context window & this limit is counted in tokens.

Reason 2: Cost and speed:

- Even if a huge document fits, sending it every single time is slow and expensive. We pay for every token we send.
- Sending one paragraph is far cheaper than sending 500 pages.

Reason 3: Accuracy:

Reason 4: Search itself needs small pieces:

- A small chunk has one clear meaning. A giant chunk has fifty mixed meanings, so its meaning becomes blurry, and the search stops working well.

## How retrieval actually works??

Step 1: Every chunk is turned into a list of numbers:

- pass each chunk through a small model called an embedding model. It reads the chunk and gives back a long list of numbers, something like [0.12, -0.98, 0.45, ...].
- This list of numbers is called an embedding.  It is like the address of the meaning of that chunk.

Step 2: All these number lists are stored in a vector database:

- A vector database is simply a storage, inding the addresses that sit closest to a given address.

Step 3: The user's question is also turned into numbers:

- When the user asks, "How many sick leave days do I get?", we pass this question through the same embedding model and get its address.

Step 4: We pick the closest chunks:

- The vector database compares the question address with all the chunk addresses and returns the closest few, usually the top 3 or top 5.

Step 5: Those chunks go to the model:

- We paste those chunks along with the question and ask the model to answer.

## What happens when we chunk badly??

- Bad chunking in RAG can significantly impact retrieval accuracy and the quality of the final LLM response.
- When we split documents into chunks incorrectly, we may lose important context, break meaningful sentences, or separate related information across different chunks.

## What problems does bad chunking cause?
- Loss of context: Important information gets separated across chunks.
- Poor retrieval: Relevant information may not be retrieved because the chunk lacks sufficient context.
- Incorrect answers: The LLM receives incomplete information and may generate inaccurate responses.
- Poor reranking: The reranker cannot properly rank chunks when they lack the necessary context.
- Increased hallucinations: The LLM may fill gaps when retrieved context is insufficient.
- Higher token usage: Unnecessary or overlapping chunks can increase the context sent to the LLM.

## How do we avoid bad chunking?

- Use semantic chunking or recursive character splitting.
- Maintain logical boundaries such as paragraphs, sections, and headings.
- Use appropriate chunk sizes based on the document type.
- Apply overlap between consecutive chunks when useful.
- Preserve metadata such as document name, page number, and section title.
- Evaluate chunking quality using retrieval metrics such as Recall@K and MRR.

## Fixed-size chunking:

- Fixed-size chunking means we cut the document after every fixed number of characters or tokens, no matter what the text says.
- This is the simplest strategy. We decide a number, let's say 500 characters, and we cut after every 500 characters.

def fixed_size_chunks(text, size=500):
    
    chunks = []
    for i in range(0, len(text), size):
        chunks.append(text[i:i + size])
    return chunks

Advantage:

- It is very simple and very fast.
- Every chunk has a predictable size, so nothing ever overflows the model limit.
- It works on any kind of text, even messy text with no structure.

Disadvantage:

- It cuts in the middle of a word, a sentence, or an idea which cause missing information & incorrect reading.

## Chunking by sentence:

- Sentence-based chunking means we split the text into sentences first, and then group a few sentences together to form one chunk.

import re

def sentence_chunks(text, sentences_per_chunk=5):

    sentences = re.split(r'(?<=[.!?])\s+', text)
    chunks = []
    for i in range(0, len(sentences), sentences_per_chunk):
        group = sentences[i:i + sentences_per_chunk]
        chunks.append(" ".join(group))
    return chunks


Advantage:

- No sentence is ever cut in half, so every chunk reads like proper language.
- It is still simple and fast.

Disadvantage:

- Chunk sizes become uneven, because some sentences are very long and some are very short.
- It still groups blindly. Sentence number 5 may be the last line of one topic and sentence number 6 may be the first line of a completely new topic


Recursive chunking:

- Recursive chunking means we try to cut at the biggest natural boundary first, and only if the piece is still too big, we go down to a smaller boundary.

Every document already has natural boundaries, and they have a natural order of importance:

- A blank line between paragraphs is a strong boundary.
- A single new line is a weaker boundary.
- A full stop is weaker than that.
- A space is the weakest one.

- So, the strategy works like this. First, we try to split the document at blank lines.
- If a resulting piece is still bigger than our chunk size, then we take that piece alone and split it at new lines.
- If it is still too big, we split it at full stops. If it is still too big, we split it at spaces.

def recursive_chunks(text, size=500, separators=["\n\n", "\n", ". ", " "]):

    if len(text) <= size or not separators:
        return [text]

    separator = separators[0]
    parts = text.split(separator)

    chunks = []
    for part in parts:
        if len(part) <= size:
            chunks.append(part)
        else:
            # still too big, so try the next weaker separator
            chunks.extend(recursive_chunks(part, size, separators[1:]))
    return chunks


Advantage:

- Most chunks end up matching real paragraphs, so they carry a complete idea.


Disadvantage:

- it treats every document as plain text and ignores the headings that the document already gives us.

Document structure based chunking:

- Document structure based chunking means we use the headings, sections, and tables that already exist in the document, and we cut along those lines.
- Many of our documents are not plain text. A Markdown file has # and ## headings. An HTML page has h1 and h2 tags.
- A PDF has chapters. A code file has functions and classes.

Advantage:

- The boundaries are decided by the person who wrote the document, so they are usually perfect.
- Adding the heading path gives every chunk a clear identity.

Disadvantage:

- It only works when the document actually has structure.
- Sections can be very uneven. One section may be two lines and another may be twenty pages, so we still need a size-based split inside the big sections.
- In practice, we combine this with recursive chunking. First, we split by headings, and then we split the oversized sections recursively.
- This combination handles almost every real document well.

## Semantic chunking:

- Semantic chunking means we cut the document at the exact points where the topic changes, and we find those points by measuring meaning.

- Step 1: We split the document into sentences.

- Step 2: We turn every sentence into its embedding, which is that list of numbers we learned about earlier.

- Step 3: We walk from one sentence to the next and measure how similar the two meanings are. Measuring the similarity simply means checking how close the two addresses sit. Close addresses mean the same topic.

- Step 4: When two neighbouring sentences are still talking about the same thing, the similarity is high, so we keep them together.

- When the similarity suddenly drops, it means the topic just changed, so we cut there.

Advantage:

- The boundaries follow the actual topics, so each chunk is genuinely about one thing.
- It works even on documents with no headings at all, like transcripts and chat logs.

Disadvantage:

- It is slow and costly, because we have to create an embedding for every single sentence before we can even start chunking.
- We have to tune the drop threshold. The threshold is the limit we set for deciding how big a drop counts as a topic change.
- If the threshold is too sensitive, we get hundreds of tiny chunks. If it is not sensitive enough, we get very few huge chunks.

## Contextual chunking:

- Contextual chunking means we add a short line of context to the top of each chunk before we store it, so that the chunk can stand on its own.
- We build it from the metadata we already have. Metadata means the extra information we know about the chunk, like the file name and the heading path.



## Agentic chunking:

- Agentic chunking means we hand the document to a language model and let the model itself decide where the cuts should be.


## Chunk overlap:

- Chunk overlap means we repeat the last few lines of one chunk at the start of the next chunk.
- why we need it: Even with a good strategy, a cut has to happen somewhere. And sometimes the answer sits right on top of that cut.
- Half of it is at the end of chunk 1 and half of it is at the start of chunk 2, so neither chunk can answer the question fully, Overlap is the safety net for exactly this case.

## Note: 
- Overlap is not free. Every repeated line is stored again and embedded again, so our database grows.
- Too much overlap also means the same text gets retrieved multiple times, which wastes space in the prompt. So, we must keep the overlap small.

## How to choose the chunk size?

- there is no single correct number,The chunk size must match the size of one complete answer in our data.

Case 1: Short and factual answers:

- A product catalogue, a FAQ page, or a list of definitions. Each answer is one or two lines. Here, small chunks of about 200 to 300 tokens work best,
- because each chunk holds exactly one fact and nothing extra.

Case 2: Explanations and procedures:

- A technical document, a policy handbook, or a tutorial. Each answer is a paragraph or two. Here, medium chunks of about 500 to 800 tokens work best.
- This is the safe default for most projects.

Case 3: Long reasoning and narratives:

- Research papers, legal contracts, or meeting transcripts. The answer needs a lot of surrounding argument to make sense.
- Here, larger chunks of about 1000 to 1500 tokens work better, and small-to-big chunking helps even more.


## Reranker:

- A Reranker is a smart sorter. We give it a question and a small pile of documents.
- It reads each document carefully against the question and decides which one answers the question best.
- Then it arranges them from most relevant to least relevant.
- Reranker sits right in the middle between LLM model & retriever.

Question
   |
   v
   
[ Retriever ]   --> fetches many candidate documents (fast, rough)
   |
   v
   
[ Reranker ]    --> reorders the candidates by true relevance (slow, precise)
   |
   v
   
[ LLM ]         --> reads the best documents and writes the final answer
   |
   v
   
Answer


## What is Context Engineering?

- Context Engineering is the practice of designing, organizing, and managing everything that goes into an LLM's context window so that the model can do its task reliably.
- Context Engineering is the work of deciding what information to give the model, how to organize it, and when to include it, so that the model produces the right output.

## Why Context Engineering Matters??

- LLMs are stateless. They do not remember anything between calls. Every time we send a request, the model starts fresh.
- The only thing the model knows about our task is whatever we have included in the context window.

This means three things:

- The output of the LLM is decided entirely by the input context.
- A weak model with a great context can outperform a strong model with a poor context.
- As we move from simple chat to RAG, agents, and multi-step workflows, the context becomes more and more crucial.
- The complexity of the application is now mostly about context, not about the model.

## Prompt Engineering vs Context Engineering??

- Prompt Engineering is the art of writing the wording of a single instruction well. For example, the difference between "summarize this article" and "summarize this article in three bullet points, written for a non-technical reader". The task is the same, but the wording produces different results.

- Context Engineering is the bigger discipline of designing the entire information environment the model sees. It includes the prompt, but also the system instructions, the retrieved documents, the examples, the tool outputs, the memory, the conversation history, and the output format.


CONTEXT WINDOW (Context Engineering scope) -> System prompt -> Examples (few-shot) -> Retrieved documents (RAG) -> Tools and tool descriptions -> Memory -> Conversation history -> Tool results

PROMPT (Prompt Engineering scope) -> "Summarize this article in three bullet points for a non-technical reader."


## What is Agentic RAG?

- Agentic RAG is a system where an AI Agent drives the retrieval process. Instead of one fixed retrieve-then-generate step, the agent decides every step in a loop.

The agent decides:

- Does this question even need retrieval?
- Which tool or data source should we use?
- What should the search query look like?
- Are the retrieved chunks good enough to answer?
- Should we retrieve again with a better query?
- Should we combine results from multiple sources?
- When can we stop and write the final answer?



## Agentic RAG Workflow

```mermaid
flowchart TD
    A["User Question"] --> B["AI Agent (LLM)"]

    B -->|"Decides whether retrieval is needed<br/>Selects tool and formulates query"| C["Retrieval Tool<br/>(Vector DB / SQL / Web / Graph)"]

    C -->|"Returns relevant chunks"| D["AI Agent (LLM)"]

    D --> E{"Is the retrieved information<br/>good enough?"}

    E -->|"No - Refine query and retrieve again"| C
    E -->|"Yes"| F["Generate Final Answer"]

    F --> G["User Response"]

    style B fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style D fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style C fill:#dcfce7,stroke:#16a34a,color:#14532d
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
    style F fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

## The Three Building Blocks: (Agentic RAG has three building blocks)

1. The Agent (The Brain)

- This is the researcher's mind. It is an LLM that does the thinking. It reads the question, plans the next step, recommends the tool, and evaluates the result.

2. The Tools (The Hands)

These are the resources our researcher can reach for. A real researcher uses different sources for different questions. The agent has the same options:

- Vector search: for finding text by meaning over documents
- Keyword search: for exact term matches
- SQL query: for structured data in a database
- Web search: for fresh information on the internet
- Knowledge graph query: for relationships between entities

3. The Loop (The Workflow)

- ties the agent and the tools together. It calls the agent, runs the tool the agent recommended, feeds the result back to the agent, and repeats.
- Across the loop, the runtime keeps track of every past step - This running record is called the scratchpad or agent memory.
- The agent reads this record on every step so it knows what it has already tried and what it has already learned.

# Note: 
he LLM inside the agent does not call the tool itself. The LLM only outputs text - the name of the tool to use and the arguments. The runtime around the LLM is what actually calls the tool and feeds the result back.


## Standard RAG vs Agentic RAG

| Aspect | Standard RAG | Agentic RAG |
|---|---|---|
| Flow | Fixed pipeline | Dynamic loop |
| Number of retrievals | Usually one | Multiple, as needed |
| Tools used | Usually one (vector search) | Multiple (vector, SQL, Web, Knowledge Graph, etc.) |
| Query rewriting | Usually not included | Supported |
| Quality check on retrieved chunks | Usually not included | Yes |
| Multi-hop questions | Limited capability | Can handle complex multi-hop questions |
| Latency | Low | Higher |
| Cost | Low | Higher |
| Complexity to build | Simple | More complex |


# When to Use Agentic RAG
Use Agentic RAG when:

- The user asks multi-hop questions that need information from more than one search.
- The data lives in multiple sources (vector DB, SQL, web, files).
- The questions are ambiguous and need rewriting before retrieval.
- The quality of retrieval matters more than latency, like in research, legal, or medical use cases.
- The system needs to decide if retrieval is even needed. For greetings or small talk, no retrieval is needed.

Use Standard RAG when:

- The questions are simple and direct.
- The data lives in one place.
- Latency and cost matter more than depth.


## Limitations of Agentic RAG

- Higher latency. Each loop step is one or more LLM calls. The user waits longer.
- Higher cost. Each loop step is one LLM call, and the tool results are fed back into the next prompt. More steps mean more tokens, which means a higher API bill.
- Harder to debug. The agent's decisions are not fixed. The same question can take different paths on different runs.
- Can loop too long. Without a stopping rule, the agent can keep retrying and never stop. Common stopping rules are: the LLM signals it is done, the agent's
- confidence in the answer is high enough, or a max step count is hit.
- More moving parts. We need to design tools, prompts, evaluation steps, and stopping rules. A simple system becomes a complex one.

## BM25 (BM stands for Best Matching, and 25 is simply the version number)

# The problem: ranking documents for a query:






























  
