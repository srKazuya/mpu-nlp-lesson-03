# Лабораторная работа № 3. RAG на LangChain

**[Открыть ноутбук с результатами](lesson_03.ipynb)** · [Google Colab](https://colab.research.google.com/github/srKazuya/mpu-nlp-lesson-03/blob/main/lesson_03.ipynb) · [Условие задания](https://github.com/evgenydarkhanov/mpu_nlp_autumn_2026/blob/main/lesson-03/homework.md)

В работе семинарский RAG перенесён на LangChain. В индекс вошли все 8 500 примеров из train набора [nextdppr/russian-medical-10k](https://huggingface.co/datasets/nextdppr/russian-medical-10k). Тестовая часть не используется.

| Этап | Компоненты |
| --- | --- |
| Загрузка примеров | CSVLoader и Document |
| Поиск по словам | BM25Retriever |
| Поиск по смыслу | HuggingFaceEmbeddings, ruBERT-tiny2 и FAISS |
| Объединение результатов | EnsembleRetriever с Reciprocal Rank Fusion |
| Генерация | create_retrieval_chain, create_stuff_documents_chain и Qwen2.5-1.5B-Instruct Q4_K_M |

