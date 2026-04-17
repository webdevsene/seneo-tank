# Hugo Project Startup Guide

steps:
  - name: "Navigate to project directory"
    command: "cd your-hugo-project"
  
  - name: "Install dependencies"
    command: "hugo mod get -u"
    description: "Update Hugo modules if the project uses them"
  
  - name: "Start development server"
    command: "hugo server -D"
    description: "Runs local server at http://localhost:1313 with draft posts"
  
  - name: "Build for production"
    command: "hugo"
    description: "Generates static files in /public folder"

troubleshooting:
  - issue: "Command 'hugo' not found"
    solution: "Verify Hugo is installed and PATH is configured correctly"
  
  - issue: "Port 1313 already in use"
    solution: "Use 'hugo server -p 1314' to specify a different port"
  
  - issue: "Theme not loading"
    solution: "Check config.toml for correct theme name and ensure theme folder exists"

notes:
  - "Press Ctrl+C to stop the development server"
  - "Changes are hot-reloaded automatically"
  - "Check config.toml for project configuration"
  - "Content files are in the 'content' folder"