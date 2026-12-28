LLM (Large Language Model) Большая языковая модель

# LLM Leaderboard 2025(https://artificialanalysis.ai/)

|**Model**|**Context**<br>**Window**|**Creator**|**License**|**Artificial Analysis**<br>**Intelligence Index**|
|---|---|---|---|---|
|GPT-5(high)|400k|OpenAI|Proprietary|68|
|Grok 4|256k|xAI|Proprietary|65|
|Claude 4.5 Sonnet|1m|Anthropic|Proprietary|63|
|MiniMax-M2|205k|MiniMax|Open|61|
|Gemini 2.5 Pro|1m|Google|Proprietary|60|
|Claude 4.1 Opus|200k|Anthropic|Proprietary|59|
|DeepSeek V3.1 Terminus|128k|DeepSeek|Open|58|
|Qwen3 235B A22B 2507|256k|Alibaba|Open|57|
|GLM-4.6|200k|Z AI|Open|56|
|Magistral Medium 1.2|128k|Mistral|Proprietary|52|
|Seed-OSS-36B-Instruct|512k|ByteDance Seed|Open|52|
|Apriel-v1.5-15B-Thinker|128k|ServiceNow|Open|52|
|Kimi K2 0905|256k|Moonshot AI|Open|50|
|Llama Nemotron Super 49B|||||
|v1.5|128k|NVIDIA|Open|45|
|Ling-1T|128k|InclusionAI|Open|45|
|EXAONE 4.0 32B|131k|LG AI Research|Open|43|

# LLM Leaderboard 2026(https://artificialanalysis.ai/)

|**Model**|**Artificial Analy**<br>**Intelligence**<br>**Index**|**sis**<br>**Cost per**<br>**Task USD**|**Time per Task**<br>**Minutes**|**First Answe**<br>**Token (s)**|**r**<br>**Context**<br>**Window**|
|---|---|---|---|---|---|
|Claude Fable 5.2 Max, Default<br>Fallback|65|$26.54|41.6|206.94|1M|
|GPT-6.2 Astra Max|62|$4.00|14.2|162.48|1M|
|Gemini 4 Neon Xhigh|61|$6.44|25.8|57.51|1M|
|Gemini 4 Carbon High|60|$7.76|33.7|68.26|1M|
|Claude Opus 5.5 Max, Default<br>Fallback|59|$10.04|25.3|351.79|1M|
|GPT-6.2 Sol Max|57|$1.01|10.1|85.47|1M|
|Claude Sonnet 5.5 Max, Default<br>Fallback|<br>55|$10.02|31.4|255.33|1M|
|Gemini 4 Hydrogen Xhigh|54|$3.16|16.4|52.58|1M|
|GPT-6.1 Terra Max|51|$0.96|14.4|160.28|1M|
|Gemini 4 Argon High|50|$9.95|24.2|35.84|1M|
|Muse Wonder Full Max|50|--|--|--|1M|
|Kimi K3.1 Pro|46|$3.68|36.9|145.10|1M|
|Muse Wonder Max|44|$6.95|14.9|24.01|1M|
|Qwen4 Max|43|$3.27|26.4|99.17|984k|

Объем вычислений

Объем вычислений

Объем вычислений

# Время обучения

LLaMA 3.1

• 405 миллиардов параметров

• 15,6 триллионов токенов

• 3,8×10<sup>25</sup> FLOPs – для обучения

• 16000 GPU NVIDIA H100 (400 TFLOPs)

- Продолжительность обучения 70 дней

- GPU NVIDIA H100 – 2$ / час -> 52 миллиона долларов

# Grok 4 (апрель 2025)

• Усиленное обучение на гигантском кластере Colossus из 200 000 GPU

## GLUE Tasks – General Language Understanding Evaluation

https://gluebenchmark.com/tasks/

