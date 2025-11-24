# **Welcome to the ReqSmith Wiki**

Welcome to the official documentation for **ReqSmith**, a new approach to application development. ReqSmith enables developers to generate source code for virtually any programming language and framework directly from a **user requirements model**. This wiki provides everything you need to get started, master the tool, and extend its functionality with plugins and custom modules.

---

## **What is ReqSmith? - An Overview**

ReqSmith is a tool that bridges the gap between **user requirements** and **source code generation**, simplifying application development. Using the **ReqM model**, ReqSmith captures requirements in a structured way and generates complete source code for your application. Its modular design ensures flexibility and extensibility for various programming languages, frameworks, and architectures.

**Key Features**
- **Separate application plan and implementation**: Developer defines only the requirement, the application's code generators are responsible for the implementation.
- **Convention over Configuration**: No need to define everything explicitly, for missing pieces pre-defined defaults will be used.  
- **Requirement-Driven Development**: Define user requirements using the **ReqM requirement model** in an abstract, consistent, validable and testable manner.
- **Composing requirements**: As user defined requirements are usually incomplete, ReqSmith gathers the missing pieces from a large repository of design patterns, best practices and framework modules.
- **Repository of Predefined Modules**: Use and share ready-to-go modules for common application features.
- **Code Generation by Plugins**: Automatically generate source code tailored to your specifications. Using plugins enables to create application for theoretically any of platforms, languages, frameworks or build systems.
- **Incremental development**: Early application prototype can be built and tested in every stage of the requirement definition.

[Learn more about ReqSmith, its architecture, and the way it handles the development.](#)
 
## **Planning the App - Requirement Model**
Dive deep into the **ReqM modeling language**, including its syntax, supported elements.
- [Requirements in general](./ReqM-Requirements)
- [What is Requirement Model?](./ReqM-General)
- [General syntax of ReqM elements](./ReqM-Syntax)
- ReqM element types: [application](./ReqM-Application), [module](#), [entity](#), [class](#), [actor](#), [view](#), [feature](#), [style](./ReqM-Style)

## **Building Blocks - The Repository System**
Explore the **repository** of predefined building blocks for common application features, or learn how to create and share your own.
- [What is the ReqSmith Repository?](#)
- Composing requirements into effective model
- Repository structure
- [Predefined Modules in the Standard Repository](#)
- Creating Custom Modules
- Managing the Repository

## **Create the App - Implementation**
Discover how to control the implementation of the application.
- Architecture of the application
- [Art and design](#)
- [Code generation and generators](#)
- Plugin System
- Create your own custom plugin

## **Using Forge Application**
Learn how the **Forge application** processes the ReqM model to generate source code and how to configure it to suit your project.
- [Create project structure for ReqM](#)
- [Compose model and generate source code](#)
- Publish requirement modul
- Generate documentation
- Generate tests
- Back annotation / Reverse engineering

## **Typical Use Cases**
Examine typical use cases of application development with ReqSmith system.
- "Hello, world!" command line application
- View templates
- Persistence
- Scheduled background activity
- Architecture of a Large Company System

---

## **Getting Started with ReqSmith**

Ready to dive in? Here’s how to get started:

1. **[Install ReqSmith](./Getting-Started)**:
    - Follow the installation guide to set up ReqSmith on your system.
2. **Create Your First Project**:
    - Learn how to write a simple **ReqM model** and generate code.
3. **Explore Examples and Tutorials**:
    - Check out real-world examples and walkthroughs to understand how ReqSmith can simplify your workflow.

---

## **FAQ**
- Find answers to frequently asked questions about ReqSmith.

---

## **Additional Resources**
- Explore API documentation, release notes, and contribution guidelines.
- Tutorials

---

## **Contribute to ReqSmith**

ReqSmith is a community-driven tool. We welcome your contributions! You can contribute by:

- Creating new **plugins** or improving existing ones.
- Adding new **modules** to the repository.
- Reporting bugs or suggesting features.
- Contributing to the documentation.

Check the [Contributing Guidelines](./Contributing) for more details.

---

## **Contact and Support**

Need help? Reach out to us through the following channels:

- **Email**: support@reqsmith.com
- **Community Forum**: [ReqSmith Discussions](https://example.com/discussions)
- **Slack/Discord**: Join our developer community (link to the channel).
- **GitHub**: Report issues or submit pull requests on our [GitHub Repository](https://github.com/kovihome/reqsmith).

---

Let’s get started with ReqSmith and redefine the way applications are built!
