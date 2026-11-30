# Lecture 5: Room Database Deep-Dive — Reactive Data, Type Converters & The Repository Pattern

---

### Architectural Arc & Pedagogical Goals
In the previous introduction, students learned the core building blocks of Room (`@Entity`, `@Dao`, `@Database`) and saw why querying on the UI thread causes an `IllegalStateException`.

However, running manual background threads with `ExecutorService` and forcing manual UI updates via `runOnUiThread` has major flaws:
1. **Stale UI:** If an item is updated or inserted from another screen, the list does not refresh automatically unless re-queried manually.
2. **Lifecycle Leaks:** Background threads updating the UI can crash the application if the Activity is destroyed during a screen rotation.
3. **Complex Data Types:** SQLite only natively supports `NULL`, `INTEGER`, `REAL`, `TEXT`, and `BLOB`. It cannot store Java `Date`, `UUID`, or custom `Enum` types out of the box.

In **Lecture 5**, we resolve these problems by transforming our Room database into a **reactive, clean architecture layer** using:
* **`LiveData` Integration:** Room automatically notifies the UI when data changes.
* **`@TypeConverter`:** Teaching Room how to persist non-primitive Java types.
* **The Repository Pattern:** Abstracting the database execution engine away from Activities.

---

```
[ UI Layer (Activity) ]
        │  ▲
        │  │ Observes LiveData (Lifecycle-Safe)
        ▼  │
[ TaskRepository ]
        │  ▲
        │  │ Executes Background Threads / Returns LiveData
        ▼  │
[ TaskDao (Room) ]
        │
        ▼
[ SQLite Engine (Disk) ]
```

---

## 1. Type Converters (`Converters.java`)

A real-world task ticket requires an **audit timestamp** (`Date`) and a **priority level** (`Priority` enum). Because SQLite cannot store Java objects directly, Room requires converter functions annotated with `@TypeConverter`.

### Step A: Define the `Priority` Enum
Create file: `com.example.taskdispatcher.data.local.model.Priority.java`

```java
package com.example.taskdispatcher.data.local.model;

public enum Priority {
    LOW,
    MEDIUM,
    HIGH,
    CRITICAL
}
```

### Step B: Create the Type Converters
Create package: `com.example.taskdispatcher.data.local.converters`

Room searches for static or instance methods that translate an unsupported type to a supported SQLite type (e.g., `Date` $\leftrightarrow$ `Long`, `Priority` $\leftrightarrow$ `String`).

```java
package com.example.taskdispatcher.data.local.converters;

import androidx.room.TypeConverter;
import com.example.taskdispatcher.data.local.model.Priority;
import java.util.Date;

public class Converters {

    // --- Date Converters (Date <-> Long Timestamp) ---
    @TypeConverter
    public static Date fromTimestamp(Long value) {
        return value == null ? null : new Date(value);
    }

    @TypeConverter
    public static Long dateToTimestamp(Date date) {
        return date == null ? null : date.getTime();
    }

    // --- Enum Converters (Priority <-> String) ---
    @TypeConverter
    public static Priority fromString(String value) {
        return value == null ? Priority.MEDIUM : Priority.valueOf(value);
    }

    @TypeConverter
    public static String priorityToString(Priority priority) {
        return priority == null ? Priority.MEDIUM.name() : priority.name();
    }
}
```

---

## 2. Updated Entity with Complex Types (`TaskEntity.java`)

We now enhance our entity to include the `Date` and `Priority` fields.

```java
package com.example.taskdispatcher.data.local.entity;

import androidx.room.ColumnInfo;
import androidx.room.Entity;
import androidx.room.PrimaryKey;
import com.example.taskdispatcher.data.local.model.Priority;
import java.io.Serializable;
import java.util.Date;

@Entity(tableName = "tasks")
public class TaskEntity implements Serializable {

    @PrimaryKey(autoGenerate = true)
    private int id;

    @ColumnInfo(name = "title")
    private String title;

    @ColumnInfo(name = "location")
    private String location;

    @ColumnInfo(name = "status")
    private String status; // "Pending", "In Progress", "Completed"

    @ColumnInfo(name = "priority")
    private Priority priority;

    @ColumnInfo(name = "created_at")
    private Date createdAt;

    public TaskEntity(String title, String location, String status, Priority priority, Date createdAt) {
        this.title = title;
        this.location = location;
        this.status = status;
        this.priority = priority;
        this.createdAt = createdAt;
    }

    // Standard Getters and Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }

    public String getLocation() { return location; }
    public void setLocation(String location) { this.location = location; }

    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }

    public Priority getPriority() { return priority; }
    public void setPriority(Priority priority) { this.priority = priority; }

    public Date getCreatedAt() { return createdAt; }
    public void setCreatedAt(Date createdAt) { this.createdAt = createdAt; }
}
```

---

## 3. Reactive Data Access with LiveData (`TaskDao.java`)