|**Name**||**Metric**|
|---|---|---|
|The Corpus of Linguistic Acceptability|CoLA|Matthew's Corr|
|The Stanford Sentiment Treebank|SST|Accuracy|
|Microsoft Research Paraphrase Corpus|MRPC|F1/Accuracy|
|Semantic Textual SimilarityBenchmark|STS-B|Pearson-Spearman Corr|
|QuoraQuestion Pairs|QQP|F1/Accuracy|
|MultiNLI Matched|MNLI|Accuracy|
|MultiNLI Mismatched|QNLI|Accuracy|
|Question NLI|SQuAD2.0|Accuracy|
|RecognizingTextual Entailment|RTE|Accuracy|
|Winograd NLI|WNLI|Accuracy|
|Diagnostics Main||Matthew's Corr|

- Лексическая семантика

- Структура предикатов и аргументов

- Логика

- Знание и здравый смысл

## Microsoft Research Paraphrase Corpus

- Researchers announced Thursday they've completed the genetic blueprint of the blight-causing culprit responsible for sudden oak death

- Scientists have figured out the complete genetic code of a virulent pathogen that has killed tens of thousands of California native oaks

- В четверг исследователи объявили о завершении генетической модели возбудителя фитофтороза, ответственного за внезапную гибель дубов.

- Ученые расшифровали полный генетический код опасного патогена, уничтожившего десятки тысяч местных дубов Калифорнии.

## Microsoft Research Paraphrase Corpus

- And they think the protein probably is involved in the spread of other forms of cancer.

- They researchers say the research could be relevant to other forms of cancer.

- Tokyo Electric Power Co., Asia's largest power company, won approval to restart the first of 17 nuclear reactors it shut down after it admitted falsifying inspection reports.

- Tokyo Electric Power Co., Asia's largest power company, restarted the first of 17 nuclear reactors it shut down after admitting it falsified inspection reports.

## Microsoft Research Paraphrase Corpus

- And they think the protein probably is involved in the spread of other forms of cancer.

- They researchers say the research could be relevant to other forms of cancer.

- Tokyo Electric Power Co., Asia's largest power company, won approval to restart the first of 17 nuclear reactors it shut down after it admitted falsifying inspection reports.

- • Tokyo Electric Power Co., Asia's largest power company, restarted the first of 17 nuclear reactors it shut down after admitting it falsified inspection reports.

# SQuAD

- Article:Endangered Species Act

- • Paragraph:

“. . . Other legislation followed, including the Migratory Bird Conservation Act of 1929, a 1937treaty prohibiting the hunting of right and gray whales, and the Bald Eagle Protection Act of 1940. These later laws had a low cost to society—the species were relatively rare—and little opposition was raised.”

- Question 1: Which laws faced significant opposition?

- Plausible Answer: later laws

- Question 2: What was the name of the 1937 treaty?

- • Plausible Answer: Bald Eagle Protection Act

# Winograd NLI

• The city councilmen refused the demonstrators a permit because **they feared** violence.

• The city councilmen refused the demonstrators a permit because **they advocated** violence.

2019 год

SuperGLUE (NeurIPS 2019) https://super.gluebenchmark.com/

|**Name**||**Metric**|
|---|---|---|
|Boolean Questions,<br>Clark et al.,2019|BoolQ|Accuracy|
|CommitmentBank,<br>De Marneffe et al.,2019|CB|F1 / Accuracy|
|Choice of Plausible Alternatives,||F1 / Accuracy|
|Roemmele et al.,2011|COPA||
|Multi-Sentence Reading Comprehension,<br>Khashabi et al.,2018|MultiRC|F1/ EM|
|Reading Comprehension with Commonsense||F1/ EM|
|ReasoningDataset,Zhanget al.,2018|ReCoRD||
|RecognizingTextual Entailment|RTE|Accuracy|
|Word-in-Context,<br>Pilehvar and Camacho-Collados,2019|WiC|Accuracy|
|Winograd Schema Challenge,<br>Levesque et al.,2012|WSC|Accuracy|

# Примеры

