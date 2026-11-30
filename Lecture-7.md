# Lecture 7: Introduction to Fragments — Lifecycle, Dynamic Transactions & Safe Data Passing

---

### Architectural Arc & Pedagogical Goals
In Lectures 5 and 6, we built a persistent, reactive data layer with Room. However, our UI remains rigid: launching an entire Activity for task details wastes screen real estate on tablets, breaks design modularity, and causes noticeable transition overhead.

In **Lecture 7**, we transition from monolithic Activities to **Fragments**:
1. **What is a Fragment?** A modular, reusable UI controller hosted within an Activity, possessing its own lifecycle distinct from its host.
2. **The Fragment Lifecycle Trap:** Understanding the critical gap between the *Fragment's lifecycle* and the *View's lifecycle* (`onDestroyView` vs. `onDestroy`).
3. **Static vs. Dynamic Hosting:** Why `<androidx.fragment.app.FragmentContainerView>` replaces the legacy `<fragment>` XML tag.
4. **Safe Argument Passing:** Why **custom constructors are strictly forbidden in Android Fragments**, and how to use the `newInstance()` static factory pattern with `Bundle` arguments.

---

```
Phone (Single-Pane):
[ MainActivity ] ──> Shows [ TaskListFragment ] ──(Click)──> Replaces with [ TaskDetailFragment ]

Tablet (Dual-Pane Preview):
[ MainActivity ] ──> Shows [ TaskListFragment ] (Left) AND [ TaskDetailFragment ] (Right)
```

---

## 1. The Fragment Lifecycle Deconstructed

A Fragment cannot live in isolation; it must be hosted by an Activity or another Fragment. Because a Fragment’s view can be destroyed while its instance remains in memory (e.g., when pushed onto the back stack), **Fragments have two distinct lifecycles:**

```
   Fragment Created                View Lifecycle                     Fragment Destroyed
+--------------------+        +-----------------------+              +--------------------+
|    onAttach()      |        |     onCreateView()    |              |   onDestroyView()  |
|         │          |        | (Inflate XML View)    |              | (Clean view refs)  |
|         ▼          |        |           │           |              |         │          |
|    onCreate()      | ─────> |           ▼           | ───────────> |         ▼          |
| (Init non-UI data) |        |    onViewCreated()    |              |    onDestroy()     |
+--------------------+        | (findViewById, logic) |              |         │          |
                              +-----------------------+              |         ▼          |
                                                                     |    onDetach()      |
                                                                     +--------------------+
```

### The Three Golden Rules for Students:
1. **Never allocate Views in `onCreate()`:** The layout does not exist yet. Use `onCreateView()` to inflate the layout, and `onViewCreated()` to bind views and listeners.
2. **Clear view references in `onDestroyView()`:** Failing to do so causes **memory leaks** when the Fragment is placed in the back stack.
3. **Never write a parameterized constructor:**
   ```java
   // CRITICAL ERROR: Will crash your app on screen rotation!
   public TaskDetailFragment(int taskId) { ... }
   ```
   *Android recreates Fragments using the zero-argument default constructor via reflection during configuration changes.*

---

## 2. Setting Up Dynamic Hosting in `MainActivity`

### Layout: `res/layout/activity_main.xml`
We replace our old layout with a modern `FragmentContainerView`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/main_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- FragmentContainerView fixes window insets and animation issues of <fragment> -->
    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/fragment_container"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

---

## 3. Creating `TaskListFragment.java` (Dynamic List)

We refactor our ticket list out of `MainActivity` and isolate it entirely within this Fragment.

### Layout: `res/layout/fragment_task_list.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#F8F9FA">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewTasks"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:paddingVertical="8dp"
        android:clipToPadding="false" />

</FrameLayout>
```

### Fragment Class: `TaskListFragment.java`
Create package: `com.example.taskdispatcher.ui.fragment`

```java
package com.example.taskdispatcher.ui.fragment;

