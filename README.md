# Lesson 3. Агентский цикл

В уроке «Оптические сенсоры» агент получает инструмент `Read`. Например, на вопрос «Какая версия Java указана в проекте?» модель может запросить чтение `pom.xml`, получить содержимое файла и ответить на основе прочитанного.

## Компоненты

```mermaid
flowchart LR
    Demo["DemoRunner"] -->|"Передаёт вопрос"| Agent["Agent"]
    Agent -->|"Читает и дополняет историю"| Conversation["Conversation"]
    Agent -->|"Запрашивает описания"| Adapter["SpringAiToolAdapter"]
    Adapter -->|"Получает список инструментов"| Registry["ToolRegistry"]
    Agent <-->|"Prompt и AssistantMessage"| Model["ChatModel / Ollama"]
    Agent -->|"Передаёт имя и JSON-аргументы"| Registry
    Registry -->|"Вызывает инструмент Read"| Read["FileReadTool"]
    Read -->|"Проверяет путь"| Guard["WorkspaceGuard"]
    Agent -.->|"События хода"| Hud["Hud"]
    Registry -.->|"События вызова инструмента"| Hud
    Hud --> Printer["MachineViewPrinter"]
```

`SpringAiToolAdapter` передаёт в Spring AI имя, описание и JSON-схему каждого инструмента. Если модель запрашивает вызов, `Agent` отправляет его в `ToolRegistry`. Для `Read` реестр разбирает аргументы и вызывает `FileReadTool`, который проверяет путь через `WorkspaceGuard` перед чтением.

## Условия выхода из цикла

```mermaid
flowchart TD
    Start["Сохранить вопрос в Conversation"] --> Limit{"Есть доступная итерация?"}
    Limit -->|Да| Ask["Отправить модели системный промпт, историю и описания инструментов"]
    Ask --> Store["Сохранить AssistantMessage в истории"]
    Store --> Calls{"Модель запросила инструменты?"}
    Calls -->|Нет| Answer["Вернуть текст ответа"]
    Calls -->|Да| Execute["Последовательно выполнить все вызовы"]
    Execute --> Append["Добавить один ToolResponseMessage со всеми результатами"]
    Append --> Limit
    Limit -->|Нет| Exhausted["Вернуть сообщение о достижении лимита"]
```

Лимит `harness.agent.max-turns` равен 20 в конфигурации урока. Каждая итерация допускает один запрос к модели и несколько вызовов инструментов. Если модель запрашивает инструменты на последней итерации, агент выполняет вызовы и сохраняет результаты, после чего завершает ход по лимиту.

## Диаграмма последовательности

```mermaid
sequenceDiagram
    participant D as DemoRunner
    participant A as Agent
    participant C as Conversation
    participant M as ChatModel / Ollama
    participant R as ToolRegistry
    participant F as FileReadTool
    participant W as WorkspaceGuard

    D->>A: run(вопрос пользователя)
    A->>C: addUserMessage(вопрос)
    loop До текстового ответа или исчерпания лимита
        A->>C: toPromptMessages()
        C-->>A: SystemMessage и вся накопленная история
        A->>M: call(Prompt с историей и описаниями инструментов)
        M-->>A: AssistantMessage
        A->>C: addAssistantMessage(ответ модели)
        break Ответ без вызовов инструментов
            A-->>D: Текст ответа
        end
        loop Для каждого ToolCall в ответе
            A->>R: execute(name, arguments)
            alt Запрошен Read и аргументы разобраны
                R->>F: call(input)
                F->>W: resolve(filePath)
                W-->>F: Разрешённый путь или исключение
                F-->>R: ToolResult с содержимым или ошибкой
            else Инструмент неизвестен или аргументы некорректны
                R->>R: Сформировать ToolResult.error
            end
            R-->>A: ToolResult
        end
        A->>C: addToolResponses(ToolResponseMessage)
    end
    opt Все итерации исчерпаны без текстового ответа
        A-->>D: Сообщение о достижении лимита
    end
```

`ToolResponseMessage` связывает каждый результат с исходным вызовом по `id` и имени инструмента. Содержимое результата, в том числе сообщение об ошибке, становится частью истории для следующего запроса к модели.
