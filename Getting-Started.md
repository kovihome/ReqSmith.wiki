# **Getting Started with ReqSmith**

Welcome to **ReqSmith**, the tool that transforms user requirements into source code! This guide will walk you through the basics of setting up ReqSmith, creating your first project, and generating code from your requirements.

---

## **Prerequisites**

Before you begin, make sure you have the following:

1. **System Requirements**:
    - A modern operating system (Windows, macOS, or Linux).
    - Java Runtime Environment (JRE) version 17 or later.

2. **Dependencies**:
    - Gradle (if you want to build from source).
    - Git (to clone the repository if needed).

3. **Basic Knowledge**:
    - Familiarity with application development and basic programming concepts.

---

## **Step 1: Installing ReqSmith**

### Option 1: Download the Latest Release
1. Visit the [Releases](https://github.com/kovihome/ReqSmith/releases) page on GitHub.
2. Download the latest **ReqSmith binary** (composer-_\<version\>_.zip or composer-_\<version\>_.tgz) for your operating system.
3. Unzip the package into your desired directory.
4. Add the `composer-<version>/bin` binary to your system's PATH for easy access.

### Option 2: Build from Source
1. Clone the ReqSmith repository:
   ```bash
   git clone https://github.com/kovihome/ReqSmith.git
   ```
2. Navigate to the project directory:
   ```bash
   cd ReqSmith
   ```
3. Build the application:
   ```bash
   ./gradlew build
   ```
4. Unzip the package into your desired directory:
   ```bash
   unzip ./app/build/distributions/composer-0.2.0.zip -d <your_directory>
   ```
5. Add it to the system's PATH:
   ```bash
   export PATH=$PATH:<your_directory>/composer-<version>/bin 
   ```
6. Run the application:
   ```bash
   composer <options>
   ```

---

## **Step 2: Setting Up Your First Project**

1. **Create a Project Directory**:
   ```bash
   mkdir my-first-project
   cd my-first-project
   ```
2. **Initialize the project structure**:
   
   Supposing you are using gradle build system.
   ```bash
   composer --init -b gradle
   ```
3. **Write a ReqM Model**:
   Create a file named `requirements.reqm` in the `src/main/reqm` directory and define your requirements using the **ReqM modeling language**. Here’s a simple example:
   ```reqm
   application MyFirstProject from application.CommandLineApplication {
      desciption: 'My first application developed with ReqSmith'
      version: 0.1.0
   }
   
   action start {
      print 'Hello World! This is my first ReqM developement.'
   }
   ```

4. **Run the ReqSmith Composer Tool**:

   Generate source code from your `requirements.reqm` file:
 
   Selecting kotlin as your favorite language for source code generated. 
   ```bash
   composer -l kotlin
   ```

5. **Check the Generated Code**:

   Navigate to the `build/src/main/kotlin` directory to explore the generated code for your application.


6. **Build Your project**:

   Once the code is generated, you can build it using the tools (gradle in this case) supported by the generated code's programming language or framework.
   In the `my-first-project` directory run the build command.
   ```bash
   ./gradlew build
   ```
   
7. **Testing Your Generated Application**
   ```bash
   ./gradlew run
   ```

---

## **Next Steps**

Now that you've created your first project with ReqSmith, here are some ways to continue learning:

1. **Explore Examples**: Check out the [Examples and Tutorials](#) section for more use cases.
2. **Try with a more complex application**: Use ReqSmith for a real world project.
3. **Develop Plugins**: Learn how to create your own plugins in the [Plugin Development Guide](#).
4. **Share Modules**: Contribute to the repository by adding your own modules.

If You like the way how ReqSmith development is going, feel free to help, support or donate this project.

---

## **Need Help?**

If you encounter any issues or have questions, feel free to reach out via the following channels:

- **GitHub Issues**: [Report Bugs or Request Features](https://github.com/kovihome/reqsmith/issues)
- **Community Forum**: [Join the Discussion](https://github.com/kovihome/ReqSmith/discussions)
- **Email Support**: [kovihome](mailto://kovihome86@gmail.com?subject=ReqSmith%20support)

---

Let’s start building the future of application development with ReqSmith!