BoolQ **Passage** : Barq’s– Barq’s is an American soft drink. Its brand of root beer is notable for having caffeine. Barq’s, created by Edward Barq and bottled since the turn of the 20th century, is owned by the Barq family but bottled by the Coca-Cola Company. It was known as Barq’s Famous Olde Tyme Root Beer until 2012. **Question** : is barq’s root beer a pepsi product **Answer** : **No** CB **Text** : B: And yet, uh, I we-, I hope to see employer based, you know, helping out. You know, child, uh, care centers at the place of employment and things like that, that will help out. A: Uh-huh. B: What do you think, do you think we are, setting a trend? **Hypothesis** : they are setting a trend **Entailment** : **Unknown** COPA **Premise** : My body cast a shadow over the grass. **Question** : What’s the CAUSE for this? **Alternative 1** : The sun was rising. **Alternative 2** : The grass was cut. **Correct Alternative** : **1**

# Примеры

MultiRC **Paragraph** : Susan wanted to have a birthday party. She called all of her friends. She has five friends. Her mom said that Susan can invite them all to the party. Her first friend could not go to the party because she was sick. Her second friend was going out of town. Her third friend was not so sure if her parents would let her. The fourth friend said maybe. The fifth friend could go to the party for sure. Susan was a little sad. On the day of the party, all five friends showed up. Each friend had a present for Susan. Susan was happy and sent each friend a thank you card the next week **Question** : Did Susan’s sick friend recover? **Candidate answers** : Yes, she recovered ( **T** ), No ( **F** ), Yes ( **T** ), No, she didn’t recover ( **F** ), Yes, she was at Susan’s party ( **T** ) RTE **Text** : Dana Reeve, the widow of the actor Christopher Reeve, has died of lung cancer at age 44, according to the Christopher Reeve Foundation. **Hypothesis** : Christopher Reeve had an accident. **Entailment** : **False**

WiC **Context 1** : Room and board. **Context 2** : He nailed boards across the windows. **Sense match** : **False**

# Примеры

ReCoRD **Paragraph** : (CNN) Puerto Rico on Sunday overwhelmingly voted for statehood. But Congress, the only body that can approve new states, will ultimately decide whether the status of the US commonwealth changes. Ninety-seven percent of the votes in the nonbinding referendum favored statehood, an increase over the results of a 2012 referendum, official results from the State Electorcal Commission show. It was the fifth such vote on statehood. "Today, we the people of Puerto Rico are sending a strong and clear message to the US Congress ... and to the world ... claiming our equal rights as American citizens, Puerto Rico Gov. Ricardo Rossello said in a news release. @highlight Puerto Rico voted Sunday in favor of US statehood **Query** For one, they can truthfully say, “Don’t blame me, I didn’t vote for them, ” when discussing the <placeholder> presidency **Correct Entities** : **US**

WSC **Text** : Mark told Pete many lies about himself, which Pete included in his book. He should have been more truthful. **Coreference** : **False**

# Российские LLM

- **GigaChat (Сбер)**

   - 2023 год – версия на 29 млрд параметров

   - 2025 год – второе поколение с модификациями Lite, Pro и Max.

   - Модель поддерживает мультимодальность (работа с изображениями, аудио, видео), интегрирована в продукты Сбера (ассистент «Салют», сервисы «Домклик») и доступна через API для бизнеса. В GigaChat внедрён поисковый слой GigaSearch для повышения актуальности ответов.

### • **YandexGPT (Яндекс)**

   - Запущен в мае 2023 года

- 2025 год – версия **YandexGPT 5 Lite** с 8 млрд параметров. Модель доступна в открытом доступе на Hugging Face и используется в «Алисе», Яндекс.Браузере и других продуктах.

- • **T-Pro (Т-Банк)**

   - 2025 год – **T-Pro 2.0** — первая российскую открытую LLM с гибридным режимом рассуждений. Модель содержит 32 млрд параметров и подходит для создания ИИагентов.

- **Cotype (МТС)**

   - 2024 год – в четырёх версиях: Light (8 млрд параметров), Plus (13 млрд), Pro (70 млрд) и Nano (опенсорс).

# RussianSuperGLUE

