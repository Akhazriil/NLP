# Applied RAG Architectures: Integration between Generative Models, Vector Databases, and the OpenAI API

**Nagib Sabbag Filho**

Leaders.Tec.Br, 3(9), ISSN: 2966-263X, 2026. e-mail: nagib.filho@leaders.tec.br

PermaLink: https://leaders.tec.br/article/e7ba3b

Received: 21 May 2026 / Accepted: 23 May 2026 / Published online: 25 May 2026

## Abstract

The article examines RAG architectures in .NET applications, emphasizing the integration between generative models, vector databases, and the OpenAI API. It discusses embeddings, chunking, semantic retrieval, re-ranking, security, and observability in enterprise pipelines. It also presents orchestration practices with Worker Services and examples compatible with .NET 10 to enhance accuracy, traceability, and resilience.

**Key words:** RAG architectures, Retrieval-Augmented Generation, Generative models, LLM, Large Language Models, Vector databases, Data integration, OpenAI API, ChatGPT, Embeddings, Natural Language Processing, NLP, Semantic search, AI pipelines, AI integration, Information retrieval, Text generation, Response contextualization, RAG pipeline, AI tools, Enterprise applications, Artificial intelligence, Generative applications, Machine Learning, OpenAI, Vector storage, Query expansion, Prompt engineering, Process automation, Advanced search.

## Introduction

Retrieval-Augmented Generation (RAG) architectures have established themselves as a pragmatic solution to reduce hallucinations, increase the timeliness of responses, and make generative models useful in scenarios guided by institutional knowledge. Instead of relying solely on what the model learned during training, the pipeline retrieves relevant passages from an external source and injects them into the final prompt, bringing generation and retrieved evidence closer together (LEWIS et al., 2020). In corporate applications, this approach has gained traction by allowing integration with vector databases, security rules, operational observability, and interoperability protocols between agents and tools, such as MCP, in addition to adapting well to distributed services built with .NET (GAO et al., 2023).

## Fundamentals of Retrieval-Augmented Generation (RAG)

### The RAG paradigm

The core of RAG combines two steps: semantic retrieval and conditioned generation. First, the user's question is converted into an embedding and compared against vectors of previously indexed documents or fragments. Then, the most relevant items are reorganized into a short, reliable, and cost-effective context in tokens, which will be consumed by the generative model. This separation between retrieving and answering improves factual accuracy and creates a clear audit point for product, data, and compliance teams (KARPUKHIN et al., 2020) (IZACARD; GRAVE, 2021).

```mermaid
flowchart TB
    Q["User question"]
    E["Generate query embedding"]
    S["Search vector database"]
    T["Select top ranked chunks"]
    P["Build grounded prompt"]
    G["Call GPT model"]
    A["Return contextual answer"]
    L["Audit logs and quality metrics"]

    Q --> E --> S --> T --> P --> G --> A --> L

    Q -.-> QN["Captures the user's intent and domain context"]
    E -.-> EN["Transforms the question into a semantic vector"]
    S -.-> SN["Finds related documents by similarity"]
    T -.-> TN["Keeps the most relevant evidence"]
    P -.-> PN["Combines context and question clearly"]
    G -.-> GN["Generates an answer from the supplied context"]
    A -.-> AN["Delivers a grounded response to the user"]
    L -.-> LN["Records traceability, latency, and evaluation data"]

    Q -.- CQ(["person + ?"])
    E -.- CE([" ? to [...]"])
    S -.- CS(["[...] compare with reg 1 [...] reg 2 [...] reg 3 [...]"])
    T -.- CT(["tops: order 1 [...] order 2 [...] order 3 [...]"])
    P -.- CP(["prompt... [reg 1] [reg 2]"])
    G -.- CG(["example: gpt 5.4"])
    A -.- CA(["gpt response"])
    L -.- CL(["observability"])

    classDef step fill:#2ea3e0,color:#ffffff,stroke:#1b7fb5
    classDef note fill:#ffffff,color:#111111,stroke:#333333,stroke-dasharray:5 5
    classDef cloud fill:#f7f9fb,color:#111111,stroke:#555555
    class Q,E,S,T,P,G,A,L step
    class QN,EN,SN,TN,PN,GN,AN,LN note
    class CQ,CE,CS,CT,CP,CG,CA,CL cloud
```

### Main components

