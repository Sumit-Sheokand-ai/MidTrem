# Use Case Diagram - Register New Status

```
+------------------+
|                  |
|      User        |
|                  |
+--------+---------+
         |
         |
         | uses
         |
         v
+--------+-----------------------+
|                                |
|  Register New Status           |
|                                |
|  +---------------------------+ |
|  | 1. Enter Status Number    | |
|  +---------------------------+ |
|                                |
|  +---------------------------+ |
|  | 2. Validate Format        | |
|  |    <<include>>            | |
|  +---------------------------+ |
|                                |
|  +---------------------------+ |
|  | 3. Display Status Options | |
|  +---------------------------+ |
|                                |
|  +---------------------------+ |
|  | 4. Select Status          | |
|  +---------------------------+ |
|                                |
|  +---------------------------+ |
|  | 5. Confirm Registration   | |
|  +---------------------------+ |
|                                |
+--------------------------------+
         |
         | <<extend>>
         |
         v
+--------------------------------+
|                                |
|  Handle Invalid Format         |
|                                |
|  - Display Error Message       |
|  - Prompt Re-entry             |
|                                |
+--------------------------------+


System Boundary: Status Management System

Actors:
- User (Primary Actor)

Use Cases:
- Register New Status (Main Use Case)
- Validate Format (Included Use Case)
- Handle Invalid Format (Extension Use Case)
```

## Use Case Diagram Description:

**Actor:**
- User: The person who wants to register a new status in the system

**Use Cases:**

1. **Register New Status (Main Use Case)**
   - Primary functionality for adding new status
   - Includes validation and selection process

2. **Validate Format (<<include>>)**
   - Mandatory validation step
   - Checks if status number is in correct String format
   - Always executed as part of registration

3. **Handle Invalid Format (<<extend>>)**
   - Extension point when validation fails
   - Displays error and allows re-entry
   - Only executed when invalid input is detected

**Relationships:**
- User → Register New Status (Association)
- Register New Status <<include>> Validate Format
- Validate Format <<extend>> Handle Invalid Format

**System Boundary:**
Status Management System