|**Название**|**Тип задачи**|**Идентификатор **|**Метрика**|**Размер**<br>**(обуч/вал/тест)**|
|---|---|---|---|---|
|LiDiRus диагностика|Диагностика|LiDiRus|Кор, коэффициент Мэтью|0/0/1104|
|Russian Commitment Bank|Логический<br>вывод|RCB|Средняя F1/ Точность|438/220/438|
|Choice of Plausible Alternatives<br>for Russian language|Здравый смысл|PARus|Точность|400/100/500|
|Russian Multi-Sentence Reading<br>Comprehension|Машинное<br>чтение|MuSeRC|F1a / EM|500/100/322|
|Textual Entailment Recognition<br>for Russian|Логический<br>вывод|TERRa|Точность|2616/307/3198|
|Russian Words in Context (based<br>on RUSSE)|Здравый смысл|RUSSE|Точность|19845/8508/1889<br>2|
|The Winograd Schema Challenge|Причинно-след.<br>связь|RWSD|Точность|606/204/154|
|Yes/no Question Answering<br>Dataset for the Russian|Знание|DaNetQA|Точность|1749/821/805|
|Russian Reading Comprehension<br>with Commonsense Reasoning|Машинное<br>чтение|RuCoS|F1 / EM|72193/7577/7257|

# Примеры

|Russian<br>WiC -<br>RUSSE|**Контекст 1**: Бурые ковровые**дорожки**заглушали шаги<br>**Контекст 2**: Приятели решили выпить на**дорожку**в местном баре<br>**Ответ**: Ложь|
|---|---|
|TERRa|**Контекст 1**: Автор поста написал в комментарии, что прорвалась<br>канализация.<br>**Контекст 1**: Автор поста написал про канализацию.<br>**Ответ**: логическое следствие|
|PARus|**Текст**: Гости вечеринки прятались за диваном.<br>**Вариант 1**: Это была вечеринка-сюрприз.<br>**Вариант 2**: Это был день рождения.<br>**Задача**: причина<br>**Ответ**: 1|
|RCB|**Текст**: Сумма ущерба составила одну тысячу рублей. Уточняется, что на<br>место происшествия выехала следственная группа, которая установила<br>личность злоумышленника. Им оказался местный житель, ранее судимый<br>за подобное правонарушение.<br>**Гипотеза**: Ранее местный житель совершал подобное правонарушение.<br>**Ответ**: Вывод|

# Примеры

|DaNetQA|В период с 1969 по 1972 год по программе «Аполлон» было<br>выполнено 6 полётов с посадкой на Луне. Всего на Луне<br>высаживались 12 астронавтов США. Список космонавтов Список<br>космонавтов — участников орбитальных космических полётов Список<br>астронавтов США — участников орбитальных космических полётов<br>Список космонавтов СССР и России — участников космических<br>полётов Список женщин-космонавтов Список космонавтов,<br>посещавших МКС Энциклопедия астронавтики.<br>**Question**Был ли человек на луне?<br>**Answer**Да|
|---|---|
|RWSD|**Кубок**не помещается в коричневый**чемодан**, потому что**он**слишком<br>большой.<br>**Контекст 1**: чемодан<br>**Контекст 2**: он слишком большой<br>**Sense match:**Ложь|

# Примеры

RuCoS Мать двух мальчиков, брошенных отцом в московском аэропорту Шереметьево, забрала их. Об этом сообщили ТАСС в пресс-службе министерства образования и науки Хабаровского края. Сейчас младший ребенок посещает детский сад, а старший ходит в школу. В учебных заведениях с ними по необходимости работают штатные психологи. Также министерство социальной защиты населения рассматривает вопрос о бесплатном оздоровлении детей в летнее время. Через несколько дней после того, как Виктор Гаврилов бросил своих детей в аэропорту, он явился с повинной к следователям в городе Батайске Ростовской области. Бросившего детей в Шереметьево отца задержали за насилие над женой.

Россиянина заподозрили в истязании брошенных в Шереметьево детей. Оставивший двоих детей в Шереметьево россиянин сам пришел к следователям. **Query** 26 января <placeholder> бросил сыновей в возрасте пяти и семи лет в Шереметьево. **Answers** Виктор Гаврилов

Parameter-Efficient Fine-Tuning (PEFT) Параметрически эффективное дообучение

# Low-rank adaptation (LoRA)

- LoRA — это метод, разработанный командой Hugging Face и Beijing Academy of Artificial Intelligence, предназначенный для дообучения больших языковых моделей с минимальной потерей эффективности

