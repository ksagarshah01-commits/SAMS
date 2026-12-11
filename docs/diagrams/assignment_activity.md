# Assignment creation activity

This diagram shows how SAMS checks a student's session and assignment details before saving the assignment.

```mermaid
flowchart TD
    A["Student enters assignment details"] --> B["React sends POST /api/assignments"]
    B --> C{"Signed in with a valid token?"}
    C -- No --> D["Reject request"]
    C -- Yes --> E{"Assignment details valid?"}
    E -- No --> F["Return a validation error"]
    F --> A
    E -- Yes --> G["Save assignment with the student's user ID"]
    G --> H["Return HTTP 201 with the saved assignment"]
```
