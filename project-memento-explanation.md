## Explaining the project presentation slide on the Memento pattern

The slide explains how the project keeps **stored data and the factory’s in-memory ID counter consistent when creation fails**. This explanation follows slide 4, “Memento protects factory counters,” and its speaker notes in the [presentation][presentation].

Suppose the next available task ID is **7**. Creating a task allocates ID 7 and advances the factory’s counter to 8. If saving that task fails, SQL can roll back the database changes, but it cannot automatically undo changes to a Java object. The Memento supplies that second rollback.

The three roles on the slide correspond directly to the implementation:

| Pattern role    | Project component                            | Responsibility                                          |
|-----------------|----------------------------------------------|---------------------------------------------------------|
| **Originator**  | `TaskFactory` or `UserFactory`               | Owns the counter being protected.                       |
| **Memento**     | Each factory’s inner `CounterMemento`        | Privately saves the original counter value.             |
| **Caretaker**   | `CreateTaskInteractor` or `SignUpInteractor` | Opens the snapshot scope and decides when to commit it. |

The task-creation flow works as follows.

1. **Open a snapshot before allocating an ID.**

   `beginCounterChange()` creates a `CounterMemento`. Its field initializer captures the current counter:

   ```java
   private final int savedNextTaskUniqueId = nextTaskUniqueId;
   ```

   In this example, the snapshot stores **7**. The factory also keeps an `activeMemento` reference. It rejects another snapshot while one is already active.

   `CounterMemento` is a **non-static inner class**, so it is bound to the factory that created it. Its constructor and saved field are private: the interactor manages the snapshot through methods without reading or changing its saved contents.

2. **Create a private candidate task.**

   The factory allocates the ID using:

   ```java
   return nextTaskUniqueId++;
   ```

   This returns **7** for the new task and changes the underlying counter to **8**. The candidate has not yet been added to the owner’s task list.

   There is an important implementation detail: while the Memento is active, the factory distinguishes the **committed** counter from the **proposed** counter.

   | Access after allocating task ID 7 | Result |
   |---|---:|
   | `factory.getNextTaskUniqueId()` | **7**, from the saved snapshot |
   | `counter.getProposedNextTaskUniqueId()` | **8**, from the working counter |

   This lets ordinary callers continue seeing the committed value while persistence receives the proposed next value. These mechanics are implemented in [TaskFactory.java][task-factory].

3. **Save the task and proposed counter together.**

   The interactor passes the candidate and **8** to the repository. The repository inserts task 7 and updates that user’s saved next-task counter within one SQL transaction. Both changes must succeed together.

   The transaction helper calls `connection.commit()` before returning successfully. If an operation fails, it attempts SQL rollback and throws a `StorageFailure`. See [SqliteUserRepository.java][repository] and [SqliteDatabase.java][database].

4. **Commit the counter and publish the task only after saving succeeds.**

   The interactor’s central sequence is:

   ```java
   try (TaskFactory.CounterMemento counter =
           owner.studentTaskFactory.beginCounterChange()) {
       StudentTask candidate =
           owner.studentTaskFactory.createStudentTask(
               fields.title, fields.description, fields.deadline,
               fields.hours, fields.progress, fields.difficulty);

       users.saveTask(candidate, counter.getProposedNextTaskUniqueId());
       counter.commit();
       owner.addTask(candidate);
   }
   ```

   This comes from [CreateTaskInteractor.java][create-task].

   **`counter.commit()` does not commit SQL.** The database has already committed. This method clears `activeMemento` and marks the snapshot closed. Because the underlying counter is already 8, clearing the snapshot makes the normal getter expose 8. The interactor then adds the candidate to the owner’s task list and subsequently presents success.

If creation or saving throws before `counter.commit()`, Java’s **try-with-resources** automatically invokes `close()`. Because the snapshot remains uncommitted, `close()` restores the saved counter—**7**—and clears the active snapshot. The later `owner.addTask(candidate)` is never reached.

After a successful `counter.commit()`, Java still calls `close()`, but the `closed` flag makes it harmless.

The slide’s final line—**“Snapshot scope: counters only”**—defines the separation of responsibilities. The Memento restores the counter; the repository handles SQL rollback; the interactor delays task-list changes and success output. Account creation follows the same arrangement using the global user-ID counter in [UserFactory.java][user-factory] and its caretaker, [SignUpInteractor.java][sign-up].

---

## Methods in the entity layer to support the Memento pattern

The implementation lives in [TaskFactory.java][task-factory] and [UserFactory.java][user-factory]. Each factory defines its own inner `CounterMemento` class.

These methods enable the pattern:

| Class | Method | Purpose |
|---|---|---|
| Both factories | `beginCounterChange()` | Creates a Memento that captures the current counter. Rejects overlapping snapshot scopes. |
| `TaskFactory.CounterMemento` | `getProposedNextTaskUniqueId()` | Returns the tentative next-task counter for persistence. |
| `UserFactory.CounterMemento` | `getProposedNextUniqueId()` | Returns the tentative next-user counter for persistence. |
| Both `CounterMemento` classes | `commit()` | Accepts the changed counter and closes the snapshot after SQL succeeds. This method performs no SQL. |
| Both `CounterMemento` classes | `close()` | Restores the saved counter if the snapshot remains uncommitted. After commitment, it does nothing. |
| Both `CounterMemento` classes | `ensureOpen()` | A private helper that prevents reading the proposed counter or committing after closure. |

Two additional method pairs support this behavior:

- **`generateNextTaskUniqueId()` / `generateNextUniqueId()`** allocate an ID and increment the working counter—the change protected by the snapshot.
- **`getNextTaskUniqueId()` / `getNextUniqueId()`** expose the committed counter. While a Memento is active, they return its saved value.

The snapshot is captured during Memento creation through a private field initializer, for example:

```java
private final int savedNextTaskUniqueId = nextTaskUniqueId;
```

Because `CounterMemento` implements **`AutoCloseable`**, try-with-resources automatically calls `close()` when execution leaves the scope, including when an exception occurs.