- Главная цель LoRA — минимизировать количество обновляемых параметров модели, позволив повторно использовать значительную часть первоначальной предварительной подготовки модели

# Low-rank adaptation (LoRA)

𝑊 𝑜 𝑥+ 𝑏

𝑊 𝑜 + 𝑈𝑉<sup>𝑇</sup> 𝑥+ 𝑏

𝑈 𝑉

## Методы квантования языковых моделей

Квантование — это перевод весов модели из 32-битного формата (float32) в более компактные форматы: float16, int8, int4 и т. д.

Цель:

- уменьшить размер модели (в 2–8 раз)

- сократить использование VRAM

- ускорить инференс

## Методы квантования языковых

## моделей

- **GPTQ (Generalized Post-Training Quantization)** — это метод постобученного квантования, при котором веса модели переводятся в int4 или int8 после завершения обучения

- **GGUF (GPT-Generated Unified Format)** — это специальный формат, разработанный для llama.cpp и совместимых проектов (KoboldCpp, LM Studio, Ollama)

- **QLoRA (Quantized Low-Rank Adapter)** — это способ дообучать большие модели, используя 4-битное квантование и адаптеры

- • **BitNet** – 1 бит

- **BitNet 1.58b** – веса -1, 0, 1

|**Метод**|**Можно**<br>**обучать**|**Подходит для**|**Аппаратные**<br>**требования**|
|---|---|---|---|
|GPTQ|Нет|Быстрый инференс на GPU|GPU с 8–16 ГБ VRAM|
|GGUF|Нет|Запуск на CPU, offline|CPU (даже слабый)|
|QLoRA|Да|Дообучение на GPU|GPU от 24 ГБ VRAM|

## GPTQ (Generalized Post-Training Quantization)

2 arg min෡ 𝑊𝑙𝑋𝑙 − 𝑊<sup>෡</sup> 𝑙𝑋𝑙 𝐹 𝑊𝑙

1. Загрузка предобученной модели и выбор калибровочного набора данных 2. Послойная обработка (начиная с последнего слоя):

   - Для каждого слоя собирается статистика активаций на калибровочном наборе

   - Вычисляется обратная ковариационная матрица активаций

   - Оптимизируются параметры квантования (масштаб и смещение) для минимизации ошибки

3. Блочное квантование:

   - Квантование по столбцам в блоках определенного размера

   - Для каждого столбца внутри блока вычисляется ошибка квантования и корректируются параметры

   - В некоторых реализациях (например, AutoGPTQ) каждая строка матрицы весов квантует независимо для нахождения оптимальной версии весов

4. Коррекция ошибки: После квантования каждого слоя ошибка распространяется на последующие слои, что учитывается при квантовании следующих слоев

70 миллиардов параметров

# Иллюстрация квантования

8 цветов

Переход от 32-битного к 16-битному

представлению

BF16

INT8

Симметричное квантование

Деквантирование ошибка квантования

Асимметричное квантование

Выбросы

Калибровка

## Динамическое квантование

## активаций

Динамическое квантование

Статическое квантование

GPTQ – метод для квантования до 4 бит

GPTQ

GPTQ

GGUF

## Обучение с учетом квантования (QAT)

**BitNet**

**BitNet**

BitNet

BitNet

BitNet 1.58b

BitNet 1.58b

# Модификации

- AWQ (Activationaware weight quantization, 2023)

- • SqueezeLLM (Dense-and-Sparse Quantization, 2023) • SpQR (Sparse-Quantized Representation, 2023) • QuIP (Quantization with Incoherence Processing, 2023) • QTIP (Quantization with Trellises and Incoherence Processing, 2024)

- HIGGS (Hadamard Incoherence with Gaussian MSEoptimal GridS, 2024)

# Способность рассуждать

• Chain-of-Thought (CoT) • Self-Consistency (CoT-SC) • Tree-of-Thought (ToT)

- LLM Programs

# Техника Chain-of-Thought (CoT)

- анализ задачи

- декомпозиция на подзадачи

- системное решение

- альтернативные подходы

- самопроверка

- самокоррекция

Диффузионные модели

## Diffusion LLM: диффузионные языковые модели
