# À propos de ce portfolio seneo-tank
Seneo-tank est un portfolio personnalisé mais basé sur Hugo Uilite. Hugo Uilite est un thème de portfolio basé sur Hugo, conçu pour les designers et les développeurs qui souhaitent créer un site de portfolio esthétique sans trop d’efforts. Il propose une version gratuite comprenant les sections essentielle.

## Qu’est-ce que Hugo Uilite ?
Hugo Uilite est un thème de portfolio reposant sur le générateur de sites statiques Hugo, développé par UICard. Il utilise les répertoires de contenu et la configuration standard de Hugo pour générer un site web de portfolio statique comprenant une section Compétences, une chronologie de l’expérience professionnelle, une section Services, un formulaire de contact et des liens vers les réseaux sociaux. La version gratuite couvre l’essentiel ; la version Pro l’enrichit d’un blog, d’une vitrine de travaux/portfolio, de commentaires Disqus, d’une documentation et d’une assistance directe.

## Fonctionnalités clés de seneo-tank
- Section *« Compétences »* — Affichez une liste de vos compétences dans une section dédiée sur la page d’accueil.
- Chronologie de votre parcours — Présentez votre parcours professionnel ou les étapes clés de votre carrière sous forme de chronologie.
- Section *« Services »* — Présentez les services que vous proposez ; cette section convient aussi bien aux freelances qu’aux agences.
- Formulaire de contact via Formspree — Inscrivez-vous sur Formspree, créez un projet et un formulaire, puis ajoutez l’URL de votre formulaire dans le fichier data/config.json pour recevoir des messages.
- Liens vers les réseaux sociaux — Créez des liens vers vos profils sur les réseaux sociaux à partir des icônes intégrées au thème.
Bon référencement naturel (SEO) — Le thème est conçu dès le départ avec une structure optimisée pour les moteurs de recherche.


# Hugo Project Startup Guide
steps:

name: "Navigate to project directory" command: "cd your-hugo-project"

name: "Install dependencies" command: "hugo mod get -u" description: "Update Hugo modules if the project uses them"

name: "Start development server" command: "hugo server -D" description: "Runs local server at http://localhost:1313 with draft posts"

name: "Build for production" command: "hugo" description: "Generates static files in /public folder"

troubleshooting:

issue: "Command 'hugo' not found" solution: "Verify Hugo is installed and PATH is configured correctly"

issue: "Port 1313 already in use" solution: "Use 'hugo server -p 1314' to specify a different port"

issue: "Theme not loading" solution: "Check config.toml for correct theme name and ensure theme folder exists"

notes:

"Press Ctrl+C to stop the development server"
"Changes are hot-reloaded automatically"
"Check config.toml for project configuration"
"Content files are in the 'content' folder"

# Hugo Uilite Portfolio theme

![Hugo UILite Portfolio](https://api.uicard.io/uploads/fbb72e1060675dc28fd8a6f02b0be9c4.jpg)

Hugo UILite portfolio theme is designed especially for designers and developers who need a good-looking portfolio website without much efforts. It includes all the components to showcase the skills and work.

### Free version includes

- Skills section
- Experience timeline
- Service section
- Contact Form
- Social links
- Good SEO

### Pro version also includes

- Blog
- Work/portfolio
- Disqus
- Documentation
- Support

### Useful Links

[Free Demo](https://demo.uicard.io/hugo-uilite-free/) | [Pro Demo](https://demo.uicard.io/hugo-uilite-portfolio-demo/) | [More Info](https://uicard.io/products/hugo-uilite-pro?utm_source=github)

### Contact via Formspree

- [Register](https://formspree.io/)
- [Create a Project and a Form](https://help.formspree.io/hc/en-us/articles/360053239754-Getting-started-with-projects)
- Add your **form endpoint** to `data/config.json`