A mature implementation typically brings together four blocks: embeddings engine, vector index, orchestration layer, and generative model. The embeddings engine transforms questions and documents into numerical representations; the vector index performs high-dimensional approximate search; orchestration decides chunking, filters, caching, reranking, telemetry, and integration contracts; finally, the model synthesizes the final answer. In more advanced architectures, MCP can act as a standardized link between agents, external tools, and services supporting the pipeline. The real gain does not lie in any isolated component, but in the quality of coordination among them (JOHNSON; DOUZE; JEGOU, 2019).

## Vector Database Engineering

### Embeddings, chunking, and indexing

RAG projects often fail less because of the generator model and more due to poorly planned indexing. Chunking that is too small reduces context; chunking that is too large degrades retrieval and increases cost. In practice, the ideal chunking depends on document type, terminology density, and the need to preserve local semantics, such as titles, tables, or subtopics. Vector indexing also needs to consider incremental updates, embedding versioning, and sufficient metadata for filtering by language, date, business area, or confidentiality level (GAO et al., 2023).

```csharp
using OpenAI.Embeddings;

public sealed class EmbeddingIndexer(EmbeddingClient client)
{
    public async Task<ReadOnlyMemory<float>> GenerateEmbeddingAsync(
        string chunk,
        CancellationToken cancellationToken = default)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(chunk);

        var response = await client.GenerateEmbeddingAsync(chunk, cancellationToken);
        return response.Value.ToFloats();
    }
}

// Example compatible with .NET 10
var embeddingClient = new EmbeddingClient(
    model: "text-embedding-3-small",
    apiKey: Environment.GetEnvironmentVariable("OPENAI_API_KEY"));

var indexer = new EmbeddingIndexer(embeddingClient);
var vector = await indexer.GenerateEmbeddingAsync("Relevant excerpt from a domain document.");
```

### Vector search at scale

In large databases, the efficiency of approximate search is crucial to maintain stable latency. Structures popularized by FAISS make it feasible to query millions or billions of vectors without making operational costs unviable, but require attention to index type, compression, and the balance between recall and response time (JOHNSON; DOUZE; JEGOU, 2019). When the collection changes rapidly, the ingestion design needs to avoid long windows of inconsistency between the source content and what is available for querying.

## Integration with Generative Models via OpenAI API

### Constructing a Contextualized Prompt

After retrieval, the challenge becomes editorial: selecting a few highly useful excerpts and organizing them into a clear instruction. A good contextualized prompt defines the model's role, states the user's question, separates the retrieved context, and induces a grounded response. Instead of stacking large volumes of text, mature pipelines prefer concise, well-ordered context with sufficient metadata for later audit (IZACARD; GRAVE, 2021).

```csharp
public static class ContextualPromptBuilder
{
    public static string Build(IReadOnlyList<string> chunks, string userQuestion)
    {
        var context = string.Join("\n\n", chunks);

        return $"""
        You are an assistant grounded only in the supplied context.

        Context:
        {context}

        Question:
        {userQuestion}

        Write a precise answer and state when the context is insufficient.
        """;
    }
}
```

### Re-ranking and Final Answer

Retrieving the nearest documents is not always enough. In specialized domains, a second step of re-ranking helps prioritize passages that are truly useful for the current question, improving robustness without excessively expanding the context. This refinement is particularly relevant when different documents share similar vocabulary, but only some contain the desired operational answer (GAO et al., 2023).

```csharp
using OpenAI.Chat;

public sealed class RagAnswerService(ChatClient chatClient, IVectorStore vectorStore)
{
    public async Task<string> AnswerAsync(string question, CancellationToken cancellationToken = default)
    {
        var hits = await vectorStore.SearchAsync(question, topK: 8, cancellationToken);

        var selectedChunks = hits
            .OrderByDescending(hit => hit.Score)
            .Take(4)
            .Select(hit => hit.Content)
            .ToArray();

        var prompt = ContextualPromptBuilder.Build(selectedChunks, question);

        var messages = new ChatMessage[]
        {
            new SystemChatMessage("Answer only from the supplied context."),
            new UserChatMessage(prompt)
        };

        var completion = await chatClient.CompleteChatAsync(messages, cancellationToken: cancellationToken);
        return completion.Value.Content[0].Text;
    }
}
```

## Enterprise Architecture Patterns and Orchestration

### Observable pipeline

In a corporate environment, RAG should not be treated as a simple model call. The pipeline needs to record what was retrieved, what ranking was applied, how much time each stage took, and which sources supported the final answer. This observability is what enables debugging, fine-tuning of relevance, and comparison between chunking, embedding, or filtering strategies. Without this, quality failures tend to be noticed only by the end user, precisely at the point of greatest reputational cost (SABBAG FILHO, 2026).

