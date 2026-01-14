# Understanding Project Management in NodeJS

---

## a. Package Managers

### What is a package manager?
A **package manager** is a tool that helps developers **install, update, and manage libraries or packages** in their projects.  
It keeps track of all the packages your project depends on.

**Example:** NPM, Yarn, or PNPM.

---

### Why do we need package managers in backend development?
- Backend projects often need external libraries (like Express for routing, Mongoose for MongoDB).  
- Package managers make it **easy to install and update** these libraries without manually downloading them.  
- They also **track versions** to avoid conflicts between packages.

---

### Problems faced if package managers are not used
- Manual installation of libraries is error-prone.
- Difficult to track versions.
- Sharing the project with teammates becomes hard because they may not know which libraries are required.
- Updating libraries manually is tedious.

---

## b. NPM (Node Package Manager)

### What is NPM?
**NPM (Node Package Manager)** is the **default package manager for Node.js**.  
It comes installed automatically with Node.js.

---

### Why is NPM important for Node.js applications?
- It allows you to **install third-party libraries** quickly.
- Helps manage **project dependencies**.
- Ensures your project can be **shared and run on other machines** easily.

---

### How NPM helps in managing dependencies
- NPM installs packages and stores them in the **node_modules** folder.  
- Keeps track of all dependencies in **package.json**.  
- You can use commands like:
  ```bash
  npm install express
  npm update
  npm uninstall lodash
