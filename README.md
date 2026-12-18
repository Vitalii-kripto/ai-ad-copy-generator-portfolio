# AI Ad Copy Generator | LLM-assisted marketing
**Виталий Иванов · AI application development**

[English](#english) · [Общее портфолио](https://github.com/Vitalii-kripto/ai-developer-portfolio)

## Задача
Автоматизация подготовки рекламных текстов и поиска релевантных Telegram-каналов на основе маркетингового брифа.

## Возможности
- Анализ брифа и генерация вариантов рекламных текстов несколькими подходами.
- Итеративная оценка, доработка и структурированный вывод результатов.
- Семантический поиск каналов через embeddings, FAISS и HyDE.
- Ранжирование найденных площадок с помощью LLM, интеграция с Telegram и Google Sheets.
- Эксперименты с моделями, векторными представлениями и качеством поиска.

## Архитектура (обзор)
```mermaid
flowchart TD
  A[Marketing brief] --> B[LLM copy generation]
  B --> C[Evaluate / refine]
  A --> D[HyDE / embeddings]
  D --> E[FAISS channel search]
  E --> F[LLM ranking]
  C --> G[Telegram / structured output]
  F --> G
```
**Стек:** Python, Aiogram, LangChain, Hugging Face, FAISS, scikit-learn, OpenAI / Claude / Gemini / DeepSeek, Google Sheets.

## Участие и ограничения
Практика AI-assisted development, проектирования и проверки LLM-конвейеров, семантического поиска и оценки результатов. Закрытый код, базы каналов, рекламные брифы и данные клиентов не публикуются. Описания функций не являются заявлением о подтверждённом росте рекламной эффективности.

## English
An AI-assisted marketing workflow combining brief analysis, multi-approach copy generation, iterative evaluation, semantic Telegram-channel retrieval using HyDE/embeddings and LLM reranking. The showcase describes the architecture and implemented functionality without exposing private data or source code.

## Demonstration / Демонстрация
[Example brief, creatives and evaluation (synthetic)](DEMO.md)
