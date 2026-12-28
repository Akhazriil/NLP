# LLM (Large Language Model) — большая языковая модель

## Эволюционное дерево LLM

Схема охватывает 2018–2023 годы и три направления развития моделей: энкодер, энкодер-декодер и декодер; в основании дерева — Word2Vec, GloVe и FastText.

```mermaid
flowchart LR
    Base["Word2Vec, GloVe, FastText"] --> Enc["Энкодер"]
    Base --> EncDec["Энкодер-декодер"]
    Base --> Dec["Декодер"]

    Enc --> E18["2018: ELMo, ULMFiT"]
    E18 --> E19["2019: BERT"]
    E19 --> E20["2020–2021: RoBERTa, ALBERT, DistilBERT, ERNIE, ELECTRA, DeBERTa"]

    EncDec --> ED19["2019–2020: BART, T5, mT5"]
    ED19 --> ED21["2021: Switch, T0, GLM"]
    ED21 --> ED22["2022: ST-MoE, UL2, Tk"]
    ED22 --> ED23["2023: ChatGLM, FLAN-T5, FLAN-UL2"]

    Dec --> D18["2018: GPT-1"]
    D18 --> D19["2019–2020: GPT-2, XLNet, GPT-3"]
    D19 --> D21["2021: GPT-Neo, GPT-J, CodeX"]
    D21 --> D22["2022: GPT-NeoX, OPT, BLOOM, Gopher, Chinchilla, GLaM, PaLM, LaMDA, MT-NLG, Jurassic-1, YaLM, Cohere, Anthropic LM"]
    D22 --> D23["2022–2023: InstructGPT, ChatGPT, GPT-4, LLaMA, LLaMA-2 Chat, OPT-IML, BLOOMZ, Galactica, Sparrow, Flan-PaLM, Minerva, PaLM 2, Bard, Claude, Claude-2, Jurassic-2, Anthropic LM v4-s3, ERNIE 3.0"]
```

## Рейтинги LLM

### LLM Leaderboard 2025

