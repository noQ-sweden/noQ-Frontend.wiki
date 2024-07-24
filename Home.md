Welcome to the noQ-Frontend wiki!

# Prerequisites for Running the Project

Node.js: Ensure that you have Node.js installed. You can download and install it from [the official Node.js website](https://nodejs.org/).
Set up developer environment

To get started with the development environment, follow these steps:

with terminal open root of repo, Type these commands

`npm install`
`npm run dev`

This will install the necessary dependencies and start the development server. You can access the client at http://localhost:5173/.

# Configuration 

# Project Structure

# Troubleshooting

# Useful Tools and Plug-ins
## VS Code
If you're developing with VS Code, following plug-ins will make your life a bit easier
* "ESLint" statically analyzes your code to quickly find problems.
* "Tailwind CSS IntelliSense" to get autocompletion, syntax highlighting, and linting for the Tailwind CSS.

# Learning Material
* Project uses Vite for builds. You can find a comprehensive 33 video guide to Vite in youtube: [https://www.youtube.com/playlist?list=PLXDouhCU5r6qxq4Ad3bXpzJEQtRvMKuST](https://www.youtube.com/playlist?list=PLXDouhCU5r6qxq4Ad3bXpzJEQtRvMKuST)
* Tailwind css documentation: [https://tailwindcss.com/docs](https://tailwindcss.com/docs)

# GitHub Workflow
In our organization, we use GitHub workflows to automate the testing, building, and deployment of our projects. These workflows are defined using YAML files located in the .github/workflows directory of each repository.

### Workflow Files
Each workflow file in the .github/workflows directory defines a specific pipeline. Here are the main components of our workflow file with explanations:

  * Triggers: Specify the events that trigger the workflow, such as push, pull_request or manually with workflow_dispatch.
  * Jobs: Define a sequence of tasks that the workflow will run. Each job runs in a fresh instance of a virtual environment.
  * Steps: Individual tasks within a job. These can include actions like checking out the repository, setting up Node.js, installing dependencies, 
    running tests, and deploying the application.

### Pipelines
 * tests.yml: This file runs the command npm run lint, which usually executes a linter (a tool that analyzes the source code to find potential errors) 
   as defined in the project's package.json. Linting helps maintain code quality and coding standards.
 
 * codeql.yml: CodeQL performs static analysis of your code, meaning it inspects the code without executing it. This allows it to identify potential 
   vulnerabilities, bugs, and code smells early in the development process. CodeQL can detect a wide range of security issues, including SQL injection, 
   cross-site scripting (XSS), buffer overflows, and other common vulnerabilities.