Explain the breakthrough concept to students:
> When a DAO query method returns **`LiveData<T>`**, Room runs the query automatically on a background thread. More importantly, **Room monitors the `tasks` table for any data changes (insert, update, delete)**. When a change happens, Room re-queries the table and emits the updated list to all active observers.

```java
package com.example.taskdispatcher.data.local.dao;

import androidx.lifecycle.LiveData;
import androidx.room.Dao;
import androidx.room.Delete;
import androidx.room.Insert;
import androidx.room.OnConflictStrategy;
import androidx.room.Query;
import androidx.room.Update;
import com.example.taskdispatcher.data.local.entity.TaskEntity;
import java.util.List;

@Dao
public interface TaskDao {

    // OnConflictStrategy.REPLACE handles upserts (insert or update on ID match)
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    void insert(TaskEntity task);

    @Update
    void update(TaskEntity task);

    @Delete
    void delete(TaskEntity task);

    // Returning LiveData makes this query automatically reactive and thread-safe!
    @Query("SELECT * FROM tasks ORDER BY created_at DESC")
    LiveData<List<TaskEntity>> getAllTasksLive();

    @Query("SELECT * FROM tasks WHERE status = :status ORDER BY created_at DESC")
    LiveData<List<TaskEntity>> getTasksByStatusLive(String status);

    @Query("UPDATE tasks SET status = :newStatus WHERE id = :taskId")
    void updateStatus(int taskId, String newStatus);
}
```

---

## 4. Registering Converters in the Database (`AppDatabase.java`)

We register `@TypeConverters` directly on the database class so the entire database recognizes them.

```java
package com.example.taskdispatcher.data.local;

import android.content.Context;
import androidx.room.Database;
import androidx.room.Room;
import androidx.room.RoomDatabase;
import androidx.room.TypeConverters;
import com.example.taskdispatcher.data.local.converters.Converters;
import com.example.taskdispatcher.data.local.dao.TaskDao;
import com.example.taskdispatcher.data.local.entity.TaskEntity;

// Increment version to 2 because we changed the schema (added columns)
@Database(entities = {TaskEntity.class}, version = 2, exportSchema = false)
@TypeConverters({Converters.class})
public abstract class AppDatabase extends RoomDatabase {

    public abstract TaskDao taskDao();

    private static volatile AppDatabase INSTANCE;

    public static AppDatabase getInstance(final Context context) {
        if (INSTANCE == null) {
            synchronized (AppDatabase.class) {
                if (INSTANCE == null) {
                    INSTANCE = Room.databaseBuilder(
                            context.getApplicationContext(),
                            AppDatabase.class,
                            "task_dispatcher_room.db"
                    )
                    // Temporary for this lecture: Wipes DB if schema mismatches
                    .fallbackToDestructiveMigration()
                    .build();
                }
            }
        }
        return INSTANCE;
    }
}
```

*(Note for students: Mention that `fallbackToDestructiveMigration()` is for development convenience only. True database migrations without data loss will be mastered in **Lecture 6** and **Lecture 23**).*

---

## 5. The Repository Pattern (`TaskRepository.java`)

Activities should **never** directly orchestrate database executors. The **Repository** serves as the single source of truth for all data operations, isolating data access logic from the presentation layer.

Create package: `com.example.taskdispatcher.data.repository`

```java
package com.example.taskdispatcher.data.repository;

import android.app.Application;
import androidx.lifecycle.LiveData;
import com.example.taskdispatcher.data.local.AppDatabase;
import com.example.taskdispatcher.data.local.dao.TaskDao;
import com.example.taskdispatcher.data.local.entity.TaskEntity;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class TaskRepository {

    private final TaskDao taskDao;
    private final LiveData<List<TaskEntity>> allTasks;
    private final ExecutorService executorService;

    public TaskRepository(Application application) {
        AppDatabase db = AppDatabase.getInstance(application);
        this.taskDao = db.taskDao();
        this.allTasks = taskDao.getAllTasksLive();
        this.executorService = Executors.newFixedThreadPool(2);
    }

    // Observed directly by UI (Runs on Room's internal background thread automatically)
    public LiveData<List<TaskEntity>> getAllTasks() {
        return allTasks;
    }

    public LiveData<List<TaskEntity>> getTasksByStatus(String status) {
        return taskDao.getTasksByStatusLive(status);
    }

    // Write operations must be dispatched to our background thread
    public void insert(TaskEntity task) {
        executorService.execute(() -> taskDao.insert(task));
    }

    public void update(TaskEntity task) {
        executorService.execute(() -> taskDao.update(task));
    }

    public void updateStatus(int taskId, String newStatus) {
        executorService.execute(() -> taskDao.updateStatus(taskId, newStatus));
    }

    public void delete(TaskEntity task) {
        executorService.execute(() -> taskDao.delete(task));
    }
}
```

---

## 6. Wiring It All to the UI (`MainActivity.java`)

