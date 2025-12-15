# Porfolio Project - Stage 1 Report

## Stage 1: Team Formation and Idea Development

### 0. Team Formation

- **Project Manager**: Sunny Pritchard
- **Frontend Developer**: Sunny Pritchard
- **Backend Developer**: Sunny Pritchard
- **Designer**: Sunny Pritchard

---

### 1. Research and Brainstorming

**Main Idea:** Creation of a fullstack todo web application to help users organize and track their daily tasks efficiently.

**Mind Mapping:**

```
                              Todo Web App
                                   │
       ┌───────────┬───────────┬───┴───┬───────────┬───────────┐
       │           │           │       │           │           │
   User Types  Features    Data    Interfaces  Integrations
       │           │           │       │           │
       ├─Personal  ├─Create    ├─Tasks ├─Web       ├─Calendar
       ├─Teams     ├─Read      ├─Users ├─Mobile    ├─Email
       └─Guest     ├─Update    ├─Lists ├─PWA       ├─Notifications
                   ├─Delete    └─Tags  └─Dark mode └─Third-party APIs
                   ├─Filter
                   ├─Search
                   ├─Sort
                   └─Due dates
```

**SCAMPER Framework:**

| Method | Application |
|--------|-------------|
| **Substitute** | Replace paper to-do lists and scattered notes with a unified digital platform |
| **Combine** | Merge task management, reminders, and progress tracking into one seamless experience |
| **Adapt** | Adapt the interface based on user preferences (themes, layouts, view modes) |
| **Modify** | Simplify task creation with smart defaults and quick-add features |
| **Put to another use** | Use task completion data to generate productivity insights and statistics |
| **Eliminate** | Remove unnecessary clicks and friction in the task management workflow |
| **Reverse** | Instead of users finding tasks, suggest prioritized tasks based on deadlines and importance |

**"How Might We" Questions:**
- How might we make task creation as frictionless as possible?
- How might we help users prioritize their most important tasks?
- How might we keep users motivated to complete their tasks?
- How might we organize tasks in a way that reduces overwhelm?
- How might we make the app accessible across all devices?

---

### 2. Idea Evaluation

**Evaluation Criteria:**

| Criterion | Score | Notes |
|-----------|-------|-------|
| Technical Feasibility | 9/10 | Well-documented patterns, many resources available |
| Potential Impact | 7/10 | Competitive market but universal need |
| Skills Alignment | 8/10 | Great for learning fullstack development |
| Scalability | 9/10 | Can start simple and add features incrementally |

**Risks and Constraints:**

| Category | Risk | Mitigation |
|----------|------|------------|
| **Competition** | Many todo apps already exist (Todoist, TickTick, etc.) | Focus on unique features or specific niche |
| **Scope Creep** | Easy to keep adding "one more feature" | Stick to MVP, use feature backlog |
| **Technical** | Authentication, data persistence, real-time sync | Use proven libraries and services |
| **UX** | Poor UX leads to abandonment | Prioritize simplicity and usability |
| **Performance** | Slow load times or laggy interactions | Optimize from the start, lazy loading |

---

### 3. Decision and Refinement

**Problem Solved:**

This application solves the problem of disorganized task management by providing a clean, intuitive interface to capture, organize, and track tasks. It addresses the need for a simple yet powerful tool that works across devices without the complexity of enterprise solutions.

**Target Audience:**
- Students managing assignments and deadlines
- Professionals tracking work tasks
- Individuals wanting to organize personal goals
- Anyone seeking a simple productivity tool

**MVP Features (v1.0):**

| Feature | Priority | Description |
|---------|----------|-------------|
| User Authentication | High | Sign up, login, logout functionality |
| Create Tasks | High | Add new tasks with title and optional description |
| View Tasks | High | Display all tasks in a clean list |
| Update Tasks | High | Edit task details |
| Delete Tasks | High | Remove tasks |
| Mark Complete | High | Toggle task completion status |
| Filter Tasks | Medium | Filter by status (all, active, completed) |
| Responsive Design | High | Works on desktop and mobile |

**Future Features (v2.0+):**

| Feature | Version | Description |
|---------|---------|-------------|
| Due Dates & Reminders | v2.0 | Set deadlines with notifications |
| Categories/Lists | v2.0 | Organize tasks into groups |
| Tags & Labels | v2.0 | Flexible task categorization |
| Search | v2.0 | Find tasks quickly |
| Dark Mode | v2.0 | Theme toggle |
| Drag & Drop Reordering | v2.5 | Manual task prioritization |
| Recurring Tasks | v2.5 | Tasks that repeat on schedule |
| Subtasks | v3.0 | Break tasks into smaller steps |
| Collaboration | v3.0 | Share lists with others |
| Statistics & Insights | v3.0 | Productivity analytics |
| Calendar Integration | v3.5 | Sync with Google Calendar, etc. |
| Offline Support (PWA) | v3.5 | Work without internet |

