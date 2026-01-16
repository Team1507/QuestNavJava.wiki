# **🧭 QuestNav — Creating Navigation Nodes**

**Navigation:**  
➡️ [[What Is QuestNav|QuestNav-Overview]]  
➡️ [[Architecture|QuestNav-Architecture]]  
➡️ [[Integrating with RobotContainer|QuestNav-Integration]]  
➡️ [[Example Autonomous Routines|QuestNav-Examples]]  

# **Creating Navigation Nodes**
### *Defining Field‑Aware Waypoints for Autonomous Navigation*

---

# **What Are Navigation Nodes?**
Navigation nodes are the **foundation** of QuestNav.  
A navigation node is a **named field location** represented by a `Pose2d` that your robot can move to during autonomous routines.

Nodes give your robot a shared vocabulary of places, such as:

- **Source pickup points**  
- **Reef scoring positions**  
- **Midfield alignment spots**  
- **Staging areas**  
- **Safe traversal points**  

Instead of hard‑coding coordinates inside commands, QuestNav centralizes them into a clean, readable structure.

---

# **Why Nodes Matter**
Nodes solve several common problems in FRC autonomous programming:

- **Hard‑coded poses** scattered across commands  
- **Inconsistent coordinate systems**  
- **Duplicated logic** for scoring locations  
- **Difficulty updating field layouts**  
- **Unclear autonomous routines**  

By defining nodes once, you gain:

- **Consistency** — all commands reference the same field map  
- **Readability** — autonomous code becomes self‑documenting  
- **Maintainability** — update a node once, and all routines update automatically  
- **Flexibility** — easy to add new scoring positions or alignment points  

Nodes turn your autonomous system into a **field‑aware navigation layer**.

---

# **How Nodes Are Represented**
Nodes are defined as simple Java objects:

```java
public record NavNode(String name, Pose2d pose) {}
```

QuestNav stores them in a structured map:

```java
private final Map<String, NavNode> nodes = new HashMap<>();
```

Each node has:

- A **name** (e.g., `"REEF_FRONT_LEFT"`)  
- A **Pose2d** (field‑relative X, Y, rotation)  

This makes nodes:

- Easy to reference  
- Easy to serialize  
- Easy to visualize  
- Easy to update  

---

# **Defining Nodes in Code**
Nodes are typically defined inside a dedicated file such as:

`src/main/java/frc/robot/subsystems/quest/QuestNav.java`

Example:

```java
addNode("REEF_FRONT_LEFT", new Pose2d(4.50, 4.00, Rotation2d.fromDegrees(180)));
addNode("REEF_FRONT_RIGHT", new Pose2d(4.50, 3.00, Rotation2d.fromDegrees(180)));

addNode("SOURCE_LEFT", new Pose2d(1.20, 7.80, Rotation2d.fromDegrees(0)));
addNode("SOURCE_RIGHT", new Pose2d(1.20, 0.40, Rotation2d.fromDegrees(0)));

addNode("MIDFIELD_SAFE", new Pose2d(8.00, 4.10, Rotation2d.fromDegrees(90)));
```

You can define as many nodes as you want — QuestNav does not impose limits.

---

# **Recommended Node Categories**
Most teams organize nodes into categories based on field layout.

### **Reef Nodes**
- **Front scoring positions**  
- **Back scoring positions**  
- **Left/right variants**  

### **Source Nodes**
- **Left source pickup**  
- **Right source pickup**  

### **Midfield Nodes**
- **Safe traversal points**  
- **Alignment points**  
- **Avoidance waypoints**  

### **Staging Nodes**
- **Pre‑match starting positions**  
- **Endgame parking spots**  

### **Custom Nodes**
- **Team‑specific alignment points**  
- **Vision‑assisted scoring offsets**  
- **RRT intermediate waypoints**  

Nodes are entirely customizable — they reflect your strategy, not a fixed template.

---

# **Using Nodes in Autonomous Commands**
Once nodes are defined, autonomous commands can reference them by name:

```java
questNav.goTo("REEF_FRONT_LEFT");
questNav.goTo("SOURCE_RIGHT");
questNav.goTo("MIDFIELD_SAFE");
```

This makes autonomous routines:

- Short  
- Readable  
- Easy to modify  
- Easy for students to understand  

---

# **Updating Nodes for a New Season**
When the field changes:

1. Update the coordinates in your node definitions  
2. Rebuild the robot code  
3. All autonomous routines automatically adapt  

No need to rewrite commands or trajectories.

---

# **Best Practices**
To keep your node system clean and maintainable:

- Group nodes by field element  
- Use descriptive names  
- Keep all nodes in one file  
- Use field drawings to verify coordinates  
- Add comments for special‑case nodes  
- Avoid embedding raw coordinates inside commands  

This ensures your navigation layer remains robust across the entire season.

---

# **Where to Go Next**
➡️ [[Integrating with RobotContainer|QuestNav-Integration]]  
Learn how to connect QuestNav to your drivetrain and command system.

➡️ [[Example Autonomous Routines|QuestNav-Examples]]  
See how nodes are used to build real autonomous paths.