Notice how clean the Activity becomes:
1. No explicit `onActivityResult` or manual list updates required.
2. The UI registers a **Lifecycle Observer** via `repository.getAllTasks().observe(...)`.
3. If data changes in the database (even from another screen), this observer fires automatically!

```java
package com.example.taskdispatcher;

import android.content.Intent;
import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.RecyclerView;
import com.example.taskdispatcher.adapter.TaskAdapter;
import com.example.taskdispatcher.data.local.entity.TaskEntity;
import com.example.taskdispatcher.data.local.model.Priority;
import com.example.taskdispatcher.data.repository.TaskRepository;
import java.util.ArrayList;
import java.util.Date;

public class MainActivity extends AppCompatActivity {

    private TaskRepository repository;
    private TaskAdapter adapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 1. Initialize Repository
        repository = new TaskRepository(getApplication());

        // 2. Setup RecyclerView
        RecyclerView recyclerView = findViewById(R.id.recyclerViewTasks);
        recyclerView.setLayoutManager(new LinearLayoutManager(this));
        
        adapter = new TaskAdapter(new ArrayList<>(), (task, position) -> {
            Intent intent = new Intent(MainActivity.this, TicketDetailActivity.class);
            intent.putExtra("EXTRA_TICKET", task);
            startActivity(intent);
        });
        recyclerView.setAdapter(adapter);

        // 3. Observe LiveData from Room
        repository.getAllTasks().observe(this, tasks -> {
            if (tasks != null) {
                // If the table is empty on first install, insert seed data
                if (tasks.isEmpty()) {
                    seedInitialData();
                } else {
                    // Automatically updates every time the DB changes!
                    adapter.setTaskList(tasks);
                }
            }
        });
    }

    private void seedInitialData() {
        repository.insert(new TaskEntity(
                "Critical Core Switch Outage", 
                "Central Server Hub", 
                "Pending", 
                Priority.CRITICAL, 
                new Date()
        ));
        repository.insert(new TaskEntity(
                "Secondary Power Grid Inspection", 
                "North Substation", 
                "In Progress", 
                Priority.HIGH, 
                new Date()
        ));
    }
}
```

---

## 7. Simplifying the Detail Activity (`TicketDetailActivity.java`)

Because the database is now observed reactively, the detail screen does not need to return intent results. It simply writes to the repository and finishes.

```java
package com.example.taskdispatcher;

import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
import com.example.taskdispatcher.data.local.entity.TaskEntity;
import com.example.taskdispatcher.data.repository.TaskRepository;

public class TicketDetailActivity extends AppCompatActivity {

    private TaskEntity currentTicket;
    private TaskRepository repository;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_ticket_detail);

        repository = new TaskRepository(getApplication());
        currentTicket = (TaskEntity) getIntent().getSerializableExtra("EXTRA_TICKET");

        TextView tvTitle = findViewById(R.id.tvDetailTitle);
        TextView tvLocation = findViewById(R.id.tvDetailLocation);
        TextView tvStatus = findViewById(R.id.tvDetailStatus);
        Button btnInProgress = findViewById(R.id.btnMarkInProgress);
        Button btnCompleted = findViewById(R.id.btnMarkCompleted);

        if (currentTicket != null) {
            tvTitle.setText(currentTicket.getTitle());
            tvLocation.setText("Site: " + currentTicket.getLocation());
            tvStatus.setText("Status: " + currentTicket.getStatus() + " | Priority: " + currentTicket.getPriority());
        }

        btnInProgress.setOnClickListener(v -> updateStatus("In Progress"));
        btnCompleted.setOnClickListener(v -> updateStatus("Completed"));
    }

    private void updateStatus(String status) {
        if (currentTicket != null) {
            // Write to Room via Repository
            repository.updateStatus(currentTicket.getId(), status);
            // Finish immediately: Room + LiveData will update MainActivity automatically
            finish();
        }
    }
}
```

---

### In-Class Diagnostic Questions
1. **Why does `getAllTasksLive()` NOT require us to execute it inside an `ExecutorService`?**
    * *Answer:* Room detects the `LiveData` return type and automatically schedules database reads on an internal background worker thread from Architecture Components.
2. **What would happen if we used `@TypeConverter` on an Object that contained another custom object?**
    * *Answer:* Room would need recursive converters, or you would use `@Embedded` to flatten the child object's fields directly into the parent table's columns (covered in Lecture 6).

---

### Lab Assignment (Lecture 5)
1. Add a **"Delete Task"** button to `TicketDetailActivity`.
2. Connect it through the `TaskRepository.delete()` method.
3. Verify that clicking "Delete" removes the item from disk, closes the activity, and immediately updates the `MainActivity` list without requiring any `notifyDataSetChanged()` calls.
4. Push your commits to your GitHub branch:
   ```bash
   git commit -m "feat: add TypeConverters, LiveData, and TaskRepository"
   git push origin feature/room-database-migration
   ```