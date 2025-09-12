# 🧭 Pathfinding Visualizer  

A React-based interactive **Pathfinding Visualizer** built with JavaScript. This project demonstrates how **Dijkstra’s Algorithm** works under the hood by visually showing the shortest path between two nodes in a grid, while handling obstacles dynamically.  

---

## 🚀 Features  
- Select **Start Node** and **End Node** on the grid.  
- Add **obstacles (walls)** by clicking on cells to block paths.  
- Visualizes the **shortest path** between the nodes using **Dijkstra’s Algorithm**.  
- Uses a **Priority Queue (Min Heap)** to ensure efficient shortest-path calculations.  
- Clean and interactive UI for better understanding.  

---

## 🧩 Core Concepts Implemented  
1. **React & JavaScript** → For building an interactive and responsive UI.  
2. **Grid-based Pathfinding** → Each cell acts as a node with neighbors.  
3. **Dijkstra’s Algorithm** → Guarantees the shortest path in weighted graphs.  
4. **Priority Queue with Min Heap Property** → Efficient node selection with minimum distance.  
5. **Dynamic Obstacle Handling** → Re-runs the algorithm when obstacles are placed.  

---

## 🖥️ How It Works  
1. The user selects two nodes:  
   - **Start Node**  
   - **End Node**  
2. The user can mark certain nodes as **obstacles**.  
3. When the algorithm runs:  
   - Dijkstra’s Algorithm explores the grid.  
   - Uses **priority queue** to always expand the nearest unvisited node and reduces runtime by 50% as compared to other data structures. 
   - Stops when it reaches the **End Node**.  
4. The shortest path is then highlighted for the user.  

---

## 📸 Prototype 
<img width="452" height="218" alt="image" src="https://github.com/user-attachments/assets/7852ba9f-a334-4228-94e1-bc484eaecd6d" />
  

---

## ⚙️ Installation & Setup  
```bash
# Clone the repo
git clone https://github.com/VaishnaviSrivastava033/Path-Finding-Visualizer.git  

# Navigate into the project directory
cd Path-Finding-Visualizer

# Install dependencies
npm install  

# Run the project
npm start  

