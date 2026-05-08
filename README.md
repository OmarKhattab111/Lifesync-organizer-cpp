# Lifesync-organizer-cpp
LifeSync is a C++ console-based personal organization tool that integrates task management, event scheduling, and a note-taking system with undo functionality. It demonstrates core data structures and algorithms including linked lists, binary heaps, hash tables, and stacks.

```markdown
# LifeSync Organizer

A C++ console-based personal organization system for managing tasks, scheduling events, and maintaining notes with undo functionality.

## Features

### Task Management
- Add, remove, and search tasks
- Priority-based sorting (1 = highest priority)
- Search tasks by title or category
- Display all tasks in priority order
- Singly Linked List implementation

### Event Organizer
- Schedule events with time (HHMM format)
- Remove upcoming events
- View the next upcoming event
- Display all events in chronological order
- Min-Heap implementation

### Note System
- Create notes with unique titles
- Update note content
- Undo last change per note
- Hash table with linear probing for note access
- Linked Stack for undo history

## Data Structures Used

| Component | Data Structure | Purpose |
|-----------|---------------|---------|
| Tasks | Singly Linked List | Dynamic task storage with priority ordering |
| Events | Min-Heap | Efficient retrieval of earliest events |
| Notes | Hash Table + Linear Probing | Fast note lookup by title |
| Undo History | Linked Stack | Track note version history |

## Getting Started

### Prerequisites
- C++17 compatible compiler (g++, clang++, MSVC)
- Terminal or Command Prompt

### Compilation

Linux/Mac:
```bash
g++ -std=c++17 -o lifesync lifesync.cpp
./lifesync
```

Windows (MinGW):
```bash
g++ -std=c++17 -o lifesync.exe lifesync.cpp
lifesync.exe
```

## Usage Guide

### Main Menu
```
LifeSync Organizer
1. Task Management
2. Event Organizer
3. Note System
4. Exit
```

### Task Management Menu
```
1. Add Task
2. Remove Task
3. Search By Title
4. Search By Category
5. Display All Tasks
```

Example task addition:
```
Enter title: Complete project proposal
Enter Category: Work
Enter priority: 1
```

### Event Organizer Menu
```
1. Add Event
2. Remove Event
3. View Next Event
4. Display All Events
```

Example event addition:
```
Enter event title: Team Meeting
Enter event time (0000-2359, HHMM): 1430
Enter event description: Discuss Q3 goals
```

### Note System Menu
```
1. Add Note
2. Update Note
3. Undo Last Change
4. Display All Notes
```

Example note operation:
```
Enter note title: MeetingNotes
Enter note content: Discussed budget and timeline
```

## Code Structure

```
lifesync.cpp
├── TaskNode              // Node structure for tasks
├── TaskLinkedList        // Priority-sorted task list
├── Event                 // Event data structure
├── EventMinHeap          // Min-heap for event scheduling
├── StackNode             // Node for undo stack
├── LinkedStack           // Stack implementation
├── MyNote                // Note with undo capability
├── NoteSystem            // Hash table note management
└── main()                // Application entry point
```

## Algorithms

### Task Priority Insertion
- Tasks inserted in priority order automatically
- O(n) insertion time
- Maintains sorted list without explicit sorting

### Event Heap Operations
- Insert: O(log n) - Bubble up to maintain heap property
- Extract Min: O(log n) - Remove root and heapify
- Heap Sort: O(n log n) - Display all events chronologically

### Note Hash Table
- Hash Function: Sum of ASCII values modulo table size
- Collision Resolution: Linear probing
- Undo: Stack-based history with O(1) operations

## Author

Omar Khattab / OmarKhattab111
```
