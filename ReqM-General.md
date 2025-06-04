# **What is the ReqM Model?**

The **requirements** are usually provided by the client in textual form. During the design phase of the application, these need to be interpreted and transformed into a format that enables the designer to create the **application model** — typically represented as UML diagrams — and the developer to implement the **application code** accordingly.

In the **ReqSmith system**, this principle is modified: instead of modeling the application directly, we **model the requirements themselves** in an abstract form. This enables the application to be **generated automatically**. This concept is called the **Requirement Model**, and it is supported by a dedicated description language called **ReqM**.

The Requirement Model has been designed with the following principles in mind:

* **Simplicity** – The model should be defined using a small set of simple rules, all main elements of the language have the same structure. 
* **Abstraction** – The model must be abstract enough to allow automatic generation of the application.
* **Flexibility** – The language should be flexible in a sense that an element can be in more than one part,
  these parts can be placed in different files, so the requirements can be structured in any way that fits the user's needs.
* **Incompleteness** – The model does not need to be fully complete (as is often the case in real life); the ReqSmith system compensates for missing elements using best practices, typical use cases, and design patterns, and assigns default values to every element.

The Requirement Model allows for the specification of requirements related to **application design**. Implementation-specific aspects are handled later by the **code generators** during application generation.

The model currently supports the following types of requirements:

* **Functional requirements**
* **Data structure requirements**
* **Design requirements**
* **Architecture requirements** *(partially)*
