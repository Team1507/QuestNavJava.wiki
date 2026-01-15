**Navigation:**  
➡️ [[Overview — RRT Path Generator|RRT-Overview]]  
➡️ [[Generating Paths|RRT-Generating-Paths]]  
➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]  

# **RRT Visualization Tools**
### *How to understand, inspect, and debug RRT trees and trajectories*

---

# **Why Visualize the RRT?**
RRT is a sampling‑based algorithm. It builds a tree of random points that expand outward until they reach the goal.  
Seeing the tree helps students understand:

- How the planner explores free space  
- Why some paths are longer or more curved  
- How obstacles influence the tree shape  
- When tuning parameters are too strict or too loose  
- Why the fallback path might trigger  

A visualization turns the algorithm from “magic” into something intuitive and teachable.

---

# **What an RRT Tree Looks Like**
An RRT tree has three main components:

- **Nodes** — random valid points in free space  
- **Edges** — straight‑line connections between nodes  
- **Final Path** — the optimized sequence of nodes from start → goal  

Below is a simple example of what an RRT tree *conceptually* looks like.

This is **not** generated from your robot — it’s a hand‑crafted SVG so GitHub Wiki can render it — but it visually matches the structure of a real RRT.

---

# **Example RRT Tree (SVG Visualization)**  

<html>
<div style="border:1px solid #ccc; padding:10px; width:600px;">
<svg width="600" height="400">

  <!-- Field background -->
  <rect x="0" y="0" width="600" height="400" fill="#f8f8f8" stroke="#ccc"/>

  <!-- Obstacle polygon -->
  <polygon points="260,120 340,120 380,200 340,280 260,280 220,200"
           fill="#ffe0e0" stroke="#cc6666" stroke-width="2"/>

  <!-- RRT edges -->
  <line x1="50" y1="350" x2="120" y2="300" stroke="#999"/>
  <line x1="120" y1="300" x2="180" y2="260" stroke="#999"/>
  <line x1="180" y1="260" x2="240" y2="220" stroke="#999"/>
  <line x1="240" y1="220" x2="300" y2="180" stroke="#999"/>
  <line x1="300" y1="180" x2="360" y2="150" stroke="#999"/>
  <line x1="360" y1="150" x2="420" y2="140" stroke="#999"/>
  <line x1="420" y1="140" x2="500" y2="100" stroke="#999"/>

  <!-- Additional branches -->
  <line x1="180" y1="260" x2="200" y2="300" stroke="#bbb"/>
  <line x1="200" y1="300" x2="240" y2="330" stroke="#bbb"/>
  <line x1="240" y1="330" x2="300" y2="340" stroke="#bbb"/>

  <line x1="240" y1="220" x2="260" y2="180" stroke="#bbb"/>
  <line x1="260" y1="180" x2="280" y2="140" stroke="#bbb"/>

  <!-- Final path (highlighted) -->
  <polyline points="50,350 120,300 180,260 240,220 300,180 360,150 420,140 500,100"
            fill="none" stroke="#0074D9" stroke-width="3"/>

  <!-- Start and goal -->
  <circle cx="50" cy="350" r="6" fill="#2ECC40"/>
  <text x="60" y="355" font-size="12">Start</text>

  <circle cx="500" cy="100" r="6" fill="#FF4136"/>
  <text x="510" y="105" font-size="12">Goal</text>

</svg>
</div>

This produces a clean, readable diagram showing:

- A central obstacle  
- RRT exploration branches  
- The optimized final path  
- Start and goal markers  

It’s perfect for teaching students what the algorithm is doing.

---

# **How to Visualize Your Robot’s Actual RRT Tree**
If you want to visualize the *real* tree your robot generates, you have two options:

---

## **Option 1 — Export Tree Data to CSV**
Log:

- Node positions  
- Parent indices  
- Final waypoint list  

Then load it into:

- Python (matplotlib)  
- Excel  
- Desmos  
- Jupyter Notebook  

This is the easiest way to get a high‑fidelity plot.

---

## **Option 2 — Render Live in SmartDashboard / AdvantageScope**
You can publish:

- Nodes as `Field2d` objects  
- Edges as line segments  
- Final path as a polyline  

AdvantageScope supports:

- Polylines  
- Field overlays  
- Real‑time updates  

This gives you a live view of the tree during autonomous.

---

# **What to Look For in a Visualization**
A good RRT tree should:

- Spread widely through free space  
- Bend around obstacles  
- Converge toward the goal  
- Produce a smooth final path  

If you see:

- **All nodes clustered** → stepSize too small  
- **Tree failing to reach goal** → goalSnapRadius too small  
- **Tree hitting obstacles** → inflate too small  
- **Very long paths** → neighborRadius too small  

Visualization makes tuning dramatically easier.

---

# **Where to Go Next**
➡️ [[Generating Paths|RRT-Generating-Paths]]  
Learn how to call and tune the planner.

➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]  
Use RRT paths inside multi‑step autonomous routines.

➡️ [[Advanced Options|RRT-Advanced]]  
Explore tuning, rewiring, and performance optimization.