import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import androidx.annotation.NonNull;
import androidx.annotation.Nullable;
import androidx.fragment.app.Fragment;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.RecyclerView;
import com.example.taskdispatcher.R;
import com.example.taskdispatcher.adapter.TaskAdapter;
import com.example.taskdispatcher.data.repository.TaskRepository;
import java.util.ArrayList;

public class TaskListFragment extends Fragment {

    private TaskRepository repository;
    private TaskAdapter adapter;
    private RecyclerView recyclerView;

    // 1. Mandatory empty constructor for Android runtime recreation
    public TaskListFragment() {}

    @Nullable
    @Override
    public View onCreateView(@NonNull LayoutInflater inflater, 
                             @Nullable ViewGroup container, 
                             @Nullable Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_task_list, container, false);
    }

    @Override
    public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);

        repository = new TaskRepository(requireActivity().getApplication());

        recyclerView = view.findViewById(R.id.recyclerViewTasks);
        recyclerView.setLayoutManager(new LinearLayoutManager(requireContext()));

        adapter = new TaskAdapter(new ArrayList<>(), (task, position) -> {
            // Navigate to TaskDetailFragment passing the selected Task ID
            TaskDetailFragment detailFragment = TaskDetailFragment.newInstance(task.getId());

            // Perform Fragment Transaction
            requireActivity().getSupportFragmentManager().beginTransaction()
                    .replace(R.id.fragment_container, detailFragment)
                    .addToBackStack(null) // Allows user to press Back button to return to list
                    .commit();
        });

        recyclerView.setAdapter(adapter);

        // Observe repository data (LifecycleOwner is getViewLifecycleOwner() for Fragments!)
        repository.getAllTasks().observe(getViewLifecycleOwner(), tasks -> {
            if (tasks != null) {
                adapter.setTaskList(tasks);
            }
        });
    }

    @Override
    public void onDestroyView() {
        super.onDestroyView();
        // Prevent memory leaks: detach adapter reference when view is destroyed
        recyclerView.setAdapter(null);
    }
}
```

---

## 4. Sending Data: The Safe Factory Pattern (`TaskDetailFragment.java`)

Instead of passing arguments via constructors, we use a static factory method: `newInstance(int taskId)`. This method packages parameters into a `Bundle` attached to `setArguments()`. **Android preserves this `Bundle` even if the process or activity is killed and recreated by the OS.**

### Layout: `res/layout/fragment_task_detail.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="24dp"
    android:background="#FFFFFF">

    <TextView
        android:id="@+id/tvDetailTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="22sp"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/tvDetailAddress"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:textSize="15sp"
        android:textColor="#555555" />

    <TextView
        android:id="@+id/tvDetailStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:textSize="16sp"
        android:textStyle="italic" />

    <Button
        android:id="@+id/btnMarkCompleted"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="32dp"
        android:text="Mark as Completed" />

</LinearLayout>
```

### Fragment Class: `TaskDetailFragment.java`
```java
package com.example.taskdispatcher.ui.fragment;

import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.Button;
import android.widget.TextView;
import android.widget.Toast;
import androidx.annotation.NonNull;
import androidx.annotation.Nullable;
import androidx.fragment.app.Fragment;
import com.example.taskdispatcher.R;
import com.example.taskdispatcher.data.repository.TaskRepository;

public class TaskDetailFragment extends Fragment {

    private static final String ARG_TASK_ID = "arg_task_id";
    private int taskId = -1;
    private TaskRepository repository;

    // Factory method to supply arguments safely
    public static TaskDetailFragment newInstance(int taskId) {
        TaskDetailFragment fragment = new TaskDetailFragment();
        Bundle args = new Bundle();
        args.putInt(ARG_TASK_ID, taskId);
        fragment.setArguments(args);
        return fragment;
    }

    public TaskDetailFragment() {}