### Security and governance

It is also necessary to treat the security layer as a structural part of the architecture. Document-level access control, tenant isolation, sensitive data anonymization, and audit trails must exist before the response is generated, not just afterwards. When the ecosystem includes multiple agents, tools, and connectors mediated by MCP, this becomes even more relevant to preserve authorization boundaries and traceability. In regulated scenarios, the most important question is not only whether the model responded well, but whether it responded based on permitted, current, and traceable sources.

```csharp
public sealed class SecureRagPipeline(
    RagAnswerService ragAnswerService,
    IAccessPolicy accessPolicy,
    IAuditTrail auditTrail,
    TimeProvider timeProvider)
{
    public async Task<string> ExecuteAsync(
        string userId,
        string question,
        CancellationToken cancellationToken = default)
    {
        accessPolicy.EnsureCanQuery(userId, question);

        var startedAt = timeProvider.GetUtcNow();
        var answer = await ragAnswerService.AnswerAsync(question, cancellationToken);

        auditTrail.Register(userId, question, answer, startedAt, timeProvider.GetUtcNow());
        return answer;
    }
}
```

## Evaluation, Limitations and Best Practices

### Useful metrics

Evaluating RAG requires examining retrieval and generation separately. Metrics such as Recall@K and MRR help measure search quality; meanwhile, human evaluation, groundedness, and factual consistency help verify whether the answer actually used the provided context. The combination of these signals is more informative than measuring only textual fluency, because eloquent answers can still be wrong (LEWIS et al., 2020) (GAO et al., 2023).

### Practical limitations

Even good pipelines still face context saturation, redundant documents, outdated embeddings, and terminological ambiguities. In many cases, the best improvement does not come from swapping the generative model, but from refining ingestion, document taxonomy, update policies, and re-ranking criteria. RAG is less of an isolated component and more of a discipline of integration between software, data, and product.

## Future Trends

The most promising movement is the evolution from static pipelines to adaptive architectures: multi-stage retrieval, hybrid indexes, automatic context validation, and domain-specialized agents. At the same time, there is growing interest in systems that combine low response time with greater grounding capability, bringing the practical use of LLMs closer to real business requirements and integrations with MCP and specialized services in the .NET ecosystem.

## Conclusion

RAG architectures applied to the integration between generative models, vector databases, and the OpenAI API represent a mature direction for AI solutions that need to respond with context, traceability, and operational control. In .NET, the combination of asynchronous services, telemetry, and modern SDKs favors scalable and auditable pipelines. The competitive edge, however, remains less about the choice of a single tool and more about the quality with which retrieval, orchestration, and governance are designed together.

## References

- LEWIS, Patrick et al. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. In: Advances in Neural Information Processing Systems. 2020.
- KARPUKHIN, Vladimir et al. Dense Passage Retrieval for Open-Domain Question Answering. In: Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing. 2020.
- JOHNSON, Jeff; DOUZE, Matthijs; JEGOU, Herve. Billion-scale similarity search with GPUs. IEEE Transactions on Big Data, 2019.
- IZACARD, Gautier; GRAVE, Edouard. Leveraging Passage Retrieval with Generative Models for Open Domain Question Answering. In: Proceedings of the 16th Conference of the European Chapter of the Association for Computational Linguistics. 2021.
- SABBAG FILHO, Nagib. Architecture of Cognitive Systems: Integration of RAG, MCP, and LLMs in the Ecosystem. NET. Leaders Tec, v. 3, n. 6, 2026.
- GAO, Yunfan et al. Retrieval-Augmented Generation for Large Language Models: A Survey. 2023.

## About the Author

Nagib serves as a Microsoft MVP, with experience as a Systems Architecture Lead, Tech Manager, University Professor, and Senior Developer, building a career marked by solid academic and professional achievements. He holds postgraduate degrees from SENAC and Presbyterian Mackenzie University, with an MBA in Software Technology from USP, and has also attended extension programs at MIT and the University of Chicago. He actively participates in the tech community, with over 70 published articles, including more than 14 articles on iMasters. As a speaker, he has participated in major national events, such as the .NET Architecture tracks at TDC São Paulo, Solution Architecture at TDC Floripa, and Developer Technologies at MVP Conf, as well as speaking at TOTVS Developers.
