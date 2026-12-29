1. Задачи обработки естественного языка (Сава)
2. Действия над текстом (Сава)
3. Токенизация текста: (Сава)
    - BPE (Byte Pair Encoding) (Сава)
    - WordPiece (Сава)
    - Unigram (Сава)
    - SentencePiece (Сава)
4. Языковая модель (биграммная, n-граммная) (Сава)
5. Методы построения эмбеддингов слов, текста:
    - [One hot encoding](tickets/5.1_one_hot_encoding.md) (Марк)
    - Модель tf-idf (разновидности: BM25 и другие) (Сава)
    - Модель Word2Vec (CBOW, Skip-gram, Negative Sampling, Hierarchical Softmax, Дерево Хаффмана) (Сава)
    - Модель GloVe (Сава)
    - Модель FastText (Сава)
    - [Модель ELMo](tickets/5.2_elmo.md) (Марк)
    - [Модель BERT](tickets/5.3_bert_embeddings.md) (Марк)
    - [С использованием трансформеров](tickets/5.4_transformer_embeddings.md) (Марк)
    - [Методы выравнивания пространств эмбеддингов (проблемы высокоразмерных пространств, задача поиска ближайшего соседа)](tickets/5.5_embedding_alignment_ann.md) (Марк)
6. Рекуррентные нейронные сети
    - [Сеть Элмана](tickets/6.1_elman_network.md) (Марк)
    - [Рекуррентная ячейка LSTM](tickets/6.2_lstm.md) (Марк)
    - [Рекуррентная ячейка GRU](tickets/6.3_gru.md) (Марк)
7. [Архитектура трансформера](tickets/7_transformer_architecture.md) (Марк)
8. [Архитектура BERT](tickets/8_bert_architecture.md) (Марк)
9. Модели информационного поиска:
    - <a id="ticket-9-1"></a>[Булева модель](tickets/9.1_boolean_model.md) (Рейно)
    - <a id="ticket-9-2"></a>[Векторная модель](tickets/9.2_vector_model.md) (Рейно)
    - <a id="ticket-9-3"></a>[Вероятностная модель](tickets/9.3_probabilistic_model.md) (Рейно)
    - <a id="ticket-9-4"></a>[Модель на основе нечеткой логики](tickets/9.4_fuzzy_logic_model.md) (Рейно)
    - <a id="ticket-9-5"></a>[Расширенная Булева модель](tickets/9.5_extended_boolean_model.md) (Рейно)
    - <a id="ticket-9-6"></a>[Латентное семантическое индексирование](tickets/9.6_latent_semantic_indexing.md) (Рейно)
10. Расширение запроса к векторной модели:
    - <a id="ticket-10-1"></a>[Обратная связь с пользователем](tickets/10.1_user_feedback.md) (Рейно)
    - <a id="ticket-10-2"></a>[Локальное расширение запроса](tickets/10.2_local_query_expansion.md) (Рейно)
    - <a id="ticket-10-3"></a>[Глобальное расширение запроса](tickets/10.3_global_query_expansion.md) (Рейно)
11. <a id="ticket-11"></a>[Построение индекса для информационного поиска](tickets/11_index_construction.md) (Рейно)
12. <a id="ticket-12"></a>[Технология RAG](tickets/12_rag.md) (Рейно)
13. Метрики (Рейно)
    - <a id="ticket-13-1"></a>[Метрики информационного поиска](tickets/13.1_information_retrieval_metrics.md) (Рейно)
    - <a id="ticket-13-2"></a>[Метрики классификации](tickets/13.2_classification_metrics.md) (Рейно)
    - <a id="ticket-13-3"></a>[Метрики машинного перевода](tickets/13.3_machine_translation_metrics.md) (Рейно)
14. Большие языковые модели (Марк)
    - [Архитектура](tickets/14.1_llm_architecture.md) (Марк)
    - [Дообучение](tickets/14.2_llm_finetuning.md) (Марк)
    - [Квантование](tickets/14.3_llm_quantization.md) (Марк)
    - [Рассуждения](tickets/14.4_llm_reasoning.md) (Марк)
    - <a id="ticket-14-5"></a>[Проблемы и ограничения](tickets/14.5_llm_limitations.md) (Рейно)

## Карта материалов

Соответствие билетов и разделов курса конспектам в `materials/`. В каждой папке рядом с `.md`-конспектом лежат его PDF-исходники и `темы.md`.

| Раздел | Билеты | Конспекты |
| --- | --- | --- |
| [эмбединги](<materials/embeddings/темы.md>) | 5 (частично: one-hot, Word2Vec, GloVe, FastText) | [Кодирование слов](<materials/embeddings/Кодирование слов.md>) |
| [LSTM и Transformer](<materials/lstm_and_transformer/темы.md>) | 5.2–5.4, 6.1–6.3, 7, 8 | [Рекуррентная сеть](<materials/lstm_and_transformer/Рекуррентная сеть.md>), [Трансформер](<materials/lstm_and_transformer/Трансформер.md>) |
| [Большие языковые модели](<materials/large_language_models/темы.md>) | 14.1–14.4, «Проблемы и ограничения» | [LLM (Large Language Model)](<materials/large_language_models/LLM (Large Language Model).md>) |
| [информационный поиск](<materials/information_retrieval/темы.md>) | 9–13 | [Информационный поиск](<materials/information_retrieval/Информационный поиск.md>), [Индексы](<materials/information_retrieval/Индексы.md>), [Метрики](<materials/information_retrieval/Метрики.md>), [Модель_Яндекс](<materials/information_retrieval/Модель_Яндекс.md>) |
| [Технология Rag](<materials/rag/темы.md>) | 12 | [RAG](<materials/rag/RAG.md>), [RAG-Applied RAG Architectures](<materials/rag/RAG-Applied RAG Architectures.md>) |

- Билеты 1–4: отдельного раздела в `materials/` нет; темы частично пересекаются с конспектом «Кодирование слов».
- В `materials/embeddings/` также лежит PDF `Speech and Language Processing. Daniel Jurafsky & James H. Martin. Copyright © 2026. All.pdf` без `.md`-конспекта.
