**SunsetTracker · AMOS Winter Semester 2026/27 · User Documentation**

This page tells you how to use the SunsetTracker web application. It applies to the mid-project release of Sprint 06 (branch `develop`, commit `4f284e8`).

## 1. Purpose of the application

SunsetTracker helps software teams that move a legacy system to a new target system. The application answers questions about the migration. It also shows the migration status of the system components.

The application has three main functions:

| Function | Tab | What it does |
| --- | --- | --- |
| Questions about the migration | **Query Terminal** | You write a question. A language model writes the answer. |
| Revision comparison | **Git Comparisons** | You select two branches of a repository. The application explains the changes and the migration risk. |
| Architecture views | **arc42 Architecture Views** | The application shows three arc42 diagrams of the legacy system and the target system. |

The reference system is the legacy example system. Its migration has a sequence of steps. Each step is a milestone, for example `step-06 (Catalog Migrated)`.

> **NOTE:** This release is a prototype. Some data in the application is demonstration data. Read [section 7](#7-limits-of-this-release) before you use the results.

## 2. Before you start

Make sure that these conditions are met:

1. The SunsetTracker backend runs.
2. The SunsetTracker frontend runs.
3. For real answers in the Query Terminal, a language model server (for example Ollama) runs.

The [Build and Deployment Documentation](Build-and-Deployment-Documentation) tells you how to install and start these parts.

To open the application, perform these steps:

1. Open a web browser.
2. Go to `http://localhost:3000`.

The application opens on the **Query Terminal** tab.

![SunsetTracker after start](images/user-documentation/01-overview-query-terminal.png)

## 3. Main screen

The navigation bar is at the top of each screen.

![Navigation bar](images/user-documentation/02-navbar.png)

| Item | Function |
| --- | --- |
| **Query Terminal** | Opens the question screen. |
| **Git Comparisons** | Opens the revision comparison screen. |
| **arc42 Architecture Views** | Opens the architecture diagrams. |
| **Milestone** | Selects the migration step for your questions. Possible values are `step-06`, `step-05` and `step-01`. |
| Connection indicator | Shows the connection status to the backend. |
| **amosproj** | Links to the project repository on GitHub. |

The connection indicator has two conditions:

| Indicator | Meaning |
| --- | --- |
| Green dot and **API Online** | The backend is connected. The indicator also shows the name of the language model. |
| Orange dot and **Mock Mode** | The application cannot connect to the backend. |

The application checks the connection every 15 seconds. To check the connection immediately, click the indicator.

When you change the tab, the application keeps the questions and answers of the **Query Terminal**.

## 4. Ask questions about the migration

Use the **Query Terminal** to ask questions about the migration.

### 4.1 Ask a suggested question

The application shows suggested questions below the welcome message.

1. Click a suggested question.
2. Wait for the answer.

### 4.2 Ask your own question

1. In the **Milestone** list, select the migration step.
2. Click the text field at the bottom of the screen.
3. Write your question.
4. Push **Enter** or click **Query Graph**.

While the application generates the answer, the **Query Graph** button changes to a red **Stop** button.

![Answer in progress](images/user-documentation/03-chat-streaming.png)

### 4.3 Stop an answer

1. Click **Stop**.

The application stops generating the answer. The part of the answer that you received stays on the screen.

### 4.4 Read the answer

The answer is displayed below your question.

![Answer to a question](images/user-documentation/04-chat-answer.png)

Each answer has these parts:

| Part | Description |
| --- | --- |
| Header | Shows the time to generate the answer in milliseconds and the clock time. |
| **Thought process** | Shows the steps that the language model used to find the answer. This part shows only if the model gives these steps. Click it to open or close it. |
| Answer text | The answer of the language model. |
| **Verified AST Evidence** | A list of source evidence cards. Click the title to open or close the list. |

> **NOTE:** A local language model can be slow. The first answer can take some minutes, because the server must load the model.

### 4.5 Use the source evidence cards

A source evidence card shows a location in the source code that relates to the answer.

![Source evidence cards](images/user-documentation/05-chat-evidence.png)

Each card shows this data:

- The file path and the line numbers.
- The migration status of the component.
- A short description.
- The repository name and the commit.
- A part of the source code, if the card has one.

![One source evidence card](images/user-documentation/06-evidence-card.png)

To use a card, perform one of these steps:

- To copy the file path and the line number, click the copy icon.
- To open the file on GitHub, click **GitHub**.
- To show or hide the source code, click the file path.

The status labels have these meanings:

| Label | Meaning |
| --- | --- |
| **Legacy Active** | The component is in the legacy system. The legacy system uses it. |
| **Migrated to Target** | The component is in the target system. |
| **Coupled Dependency** | The legacy system and the target system both use this component, for example a database table. |
| **Decommissioned** | The legacy system does not use the component now. |
| **Target In Progress** | The team moves this component to the target system now. |

### 4.6 Start a new session

1. Click **Reset Session**.

The application removes all questions and answers. It shows the suggested questions again.

## 5. Compare two revisions

Use **Git Comparisons** to get an explanation of the changes between two branches.

1. Click **Git Comparisons**.
2. In the **Repository** list, select a repository.
3. In the **Base branch** list, select the initial branch.
4. In the **Head branch** list, select the branch with the changes.
5. Click **Explain changes**.

![Comparison form](images/user-documentation/07-comparisons-form.png)

The application shows the result below the form.

![Comparison result](images/user-documentation/08-comparisons-result.png)

The result has these parts:

| Part | Description |
| --- | --- |
| **Comparison summary** | A short description of all changes. |
| Risk label | The migration risk: **low**, **medium** or **high**. |
| Warnings | Yellow boxes. Each box shows a possible migration problem. |
| File list | One line for each changed file. Each line shows the number of added lines, the number of removed lines and the change type. |

To see the explanation and the changed lines of a file, click the file line.

## 6. Show the architecture views

Use **arc42 Architecture Views** to see the structure of the legacy system and the target system. The diagrams use the arc42 template.

1. Click **arc42 Architecture Views**.
2. Click one of the three views.

| View | Content |
| --- | --- |
| **Context (3.0)** | The external users and systems, the API gateway and the boundary between the legacy system and the target system. |
| **Building Block (5.0)** | The legacy modules, the migrated target services and the connections between them. This is the default view. |
| **Deployment (7.0)** | The containers of the system and their connections. |

![Building Block view](images/user-documentation/10-arc42-building-block.png)

The **Building Block (5.0)** view uses colors to show the migration status:

| Color | Status |
| --- | --- |
| Red | Decommissioned |
| Gray | Legacy Active |
| Orange | Coupled |
| Green | Migrated |

To change the size of the diagram, use the buttons at the top right:

- Click the plus magnifier to make the diagram larger.
- Click the minus magnifier to make the diagram smaller.
- Click the arrow to set the diagram to its initial size.

![Context view](images/user-documentation/09-arc42-context.png)

![Deployment view](images/user-documentation/11-arc42-deployment.png)

## 7. Limits of this release

This release is a mid-project prototype. Know these limits before you use the results:

| Function | Limit |
| --- | --- |
| Answers in the **Query Terminal** | The language model answers from its general knowledge. It does not use the code of the reference system yet. The answers can be general or incorrect. |
| **Milestone** list | The application sends the milestone with the question. The answer does not use the milestone yet. |
| Source evidence cards | The first card identifies the language model. The other cards are demonstration data. They do not come from an analysis of the code. |
| **Git Comparisons** | The result is demonstration data. It is the same for all repositories and branches. |
| **arc42 Architecture Views** | The diagrams are demonstration data. They do not change when you change the **Milestone**. |
| Footer | The footer names Neo4j and PostgreSQL 17. This release does not use a graph database yet. |

The [Technical Design Documentation](Technical-Design-Documentation) tells you which parts are integrated and which parts are planned.

## 8. Troubleshooting

| Problem | Possible cause | Remedy |
| --- | --- | --- |
| The indicator shows **Mock Mode**. | The backend does not run. | Start the backend. Then click the indicator. |
| A red box shows `Backend unreachable. Is the backend running on port 8000?` | The backend does not run. | Start the backend. Then send the question again. |
| A red box shows an error from the language model. | The language model server does not run, or the model is not installed. | Start the language model server. Install the model. Then send the question again. |
| The answer is general text and does not use the code. | Limit of this release. | Refer to [section 7](#7-limits-of-this-release). |
| The answer takes a long time. | The local language model is slow, or it loads for the first time. | Wait. Or click **Stop** and ask a shorter question. |
| A red box shows `The backend does not have the Git comparison endpoint.` | The backend version is old. | Stop the backend. Start it again from the current release. |

## 9. Related documentation

- [Technical Design Documentation](Technical-Design-Documentation): architecture, components and data flows. [#110](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/110)
- [Build and Deployment Documentation](Build-and-Deployment-Documentation): installation, configuration, tests and deployment. [#111](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/111)
