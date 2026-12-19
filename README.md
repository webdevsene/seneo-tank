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

# Launch hugo project after clone/ Comment démarrer le projet hugo site en local
Option 1 — Installation via Chocolatey (recommandée)
Si tu as Chocolatey installé, dans PowerShell en tant qu'administrateur :
powershellchoco install hugo-extended -y
Option 2 — Installation manuelle

Va sur github.com/gohugoio/hugo/releases
Télécharge hugo_extended_X.X.X_windows-amd64.zip
Extrais hugo.exe dans un dossier, par exemple C:\Hugo\bin\
Ajoute ce dossier au PATH Windows :

Recherche "variables d'environnement" dans le menu démarrer
Variables système → Path → Modifier → Nouveau → C:\Hugo\bin


Ferme et rouvre PowerShell

Option 3 — Via Scoop
powershellscoop install hugo-extended
Vérification après installation
powershellhugo version
Tu devrais voir quelque chose comme hugo v0.147.x+extended. Ensuite hugo server dans ton dossier seneo-tank fonctionnera normalement.

Tu utilises la version extended de Hugo ? Certains thèmes (notamment ceux avec Sass/SCSS) l'exigent — si tu as une erreur liée aux styles après installation, c'est probablement la cause.