# **Contributing to ReqSmith**

Thank you for your interest in contributing to **ReqSmith**! 🎉 Your help is highly appreciated, whether you're fixing bugs, improving documentation, or developing new features.

This document provides guidelines for contributing to ReqSmith to ensure a smooth and collaborative development process.

---

## **How to Contribute**

### 1️⃣ **Report Bugs and Issues**
If you encounter a bug or have a feature request, please check the [Issues](https://github.com/example/reqsmith/issues) page to see if it has already been reported. If not, create a **new issue** with the following details:

- A clear **title** describing the issue
- Steps to reproduce (if applicable)
- Expected vs. actual behavior
- Screenshots or logs (if relevant)
- Any related system details (OS, Java version, etc.)

👉 [Create a New Issue](https://github.com/example/reqsmith/issues/new)

---
### 2️⃣ **Create more realistic examples**
Create Your own examples, try to make more realistic ones, than the project examples,
try to forge source code from the project and build it.

Report errors, warning, even success with Your example.

---

### 3️⃣ **Fork the Repository**
To start contributing code:

1. **Fork** the repository on GitHub.
2. **Clone** your fork to your local machine:
   ```bash
   git clone https://github.com/YOUR_USERNAME/reqsmith.git
   cd reqsmith
   ```
3. **Create a new branch** for your changes:
   ```bash
   git checkout -b feature-or-bugfix-name
   ```

---

### 4️⃣ **Code Contributions**
- Follow the project's **coding style** (see [Code Style Guide](#6-code-style-guide)).
- Keep your changes **small and focused** (one feature or fix per pull request).
- Add comments and documentation where necessary.
- Ensure all tests pass before submitting.

Once your changes are ready:

1. **Commit your changes**:
   ```bash
   git add .
   git commit -m "Description of your changes"
   ```
2. **Push to your fork**:
   ```bash
   git push origin feature-or-bugfix-name
   ```
3. Open a **Pull Request (PR)** on GitHub.
    - Provide a **clear description** of what your PR does.
    - Mention any related **issues** (e.g., `Fixes #123`).
    - Wait for feedback from maintainers.

👉 [Create a Pull Request](https://github.com/example/reqsmith/pulls)

---

### 5️⃣ **Writing Plugins for ReqSmith**
ReqSmith supports a plugin system to generate code for different languages and frameworks. If you'd like to contribute a plugin:

- Check out the [Plugin Development Guide](#) to understand the structure.
- Ensure it follows ReqSmith’s **plugin architecture**.
- Submit it as a **Pull Request** once tested.

---

### 6️⃣ **Code Style Guide**
To maintain consistency, follow these rules:

✅ **General**
- Use **descriptive variable names**.
- Keep functions and methods **short and focused**.
- Write **clear and maintainable** code.

✅ **Formatting**
- Use **4 spaces for indentation**.
- Follow standard naming conventions (`camelCase` for variables, `PascalCase` for classes).
- Keep line lengths **under 100 characters**.

✅ **Git Commit Messages**
- Use **imperative** style: `"Fix bug in user authentication"` instead of `"Fixed bug..."`.
- Keep messages **concise but informative**.
- Reference related issues (`Fixes #123`).

---

### 7️⃣ **Contributing to Documentation**
Good documentation helps everyone! You can contribute by:

- Improving existing guides in the `docs/` directory.
- Adding examples or missing explanations.
- Fixing typos or formatting issues.

---

## **Code of Conduct**
Be respectful, kind, and constructive in discussions. We follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/).

---

## **Get in Touch**
💬 Join the discussion on [GitHub Discussions](https://github.com/example/reqsmith/discussions)  
🐞 Report issues in [GitHub Issues](https://github.com/example/reqsmith/issues)  
📧 Contact us at **support@reqsmith.com**
