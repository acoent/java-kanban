# java-kanban

📌 Overview

The Kanban Task Manager is a Java application for organizing and tracking tasks using a simplified Kanban methodology. It supports standard Tasks, Epics (large tasks), and Subtasks (associated with Epics). It includes task prioritization, history tracking, and an HTTP API for remote access and control.




📦 Architecture

Core Components

TaskManager Interface
Defines the common operations for managing tasks, epics, and subtasks.

InMemoryTaskManager
Implements TaskManager, storing all tasks in memory using hash maps and a TreeSet for prioritization.

FileBackedTaskManager
Extends InMemoryTaskManager with persistent storage using CSV files.

HistoryManager
Keeps a record of recently accessed tasks, implemented with a custom doubly-linked list.

HttpTaskServer
RESTful API server for interacting with tasks over HTTP.



📂 Data Models

Task

public class Task {
    int id;
    String title;
    String description;
    TaskStatus status;
    LocalDateTime startTime;
    Duration duration;
}

Epic

public class Epic extends Task {
    List<Integer> subtaskIds;
}

Subtask

public class Subtask extends Task {
    int epicId;
}

Enums

TaskType: TASK, EPIC, SUBTASK

TaskStatus: NEW, IN_PROGRESS, DONE





⏳ Prioritization

Tasks are stored in a TreeSet sorted by start time and ID to ensure consistent order and prevent overlapping schedules.




🕓 History Tracking

Each time a task is accessed, it is added to the history list.

The system prevents duplicate entries.

Implemented using a custom doubly-linked list with a hash map for fast lookup/removal.





## HTTP API

Run `server.HttpTaskServer` to start the in-memory API on port 8080. With a fresh server, create a task, open it by ID, and check the history:

```sh
curl -i http://localhost:8080/tasks \
  -H 'Content-Type: application/json' \
  -d '{"name":"Review backlog","description":"Triage open tasks","status":"NEW","startTime":"15.01.2030 10:00:00","duration":30}'

curl http://localhost:8080/tasks/1
curl http://localhost:8080/history
```

Replace `1` with the ID returned by the create request if it differs. Task duration is given in minutes. Other endpoint roots are `/epics`, `/subtasks`, and `/prioritized`.

🧪 Testing

Unit tests verify:

Task creation and updates

Epic/subtask relationships and status propagation

History list behavior

Prioritization rules

HTTP API behavior (GET, POST, DELETE)