    @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // Extract arguments during Fragment creation
        if (getArguments() != null) {
            taskId = getArguments().getInt(ARG_TASK_ID, -1);
        }
    }

    @Nullable
    @Override
    public View onCreateView(@NonNull LayoutInflater inflater, 
                             @Nullable ViewGroup container, 
                             @Nullable Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_task_detail, container, false);
    }

    @Override
    public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);

        repository = new TaskRepository(requireActivity().getApplication());

        TextView tvTitle = view.findViewById(R.id.tvDetailTitle);
        TextView tvAddress = view.findViewById(R.id.tvDetailAddress);
        TextView tvStatus = view.findViewById(R.id.tvDetailStatus);
        Button btnCompleted = view.findViewById(R.id.btnMarkCompleted);

        // Fetch task from Room using the ID received via Bundle
        if (taskId != null && taskId != -1) {
            repository.getTaskWithLogs(taskId).observe(getViewLifecycleOwner(), taskWithLogs -> {
                if (taskWithLogs != null && taskWithLogs.task != null) {
                    tvTitle.setText(taskWithLogs.task.getTitle());
                    tvStatus.setText("Status: " + taskWithLogs.task.getStatus());

                    if (taskWithLogs.task.getLocation() != null) {
                        tvAddress.setText("Site: " + taskWithLogs.task.getLocation().getAddress());
                    }
                }
            });
        }

        btnCompleted.setOnClickListener(v -> {
            repository.updateStatus(taskId, "Completed");
            Toast.makeText(requireContext(), "Ticket marked as Completed", Toast.LENGTH_SHORT).show();
            // Pop the fragment back stack to return to the list
            requireActivity().getSupportFragmentManager().popBackStack();
        });
    }
}
```

---

## 5. Hosting the Dynamic Flow in `MainActivity.java`

`MainActivity` no longer handles tickets or views. Its sole responsibility is to act as a **container** and orchestrate initial fragment transactions.

```java
package com.example.taskdispatcher;

import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;
import com.example.taskdispatcher.ui.fragment.TaskListFragment;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // CRITICAL: Prevent overlapping fragments on screen orientation change!
        // If savedInstanceState != null, Android automatically restores existing fragments.
        if (savedInstanceState == null) {
            getSupportFragmentManager().beginTransaction()
                    .setReorderingAllowed(true)
                    .add(R.id.fragment_container, new TaskListFragment())
                    .commit();
        }
    }
}
```

---

### In-Class Diagnostic Questions

1. **Why do we use `getViewLifecycleOwner()` instead of `this` when observing `LiveData` inside a Fragment?**
    * *Answer:* A Fragment’s instance can survive while its View is destroyed and recreated (for example, when navigating forward and then pressing Back). Using `this` binds the observer to the Fragment's lifecycle, resulting in duplicate callbacks and memory leaks every time the View is recreated.
2. **What happens if you omit `.addToBackStack(null)` during a `replace()` transaction?**
    * *Answer:* When the user presses the system Back button on the detail screen, the application exits entirely instead of navigating back to the list screen.
3. **Why must the check `if (savedInstanceState == null)` be placed around the initial fragment transaction in `MainActivity`?**
    * *Answer:* When a configuration change (such as rotating the phone) occurs, Android saves and restores all active fragments automatically. Without this check, a brand-new `TaskListFragment` is instantiated and layered on top of the restored one, causing UI glitches and duplicate instances.

---

### Bridge to Lecture 8
Review what we achieved:
> *"We successfully passed data **downward** from an Activity to a Fragment using `newInstance()` and `Bundle`. But what happens when an event happens inside a Fragment, and we need to pass data **upward** back to the host Activity, or horizontally **between two child Fragments** without coupling them together?"*

**In Lecture 8**, we cover:
* The **Interface Callback Pattern** for Fragment-to-Activity communication.
* Modern cross-fragment messaging using the **Fragment Result API (`setFragmentResult` / `setFragmentResultListener`)**.