Источник: [Artificial Analysis](https://artificialanalysis.ai/).

| Модель | Контекстное окно | Разработчик | Лицензия | Индекс интеллекта Artificial Analysis |
| --- | --- | --- | --- | --- |
| GPT-5 (high) | 400k | OpenAI | Проприетарная | 68 |
| Grok 4 | 256k | xAI | Проприетарная | 65 |
| Claude 4.5 Sonnet | 1m | Anthropic | Проприетарная | 63 |
| MiniMax-M2 | 205k | MiniMax | Открытая | 61 |
| Gemini 2.5 Pro | 1m | Google | Проприетарная | 60 |
| Claude 4.1 Opus | 200k | Anthropic | Проприетарная | 59 |
| DeepSeek V3.1 Terminus | 128k | DeepSeek | Открытая | 58 |
| Qwen3 235B A22B 2507 | 256k | Alibaba | Открытая | 57 |
| GLM-4.6 | 200k | Z AI | Открытая | 56 |
| Magistral Medium 1.2 | 128k | Mistral | Проприетарная | 52 |
| Seed-OSS-36B-Instruct | 512k | ByteDance Seed | Открытая | 52 |
| Apriel-v1.5-15B-Thinker | 128k | ServiceNow | Открытая | 52 |
| Kimi K2 0905 | 256k | Moonshot AI | Открытая | 50 |
| Llama Nemotron Super 49B v1.5 | 128k | NVIDIA | Открытая | 45 |
| Ling-1T | 128k | InclusionAI | Открытая | 45 |
| EXAONE 4.0 32B | 131k | LG AI Research | Открытая | 43 |

### LLM Leaderboard 2026

Источник: [Artificial Analysis](https://artificialanalysis.ai/).

| Модель | Индекс интеллекта Artificial Analysis | Стоимость задачи, USD | Время задачи, мин | Токенов до первого ответа, с | Контекстное окно |
| --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 Max, Default Fallback | 65 | 26.54 | 41.6 | 206.94 | 1M |
| GPT-6.2 Astra Max | 62 | 4.00 | 14.2 | 162.48 | 1M |
| Gemini 4 Neon Xhigh | 61 | 6.44 | 25.8 | 57.51 | 1M |
| Gemini 4 Carbon High | 60 | 7.76 | 33.7 | 68.26 | 1M |
| Claude Opus 5.5 Max, Default Fallback | 59 | 10.04 | 25.3 | 351.79 | 1M |
| GPT-6.2 Sol Max | 57 | 1.01 | 10.1 | 85.47 | 1M |
| Claude Sonnet 5.5 Max, Default Fallback | 55 | 10.02 | 31.4 | 255.33 | 1M |
| Gemini 4 Hydrogen Xhigh | 54 | 3.16 | 16.4 | 52.58 | 1M |
| GPT-6.1 Terra Max | 51 | 0.96 | 14.4 | 160.28 | 1M |
| Gemini 4 Argon High | 50 | 9.95 | 24.2 | 35.84 | 1M |
| Muse Wonder Full Max | 50 | -- | -- | -- | 1M |
| Kimi K3.1 Pro | 46 | 3.68 | 36.9 | 145.10 | 1M |
| Muse Wonder Max | 44 | 6.95 | 14.9 | 24.01 | 1M |
| Qwen4 Max | 43 | 3.27 | 26.4 | 99.17 | 984k |

### Context Window (контекстное окно)

Лимит контекстного окна в токенах; больше — лучше (Artificial Analysis).

| Модель | Контекстное окно |
| --- | --- |
| Llama 4 Scout | 10M |
| GPT-4.1 | 1M |
| Llama 4 Maverick | 1M |
| Gemini 2.5 Flash (Reasoning) | 1M |
| Gemini 2.5 Pro | 1M |
| Nova Premier | 1M |
| MiniMax M1 80k | 1M |
| Grok 4 | 256k |
| o4-mini (high) | 200k |
| o3-pro | 200k |
| o3 | 200k |
| Claude 4 Sonnet Thinking | 200k |
| Claude 4 Opus Thinking | 200k |
| Magistral Small | 128k |
| DeepSeek V3 0324 (Mar '25) | 128k |
| DeepSeek R1 0528 (May '25) | 128k |
| Kimi K2 | 128k |
| Qwen3 235B (Reasoning) | 128k |
| GPT-4o (Nov '24) | 128k |
| Solar Pro 2 (Reasoning) | 65.5k |

## Объём вычислений и стоимость обучения

### Рост вычислительных затрат

Диаграммы рассеяния «Training compute (FLOPs) of milestone Machine Learning systems over time» показывают вычислительные затраты на обучение ключевых систем машинного обучения; пунктиром проведена линия тренда.

| График | Число систем $n$ | Период | Шкала FLOPs | Выделенные эры |
| --- | --- | --- | --- | --- |
| Первый | 121 | 1952–2022 | $10^2$–$10^{24}$ | Pre-Deep Learning Era (до ~2010); Deep Learning Era (~2010–2014); Large-Scale Era (~2014–2022) |
| Второй | 102 | 2011–2022 | $10^{14}$–$10^{25}$ | Deep Learning Era (~2011–2016); Large-Scale Era (~2016–2022) |

На втором графике отмечены вехи, в том числе Feedforward NN, 2-layer MLP (MNIST), RNN, DQN, AlexNet, Word2Vec (large), ResNet, AlphaGo, AlphaGo Zero, AlphaZero, Transformer, BERT, GPT-2, GPT-3, Gopher, PaLM, Megatron-Turing NLG 530B, AlphaFold.

```mermaid
flowchart LR
    Pre["Pre-Deep Learning Era: до ~2010"] --> DL["Deep Learning Era: ~2010–2014, на втором графике ~2011–2016"] --> LS["Large-Scale Era: ~2014–2022, на втором графике ~2016–2022"]
```

### Таблица вычислительных затрат моделей

| Модель | Суммарные вычисления обучения, PF-дней | Суммарные вычисления обучения, FLOPs | Параметры, млн | Токены обучения, млрд | FLOPs на параметр на токен | Множитель для обратного прохода | FLOPs прямого прохода на активный параметр на токен | Доля активных параметров на токен |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5-Small | 2.08E+00 | 1.80E+20 | 60 | 1,000 | 3 | 3 | 1 | 0.5 |
| T5-Base | 7.64E+00 | 6.60E+20 | 220 | 1,000 | 3 | 3 | 1 | 0.5 |
| T5-Large | 2.67E+01 | 2.31E+21 | 770 | 1,000 | 3 | 3 | 1 | 0.5 |
| T5-3B | 1.04E+02 | 9.00E+21 | 3,000 | 1,000 | 3 | 3 | 1 | 0.5 |
| T5-11B | 3.82E+02 | 3.30E+22 | 11,000 | 1,000 | 3 | 3 | 1 | 0.5 |
| BERT-Base | 1.89E+00 | 1.64E+20 | 109 | 250 | 6 | 3 | 2 | 1.0 |
| BERT-Large | 6.16E+00 | 5.33E+20 | 355 | 250 | 6 | 3 | 2 | 1.0 |
| RoBERTa-Base | 1.74E+01 | 1.50E+21 | 125 | 2,000 | 6 | 3 | 2 | 1.0 |
| RoBERTa-Large | 4.93E+01 | 4.26E+21 | 355 | 2,000 | 6 | 3 | 2 | 1.0 |
| GPT-3 Small | 2.60E+00 | 2.25E+20 | 125 | 300 | 6 | 3 | 2 | 1.0 |
| GPT-3 Medium | 7.42E+00 | 6.41E+20 | 356 | 300 | 6 | 3 | 2 | 1.0 |
| GPT-3 Large | 1.58E+01 | 1.37E+21 | 760 | 300 | 6 | 3 | 2 | 1.0 |
| GPT-3 XL | 2.75E+01 | 2.38E+21 | 1,320 | 300 | 6 | 3 | 2 | 1.0 |
| GPT-3 2.7B | 5.52E+01 | 4.77E+21 | 2,650 | 300 | 6 | 3 | 2 | 1.0 |
| GPT-3 6.7B | 1.39E+02 | 1.20E+22 | 6,660 | 300 | 6 | 3 | 2 | 1.0 |
| GPT-3 13B | 2.68E+02 | 2.31E+22 | 12,850 | 300 | 6 | 3 | 2 | 1.0 |
| GPT-3 175B | 3.64E+03 | 3.14E+23 | 174,600 | 300 | 6 | 3 | 2 | 1.0 |

### Время обучения LLaMA 3.1

- 405 млрд параметров;
- 15.6 трлн токенов;
- $3.8 \times 10^{25}$ FLOPs на обучение;
- 16000 GPU NVIDIA H100 (400 TFLOPs);
- продолжительность обучения — 70 дней;
- стоимость GPU NVIDIA H100 — 2 долл./час, итого 52 млн долларов.

### Grok 4 (апрель 2025)

- Усиленное обучение на гигантском кластере Colossus из 200 000 GPU.

## Бенчмарки понимания языка

### GLUE Tasks — General Language Understanding Evaluation

Источник: [gluebenchmark.com/tasks](https://gluebenchmark.com/tasks/).

| Задача | Идентификатор | Метрика |
| --- | --- | --- |
| The Corpus of Linguistic Acceptability | CoLA | Matthew's Corr |
| The Stanford Sentiment Treebank | SST | Accuracy |
| Microsoft Research Paraphrase Corpus | MRPC | F1 / Accuracy |
| Semantic Textual Similarity Benchmark | STS-B | Pearson-Spearman Corr |
| Quora Question Pairs | QQP | F1 / Accuracy |
| MultiNLI Matched | MNLI | Accuracy |
| MultiNLI Mismatched | QNLI | Accuracy |
| Question NLI | SQuAD2.0 | Accuracy |
| Recognizing Textual Entailment | RTE | Accuracy |
| Winograd NLI | WNLI | Accuracy |
| Diagnostics Main | — | Matthew's Corr |

Проверяемые аспекты:

- лексическая семантика;
- структура предикатов и аргументов;
- логика;
- знание и здравый смысл.

### Microsoft Research Paraphrase Corpus (MRPC)

**Пример 1.**

- Researchers announced Thursday they've completed the genetic blueprint of the blight-causing culprit responsible for sudden oak death.
- Scientists have figured out the complete genetic code of a virulent pathogen that has killed tens of thousands of California native oaks.
- В четверг исследователи объявили о завершении генетической модели возбудителя фитофтороза, ответственного за внезапную гибель дубов.
- Ученые расшифровали полный генетический код опасного патогена, уничтожившего десятки тысяч местных дубов Калифорнии.

**Пример 2.**

- And they think the protein probably is involved in the spread of other forms of cancer.
- They researchers say the research could be relevant to other forms of cancer.
- Tokyo Electric Power Co., Asia's largest power company, won approval to restart the first of 17 nuclear reactors it shut down after it admitted falsifying inspection reports.
- Tokyo Electric Power Co., Asia's largest power company, restarted the first of 17 nuclear reactors it shut down after admitting it falsified inspection reports.

### SQuAD

- Статья: Endangered Species Act.
- Параграф: «. . . Other legislation followed, including the Migratory Bird Conservation Act of 1929, a 1937 treaty prohibiting the hunting of right and gray whales, and the Bald Eagle Protection Act of 1940. These later laws had a low cost to society—the species were relatively rare—and little opposition was raised.»
- Question 1: Which laws faced significant opposition?
- Plausible Answer: later laws.
- Question 2: What was the name of the 1937 treaty?
- Plausible Answer: Bald Eagle Protection Act.

### Winograd NLI

- The city councilmen refused the demonstrators a permit because **they feared** violence.
- The city councilmen refused the demonstrators a permit because **they advocated** violence.

### GLUE 2019

График показывает результаты моделей на GLUE в 2019 году: по вертикали — оценка от 0.5 до 1.2, сплошная чёрная линия — уровень человека (Human Performance = 1.0), штриховая линия — GLUE Score; точками отмечены значения по девяти задачам (CoLA, SST-2, MRPC, STS-B, QQP, MNLI, QNLI, RTE, WNLI).

| Модель | GLUE Score (приблизительно по графику) |
| --- | --- |
| BiLSTM+ELMo+Attn | 0.80 |
| OpenAI GPT | 0.83 |
| BERT + Single-task Adapters | 0.92 |
| BERT (Large) | 0.93 |
| BERT on STILTs | 0.94 |
| BERT + BAM | 0.94 |
| SemBERT | 0.95 |
| Snorkel MeTaL | 0.95 |
| ALICE (Large) | 0.96 |
| MT-DNN (ensemble) | 1.01 |

### SuperGLUE (NeurIPS 2019)

Источник: [super.gluebenchmark.com](https://super.gluebenchmark.com/).

| Задача | Идентификатор | Метрика |
| --- | --- | --- |
| Boolean Questions, Clark et al., 2019 | BoolQ | Accuracy |
| CommitmentBank, De Marneffe et al., 2019 | CB | F1 / Accuracy |
| Choice of Plausible Alternatives, Roemmele et al., 2011 | COPA | F1 / Accuracy |
| Multi-Sentence Reading Comprehension, Khashabi et al., 2018 | MultiRC | F1 / EM |
| Reading Comprehension with Commonsense Reasoning Dataset, Zhang et al., 2018 | ReCoRD | F1 / EM |
| Recognizing Textual Entailment | RTE | Accuracy |
| Word-in-Context, Pilehvar and Camacho-Collados, 2019 | WiC | Accuracy |
| Winograd Schema Challenge, Levesque et al., 2012 | WSC | Accuracy |

### Примеры SuperGLUE

| Задача | Пример |
| --- | --- |
| BoolQ | **Passage:** Barq’s– Barq’s is an American soft drink. Its brand of root beer is notable for having caffeine. Barq’s, created by Edward Barq and bottled since the turn of the 20th century, is owned by the Barq family but bottled by the Coca-Cola Company. It was known as Barq’s Famous Olde Tyme Root Beer until 2012.<br>**Question:** is barq’s root beer a pepsi product<br>**Answer:** No |
| CB | **Text:** B: And yet, uh, I we-, I hope to see employer based, you know, helping out. You know, child, uh, care centers at the place of employment and things like that, that will help out. A: Uh-huh. B: What do you think, do you think we are, setting a trend?<br>**Hypothesis:** they are setting a trend<br>**Entailment:** Unknown |
| COPA | **Premise:** My body cast a shadow over the grass.<br>**Question:** What’s the CAUSE for this?<br>**Alternative 1:** The sun was rising.<br>**Alternative 2:** The grass was cut.<br>**Correct Alternative:** 1 |
| MultiRC | **Paragraph:** Susan wanted to have a birthday party. She called all of her friends. She has five friends. Her mom said that Susan can invite them all to the party. Her first friend could not go to the party because she was sick. Her second friend was going out of town. Her third friend was not so sure if her parents would let her. The fourth friend said maybe. The fifth friend could go to the party for sure. Susan was a little sad. On the day of the party, all five friends showed up. Each friend had a present for Susan. Susan was happy and sent each friend a thank you card the next week<br>**Question:** Did Susan’s sick friend recover?<br>**Candidate answers:** Yes, she recovered (T), No (F), Yes (T), No, she didn’t recover (F), Yes, she was at Susan’s party (T) |
| RTE | **Text:** Dana Reeve, the widow of the actor Christopher Reeve, has died of lung cancer at age 44, according to the Christopher Reeve Foundation.<br>**Hypothesis:** Christopher Reeve had an accident.<br>**Entailment:** False |
| WiC | **Context 1:** Room and **board**.<br>**Context 2:** He nailed **boards** across the windows.<br>**Sense match:** False |
| ReCoRD | **Paragraph:** (CNN) Puerto Rico on Sunday overwhelmingly voted for statehood. But Congress, the only body that can approve new states, will ultimately decide whether the status of the US commonwealth changes. Ninety-seven percent of the votes in the nonbinding referendum favored statehood, an increase over the results of a 2012 referendum, official results from the State Electoral Commission show. It was the fifth such vote on statehood. "Today, we the people of Puerto Rico are sending a strong and clear message to the US Congress ... and to the world ... claiming our equal rights as American citizens, Puerto Rico Gov. Ricardo Rossello said in a news release. @highlight Puerto Rico voted Sunday in favor of US statehood<br>**Query:** For one, they can truthfully say, “Don’t blame me, I didn’t vote for them,” when discussing the &lt;placeholder&gt; presidency<br>**Correct Entities:** US |
| WSC | **Text:** Mark told Pete many lies about himself, which Pete included in his book. He should have been more truthful.<br>**Coreference:** False |

## Российские LLM

### GigaChat (Сбер)

- 2023 год — версия на 29 млрд параметров.
- 2025 год — второе поколение с модификациями Lite, Pro и Max.
- Модель поддерживает мультимодальность (работа с изображениями, аудио, видео), интегрирована в продукты Сбера (ассистент «Салют», сервисы «Домклик») и доступна через API для бизнеса. В GigaChat внедрён поисковый слой GigaSearch для повышения актуальности ответов.

### YandexGPT (Яндекс)

- Запущен в мае 2023 года.
- 2025 год — версия YandexGPT 5 Lite с 8 млрд параметров. Модель доступна в открытом доступе на Hugging Face и используется в «Алисе», Яндекс.Браузере и других продуктах.

### T-Pro (Т-Банк)

- 2025 год — T-Pro 2.0 — первая российская открытая LLM с гибридным режимом рассуждений. Модель содержит 32 млрд параметров и подходит для создания ИИ-агентов.

### Cotype (МТС)

- 2024 год — в четырёх версиях: Light (8 млрд параметров), Plus (13 млрд), Pro (70 млрд) и Nano (опенсорс).

## RussianSuperGLUE

| Название | Тип задачи | Идентификатор | Метрика | Размер (обуч/вал/тест) |
| --- | --- | --- | --- | --- |
| LiDiRus диагностика | Диагностика | LiDiRus | Кор, коэффициент Мэтью | 0/0/1104 |
| Russian Commitment Bank | Логический вывод | RCB | Средняя F1/ Точность | 438/220/438 |
| Choice of Plausible Alternatives for Russian language | Здравый смысл | PARus | Точность | 400/100/500 |
| Russian Multi-Sentence Reading Comprehension | Машинное чтение | MuSeRC | F1a / EM | 500/100/322 |
| Textual Entailment Recognition for Russian | Логический вывод | TERRa | Точность | 2616/307/3198 |
| Russian Words in Context (based on RUSSE) | Здравый смысл | RUSSE | Точность | 19845/8508/18892 |
| The Winograd Schema Challenge | Причинно-след. связь | RWSD | Точность | 606/204/154 |
| Yes/no Question Answering Dataset for the Russian | Знание | DaNetQA | Точность | 1749/821/805 |
| Russian Reading Comprehension with Commonsense Reasoning | Машинное чтение | RuCoS | F1 / EM | 72193/7577/7257 |

### Примеры RussianSuperGLUE

| Задача | Пример |
| --- | --- |
| Russian WiC - RUSSE | **Контекст 1:** Бурые ковровые **дорожки** заглушали шаги<br>**Контекст 2:** Приятели решили выпить на **дорожку** в местном баре<br>**Ответ:** Ложь |
| TERRa | **Контекст 1:** Автор поста написал в комментарии, что прорвалась канализация.<br>**Контекст 1:** Автор поста написал про канализацию.<br>**Ответ:** логическое следствие |
| PARus | **Текст:** Гости вечеринки прятались за диваном.<br>**Вариант 1:** Это была вечеринка-сюрприз.<br>**Вариант 2:** Это был день рождения.<br>**Задача:** причина<br>**Ответ:** 1 |
| RCB | **Текст:** Сумма ущерба составила одну тысячу рублей. Уточняется, что на место происшествия выехала следственная группа, которая установила личность злоумышленника. Им оказался местный житель, ранее судимый за подобное правонарушение.<br>**Гипотеза:** Ранее местный житель совершал подобное правонарушение.<br>**Ответ:** Вывод |
| DaNetQA | В период с 1969 по 1972 год по программе «Аполлон» было выполнено 6 полётов с посадкой на Луне. Всего на Луне высаживались 12 астронавтов США. Список космонавтов Список космонавтов — участников орбитальных космических полётов Список астронавтов США — участников орбитальных космических полётов Список космонавтов СССР и России — участников космических полётов Список женщин-космонавтов Список космонавтов, посещавших МКС Энциклопедия астронавтики.<br>**Question:** Был ли человек на луне?<br>**Answer:** Да |
| RWSD | **Кубок** не помещается в коричневый **чемодан**, потому что **он** слишком большой.<br>**Контекст 1:** чемодан<br>**Контекст 2:** он слишком большой<br>**Sense match:** Ложь |
| RuCoS | Мать двух мальчиков, брошенных отцом в московском аэропорту Шереметьево, забрала их. Об этом сообщили ТАСС в пресс-службе министерства образования и науки Хабаровского края. Сейчас младший ребенок посещает детский сад, а старший ходит в школу. В учебных заведениях с ними по необходимости работают штатные психологи. Также министерство социальной защиты населения рассматривает вопрос о бесплатном оздоровлении детей в летнее время. Через несколько дней после того, как Виктор Гаврилов бросил своих детей в аэропорту, он явился с повинной к следователям в городе Батайске Ростовской области. Бросившего детей в Шереметьево отца задержали за насилие над женой. Россиянина заподозрили в истязании брошенных в Шереметьево детей. Оставивший двоих детей в Шереметьево россиянин сам пришел к следователям.<br>**Query:** 26 января &lt;placeholder&gt; бросил сыновей в возрасте пяти и семи лет в Шереметьево.<br>**Answers:** Виктор Гаврилов |

## Параметрически эффективное дообучение (PEFT)

Parameter-Efficient Fine-Tuning (PEFT) — параметрически эффективное дообучение.

### Low-rank adaptation (LoRA)

- LoRA — метод, разработанный командой Hugging Face и Beijing Academy of Artificial Intelligence, предназначенный для дообучения больших языковых моделей с минимальной потерей эффективности.
- Главная цель LoRA — минимизировать количество обновляемых параметров модели, позволив повторно использовать значительную часть первоначальной предварительной подготовки модели.

Формула преобразования:

$$\mathbf{W}_o \mathbf{x} + \mathbf{b} \;\longrightarrow\; (\mathbf{W}_o + \mathbf{U}\mathbf{V}^{\mathsf T})\mathbf{x} + \mathbf{b},$$

где $\mathbf{W}_o$ — исходные веса слоя, $\mathbf{U}\mathbf{V}^{\mathsf T}$ — низкоранговая поправка, $\mathbf{x}$ — вход, $\mathbf{b}$ — смещение.

```mermaid
flowchart LR
    X["Вход x"] --> W0["W_o: исходные веса"]
    X --> UV["U V^T: низкоранговая поправка"]
    W0 --> Out["(W_o + U V^T) x + b"]
    UV --> Out
```

Пример низкорангового разложения (ранг 1):

$$\begin{pmatrix}
-8 & -2 & -6 & 6\\
-4 & -1 & -3 & 3\\
28 & 7 & 21 & -21\\
24 & 6 & 18 & -18
\end{pmatrix}
=
\begin{pmatrix}
-2\\ -1\\ 7\\ 6
\end{pmatrix}
\begin{pmatrix}
4 & 1 & 3 & -3
\end{pmatrix}.$$

Матрица 4×4 представлена как произведение столбца $U$ (4×1) и строки $V$ (1×4).

## Квантование языковых моделей

### Основные понятия

Квантование — перевод весов модели из 32-битного формата (float32) в более компактные форматы: float16, int8, int4 и т. д.

Цели квантования:

- уменьшить размер модели (в 2–8 раз);
- сократить использование VRAM;
- ускорить инференс.

### Методы квантования

- **GPTQ (Generalized Post-Training Quantization)** — метод постобученного квантования, при котором веса модели переводятся в int4 или int8 после завершения обучения.
- **GGUF (GPT-Generated Unified Format)** — специальный формат, разработанный для llama.cpp и совместимых проектов (KoboldCpp, LM Studio, Ollama).
- **QLoRA (Quantized Low-Rank Adapter)** — способ дообучать большие модели, используя 4-битное квантование и адаптеры.
- **BitNet** — 1 бит.
- **BitNet 1.58b** — веса -1, 0, 1.

| Метод | Можно обучать | Подходит для | Аппаратные требования |
| --- | --- | --- | --- |
| GPTQ | Нет | Быстрый инференс на GPU | GPU с 8–16 ГБ VRAM |
| GGUF | Нет | Запуск на CPU, offline | CPU (даже слабый) |
| QLoRA | Да | Дообучение на GPU | GPU от 24 ГБ VRAM |

### GPTQ: постановка задачи и алгоритм

Задача квантования слоя:

$$\arg\min_{\hat{\mathbf{W}}_l} \left\lVert \mathbf{W}_l \mathbf{X}_l - \hat{\mathbf{W}}_l \mathbf{X}_l \right\rVert_F^2,$$

где $\mathbf{W}_l$ — матрица весов слоя $l$, $\mathbf{X}_l$ — матрица активаций, $\hat{\mathbf{W}}_l$ — квантованная матрица весов, $\lVert \cdot \rVert_F$ — норма Фробениуса.

1. Загрузка предобученной модели и выбор калибровочного набора данных.
2. Послойная обработка (начиная с последнего слоя):
   - для каждого слоя собирается статистика активаций на калибровочном наборе;
   - вычисляется обратная ковариационная матрица активаций;
   - оптимизируются параметры квантования (масштаб и смещение) для минимизации ошибки.
3. Блочное квантование:
   - квантование по столбцам в блоках определённого размера;
   - для каждого столбца внутри блока вычисляется ошибка квантования и корректируются параметры;
   - в некоторых реализациях (например, AutoGPTQ) каждая строка матрицы весов квантует независимо для нахождения оптимальной версии весов.
4. Коррекция ошибки: после квантования каждого слоя ошибка распространяется на последующие слои, что учитывается при квантовании следующих слоёв.

```mermaid
flowchart LR
    S1["1. Загрузка модели и калибровочный набор"] --> S2["2. Послойная обработка с последнего слоя"]
    S2 --> S3["3. Блочное квантование по столбцам"]
    S3 --> S4["4. Коррекция ошибки на последующих слоях"]
```

### Форматы чисел и точность

**Объём памяти для 70 млрд параметров.**

$$64\text{-bits} = \frac{64}{8} \times 70\text{B} \approx 560\ \text{GB},$$

$$32\text{-bits} = \frac{32}{8} \times 70\text{B} \approx 280\ \text{GB},$$

$$16\text{-bits} = \frac{16}{8} \times 70\text{B} \approx 140\ \text{GB}.$$

**FP16 на примере числа $\pi$.**

| Поле | Бит | Значение |
| --- | --- | --- |
| Sign (знак) | 1 | 0 |
| Exponent (экспонента) | 5 | 10000 |
| Significand / Mantissa (мантисса) | 10 | 1001001000 |

Вычисление:

$$\text{exp} = 2^4 = 16,\qquad \text{bias} = 2^{b-1}-1 = 2^{5-1}-1 = 15,$$

$$\text{exp} - \text{bias} = 16 - 15 = 1,$$

$$\text{fraction} = 2^{-1} + 2^{-4} + 2^{-7} = 0.5703125,$$

$$(-1)^0 \times 2^1 \times (2^0 + 0.5703125) = 3.140625.$$

Сравнение FP32 и FP16 для исходного значения 3.1415927:

| Формат | Биты | Вычисление | Значение | Точность |
| --- | --- | --- | --- | --- |
| FP32 | 0 10000000 10010010000111111011011 | $(-1)^0 \times 2^1 \times 1.5707964$ | 3.1415927410125732 | higher precision |
| FP16 | 0 10000 1001001000 | $(-1)^0 \times 2^1 \times 1.5703125$ | 3.140625 | lower precision |

**Форматы битовых полей.**

| Формат | Всего бит | Знак | Экспонента | Мантисса |
| --- | --- | --- | --- | --- |
| FP32 | 32 | 1 | 8 | 23 |
| TF32 | 19 | 1 | 8 | 10 |
| FP16 | 16 | 1 | 5 | 10 |
| BF16 | 16 | 1 | 8 | 7 |

**Точность и динамический диапазон.**

Точность — расстояние между двумя соседними представимыми значениями; динамический диапазон — интервал представимых чисел.

| Формат | Диапазон представимых значений | Точность | Динамический диапазон |
| --- | --- | --- | --- |
| FP32 | от $-3.4 \times 10^{38}$ до $3.4 \times 10^{38}$ | высокая | широкий |
| BF16 | от $-3.4 \times 10^{38}$ до $3.4 \times 10^{38}$ | ниже, чем у FP32 (мантисса 7 бит) | такой же, как у FP32 |
| FP16 | от $-65504$ до $65504$ | ниже, чем у FP32 | меньше, чем у FP32 и BF16 |
| INT8 | от $-127$ до $127$ | равномерная сетка | существенно меньше |

**Переход FP32 → 16-битные форматы и INT8.**

- FP32: значение 3.1415927410125732 на диапазоне $\pm 3.4 \times 10^{38}$.
- FP16: значение 3.140625 на диапазоне $\pm 65504$ (1 бит знака, 5 бит экспоненты, 10 бит мантиссы).
- BF16 (brain-float 16): значение 3.140625 на диапазоне $\pm 3.4 \times 10^{38}$ (1 бит знака, 8 бит экспоненты, 7 бит мантиссы).
- INT8 (signed): значение 3 на диапазоне от $-127$ до $127$ (1 бит знака и 7 бит значения).

**Иллюстрация квантования.** Исходное изображение сравнивается с «квантованным», построенным всего из 8 цветов: при сокращении палитры теряются плавные переходы и мелкие детали.

### Симметричное квантование

Диапазон симметричен относительно нуля: $[-\alpha, \alpha]$, где $\alpha$ — максимальное абсолютное значение (в примере $\alpha = 10.8$). Отображение выполняется в знаковый INT8 $[-127, 127]$.

$$S = \frac{2^{b-1}-1}{\alpha},$$

$$x_{\text{quantized}} = \operatorname{round}(S \cdot x),$$

$$x_{\text{dequantized}} = \frac{x_{\text{quantized}}}{S}.$$

| Значения FP32 | 5.47 | 3.08 | -7.59 | 0 | -1.95 | -4.57 | 10.8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Значения INT8 | 64 | 36 | -89 | 0 | -23 | -54 | 127 |

Ноль в FP32 отображается в ноль в INT8.

### Асимметричное квантование

Диапазон задаётся границами $[\beta, \alpha]$, где $\beta$ — минимальное значение, $\alpha$ — максимальное значение (в примере $\beta = -7.59$, $\alpha = 10.8$). Отображение выполняется в INT8 $[-128, 127]$.

$$S = \frac{128 - (-127)}{\alpha - \beta} = \frac{255}{\alpha - \beta},$$

$$z = \operatorname{round}(-S \cdot \beta) - 2^{b-1},$$

$$x_{\text{quantized}} = \operatorname{round}(S \cdot x + z),$$

$$x_{\text{dequantized}} = \frac{x_{\text{quantized}} - z}{S}.$$

| Значения FP32 | 5.47 | 3.08 | -7.59 | 0 | -1.95 | -4.57 | 10.8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Значения INT8 | 53 | 20 | -128 | -23 | -50 | -86 | 127 |

Ноль в FP32 не совпадает с нулём в INT8: значению 0 соответствует код -23 (zero point $z$).

### Ошибка квантования при деквантировании

Матрица FP32, результат квантования в INT8 и восстановленная матрица FP32:

$$\mathbf{X} =
\begin{pmatrix}
5.47 & 3.08 & -7.59\\
0 & -1.95 & -4.57\\
10.8 & 3.02 & -1.92
\end{pmatrix}
\xrightarrow{\text{quantize}}
\mathbf{X}_q =
\begin{pmatrix}
64 & 36 & -89\\
0 & -23 & -54\\
127 & 36 & -23
\end{pmatrix}
\xrightarrow{\text{dequantize}}
\hat{\mathbf{X}} =
\begin{pmatrix}
5.44 & 3.06 & -7.54\\
0 & -1.96 & -4.59\\
10.8 & 3.06 & -1.96
\end{pmatrix}.$$

Матрица ошибки квантования (как на слайде):

$$\mathbf{X} - \hat{\mathbf{X}} =
\begin{pmatrix}
0.03 & 0.02 & 0.05\\
0 & -0.01 & -0.02\\
0 & -0.04 & -0.04
\end{pmatrix}.$$

### Выбросы

Значения FP32: $[-0.59, -0.21, -0.07, 0.13, 0.28, 0.57, 256]$. Выброс 256 намного расширяет диапазон и снижает точность представления остальных значений. При ограничении диапазона до $[-5, 5]$ выброс отсекается (clipped) к границе, после чего диапазон $[-5, 5]$ отображается в INT8 $[-127, 127]$; типичные значения сохраняют разрешение.

| Параметр | Значение |
| --- | --- |
| Типичные значения | от -0.59 до 0.57 |
| Выброс | 256 |
| Диапазон после ограничения | $[-5, 5]$ |
| Диапазон INT8 | $[-127, 127]$ |

### Калибровка

Линейное преобразование слоя:

$$\mathbf{Y} = \mathbf{W}\mathbf{X} + \mathbf{b}.$$

| Элемент | Роль | Тип значений |
| --- | --- | --- |
| $\mathbf{W}$ | weight (вес) | static (статические) |
| $\mathbf{b}$ | bias (смещение) | static (статические) |
| $\mathbf{X}$ | input (вход) | dynamic values / activations |
| $\mathbf{Y}$ | output (выход) | dynamic values / activations |

### Динамическое квантование

Диапазон активаций $[\beta, \alpha]$ определяется по текущим активациям для каждого блока/слоя; статистика собирается на лету, и параметры квантования пересчитываются для каждого входа.

```mermaid
flowchart LR
    X["Вход X1, X2"] --> L["Слои сети"]
    L --> A["Блоки активаций"]
    A --> Stats["Сбор статистики: β, α по текущим активациям"]
    Stats --> SQ["S = 255 / (α − β), Z = round(−S · β) − 128"]
    SQ --> Q["x_q = round(S · x + Z)"]
```

Формулы:

$$S = \frac{255}{\alpha - \beta},\qquad Z = \operatorname{round}(-S \cdot \beta) - 128,$$

$$x_{\text{quantized}} = \operatorname{round}(S \cdot x + Z).$$

### Статическое квантование

Диапазон активаций определяется заранее по калибровочному набору данных; полученные $S$ и $Z$ фиксируются и используются при инференсе.

```mermaid
flowchart LR
    D["Калибровочный набор"] --> M["LLM"]
    M --> A["Распределения активаций слоёв"]
    A --> R["Общий диапазон: β, α"]
    R --> F["S = 255 / (α − β), Z = round(−S · β) − 128"]
```

$$S = \frac{255}{\alpha - \beta},\qquad Z = \operatorname{round}(-S \cdot \beta) - 128.$$

### GPTQ: пример пошагового квантования

Матрица весов FP32 и обратная матрица Гессе (inverse sensitivity):

$$\mathbf{W} =
\begin{pmatrix}
0.5 & 0.3 & -0.1\\
-0.2 & 0.6 & 0.4\\
0.1 & -0.4 & 0.8
\end{pmatrix},
\qquad
\mathbf{H}^{-1} =
\begin{pmatrix}
0.2 & 0.8 & 0.3\\
0.6 & 0.1 & 0.5\\
0.9 & 0.3 & 0.5
\end{pmatrix}.$$

Квантование элемента 0.5:

$$\text{FP32 } 0.5 \xrightarrow{\text{zero-point quantization}} \text{INT4 } 0.33 \xrightarrow{\text{dequantize}} \text{FP32 } 0.297.$$

Гессиан-взвешенная ошибка квантования:

$$q = \frac{x_1 - \hat{x}_1}{h_1} = \frac{0.5 - 0.297}{0.2} = 0.203.$$

Обновление следующего веса:

$$x_2 = x_2 + q \cdot h_2 = 0.3 + 0.203 \cdot 0.8 = 0.4624.$$

Исходные и обновлённые веса (как на слайде):

$$\mathbf{W}_{\text{original}} =
\begin{pmatrix}
0.5 & 0.3 & 0.1\\
-0.2 & 0.6 & 0.4\\
0.1 & -0.4 & 0.8
\end{pmatrix},
\qquad
\mathbf{W}_{\text{updated}} =
\begin{pmatrix}
0.5 & 0.4624 & 0.1203\\
-0.2 & 0.6 & 0.4\\
0.1 & -0.4 & 0.8
\end{pmatrix}.$$

### GGUF

Матрица весов разбивается на super block и sub block; для каждого блока задаётся масштаб по максимальному абсолютному значению ($\alpha$).

$$x_{\text{quantized}} = s \cdot x \quad \text{(absmax quantization)},$$

$$x_{\text{quantized}} = s_{\text{sub}} \cdot x \quad \text{(absmax quantization)},$$

где масштаб суб-блока $s_{\text{sub}}$ квантуется с использованием масштаба супер-блока $s_{\text{super}}$.

### Обучение с учётом квантования (QAT)

При обучении между слоями вставляются операции «фиктивного» квантования: выход слоя в FP32 квантуется в INT4 и сразу деквантизуется обратно в FP32 перед входом в следующий слой.

```mermaid
flowchart LR
    In["Вход, FP32"] --> L1["Layer 1"] --> Out["Выход, FP32"] --> Q["quantize → INT4"] --> DQ["dequantize → FP32"] --> In2["Вход, FP32"] --> L2["Layer 2"]
```

### BitNet и BitNet 1.58b

**Архитектура.** В исходной схеме Transformer линейные слои в Multi-Head Attention (Q, K, V, Concat, выходной Linear) и в Feed-Forward Network (Linear, GELU, Linear) имеют формат FP16, после внимания и FFN стоят Add & Norm.

```mermaid
flowchart TD
    X["Вход"] --> A["Multi-Head Attention: Q, K, V (Linear), Concat, Linear"]
    A --> N1["Add & Norm"]
    N1 --> F["Feed-Forward Network: Linear, GELU, Linear"]
    F --> N2["Add & Norm"]
    N2 --> Y["Выход"]
```

В BitNet линейные слои заменяются на BitLinear: веса 1-битные, активации INT8; в схеме на месте Add & Norm показано умножение (⊗). На схеме умножения матриц $\mathbf{Y} = \mathbf{W}\mathbf{X}$ матрица весов $\mathbf{W}$ 1-битная, а активации $\mathbf{X}$ и $\mathbf{Y}$ — INT8.

```mermaid
flowchart TD
    X["Вход"] --> A["Multi-Head Attention: Q, K, V (BitLinear), Concat, BitLinear"]
    A --> N1["Умножение (⊗)"]
    N1 --> F["Feed-Forward Network: BitLinear, GELU, BitLinear"]
    F --> N2["Умножение (⊗)"]
    N2 --> Y["Выход"]
```

| Компонент | Схема с Linear | BitNet |
| --- | --- | --- |
| Линейные слои | Linear = FP16 | BitLinear = 1 бит |
| Веса | FP16 | 1 бит |
| Активации | FP16 | INT8 |
| Блок после внимания и FFN | Add & Norm | Умножение (⊗) |

**Квантование весов.** Исходные веса (INT8) имеют распределение со средним $\alpha$; после сдвига к нулю они квантуются в значения $-1$ и $1$:

$$\tilde{\mathbf{w}} = \operatorname{Sign}(\mathbf{w} - \alpha),$$

где $\alpha$ — среднее значение весов; $\beta$ — среднее абсолютное значение (average absolute value).

**Квантование активаций.** Вход $\mathbf{X}$ в FP16 проходит Layer Normalization и absmax-квантование с масштабом $\alpha$ (наибольшее абсолютное значение):

$$\mathbf{X}_{\text{INT8}} = \operatorname{round}\left(\frac{2^{b-1}}{\alpha}\cdot \mathbf{X} - \min(\mathbf{X})\right),$$

при этом диапазон масштабируется к $[0, 2^{b-1}]$. Обратное преобразование:

$$\mathbf{Y}_{\text{FP16}} = \mathbf{Y}_{\text{INT8}} \cdot \frac{\alpha \cdot \beta}{2^{b-1}}.$$

**BitNet 1.58b: пример 1 (веса FP16).** Веса:

$$\mathbf{W} =
\begin{pmatrix}
5.4 & 3.0 & -7.5\\
0 & -1.9 & -4.5\\
0.8 & 3.0 & -1.9
\end{pmatrix},
\qquad
\mathbf{X} =
\begin{pmatrix}
X_0\\ X_1\\ X_2
\end{pmatrix}.$$

Первая строка даёт $5.4X_0 + 3.0X_1 + (-7.5)X_2$ — требуются умножение и сложение.

**BitNet 1.58b: пример 2 (веса 1.58-bit).** Веса принимают значения из $\{-1, 0, 1\}$:

$$\mathbf{W} =
\begin{pmatrix}
1 & 0 & -1\\
0 & 1 & 1\\
-1 & 0 & -1
\end{pmatrix},
\qquad
\mathbf{X}_{\text{INT8}} =
\begin{pmatrix}
X_0\\ X_1\\ X_2
\end{pmatrix}.$$

Первая строка даёт $1X_0 + 0X_1 + (-1)X_2 = X_0 - X_2$ — только сложение, что существенно быстрее.

**Absmean-квантование BitNet 1.58b.** Исходные веса FP8 сжимаются к значениям $-1, 0, 1$ по среднему абсолютному значению:

$$\tilde{\mathbf{w}} = \operatorname{round}\left(\frac{\mathbf{w}}{\alpha}\right),$$

где $\alpha$ — (absolute) mean (среднее абсолютное значение). На схеме также указан коэффициент $\beta$ — average absolute value.

### Модификации

- AWQ (Activation-aware weight quantization, 2023).
- SqueezeLLM (Dense-and-Sparse Quantization, 2023).
- SpQR (Sparse-Quantized Representation, 2023).
- QuIP (Quantization with Incoherence Processing, 2023).
- QTIP (Quantization with Trellises and Incoherence Processing, 2024).
- HIGGS (Hadamard Incoherence with Gaussian MSE-optimal GridS, 2024).

## Способность рассуждать

```mermaid
flowchart TD
    R["Способность рассуждать"] --> CoT["Chain-of-Thought (CoT)"]
    R --> SC["Self-Consistency (CoT-SC)"]
    R --> ToT["Tree-of-Thought (ToT)"]
    R --> LP["LLM Programs"]
```

### Техника Chain-of-Thought (CoT)

1. Анализ задачи.
2. Декомпозиция на подзадачи.
3. Системное решение.
4. Альтернативные подходы.
5. Самопроверка.
6. Самокоррекция.

## Диффузионные модели

### Denoising diffusion models

Forward / noising process: выборка данных $p(\mathbf{x}_0)$ превращается в шум. Состояния: $\mathbf{x}_0$ (чистое изображение), $\mathbf{x}_1, \ldots, \mathbf{x}_{T-1}, \mathbf{x}_T$ (чистый шум), при этом $p_T(\mathbf{x}_T) \sim \mathcal{N}(0, I)$.

Reverse / denoising process: выборка шума $p_T(\mathbf{x}_T)$ превращается обратно в данные.

```mermaid
flowchart LR
    A["Данные p0(x0)"] -->|Forward| B["x1 ... x(T−1)"]
    B -->|Forward| C["Шум pT(xT) ~ N(0, I)"]
    C -->|Reverse| D["Данные"]
```

### Diffusion LLM: диффузионные языковые модели

**Diffusion Training: Average of unmasking losses.** MDLM: Expectation over masking rates. Вход $\mathbf{x}$ — последовательность «Masked diffusion for discrete data»; при $t = 0$ часть токенов маскируется, при $t = 1$ модель $\theta$ предсказывает замаскированные токены $\mathbf{x}_\theta^1, \ldots, \mathbf{x}_\theta^L$; ошибки по замаскированным токенам усредняются.

```mermaid
flowchart BT
    A["Вход x: Masked diffusion for discrete data"] --> B["t = 0: маскирование токенов"]
    B --> C["Модель θ"]
    C --> D["t = 1: предсказанные токены xθ"]
    D --> E["Усреднение ошибок по замаскированным токенам"]
```

**Simplified Masked Diffusion LM:**

- masking rate is random, not fixed (маскирование случайное, а не фиксированное);
- objective is a variational lower bound (целевая функция — вариационная нижняя граница);
- admits fast ancestral sampling (допускает быстрое предковое сэмплирование);
- objective is a simple average of MLM losses (целевая функция — простое среднее ошибок MLM);
- improved implementation relative to previous masked diffusion (улучшенная реализация по сравнению с предыдущей masked diffusion).

**Сравнение PPL:**

| Модель | PPL |
| --- | --- |
| Diffusion LM | 118.6 |
| D3PM | 77.5 |
| Diffusion BERT | 63.8 |
| SEDD | 32.8 |
| MDLM (Ours) | 23.0 |
| AR (autoregressive, пунктирная линия) | 20.9 |

Чем ниже PPL, тем лучше; MDLM (23.0) приближается к AR-ориентиру 20.9 и превосходит остальные диффузионные модели на диаграмме.
