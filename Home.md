# Building the Web Application

I chose to choose the Flask microframework because it is a simpler framework and requires a smaller set of dependencies and libraries to work with the http environment for request and response.

Flask uses the MTV (Model Template View) standard and with that, our application will follow the conventions recommended by Flask.

Here is a base application structure with its most important directories and files:

```bash
.
├── run.py
├── setvariables.sh
├── msr
│   ├── __init__.py
│   ├── routes.py
│   ├── forms.py
│   ├── dao.py
│   ├── handler_threads.py
│   ├── handler_files.py
│   ├── msr.db
│   ├── static
│   │   ├── img
│   │   │   └── repository.png
│   │   ├── jsonview.bundle.css
│   │   ├── jsonview.bundle.js
│   │   ├── repositories
│   │   │   ├── user 1
│   │   │   │   ├── ...
│   │   │   └── user n
│   │   └── uploads
│   └── templates
│       ├── base.html
│       ├── home.html
│       ├── authenticate
│       │   ├── register.html
│       │   └── login.html
│       ├── user
│       │   ├── profile.html
│       │   └── msr.html (dashboard.html)
│       ├── repository
│       │   ├── criar.html
│       │   ├── repository.html
│       │   └── analisado.html 
│	├── ...
├── docs
│   ├── diagrams
│   │   ├── out
│   │   │       └── ...
│   │   └── src
│   │       ├── ...
│   └── ui
│       ├── ...
└── ...
```

Below is the figure that represents the packages and relationships of the main application classes and components

![Diagrama de Classes e Pacotes](https://github.com/myplayareas/ppc/blob/main/out/docs/architecture_overview/Class%20Diagram%20RepositoryAnalysis.png)

Each application user can register one or several git repositories to be registered and analyzed. The application has a shared queue that receives all git repositories from all users of the application. As soon as the repository(s) are queued they are also saved in the data base with the registered status. Below is the figure that represents the flow of registration of git repositories by their users.

![Diagrama de Sequência do fluxo de cadastro de repositório(s)](https://github.com/myplayareas/ppc/blob/main/out/docs/sequence%20cadastrar%20repositorio/sequence%20cadastrar%20repositorio.png)

The application implements a consumer that analyzes the shared repository queue. If you have at least one repository queued, the consumer process removes the repository from the queue and performs cloning actions, analyzing commits and updating the status of the repository in the database as analyzed. There is also an auxiliary queue that stores the details of the analysis of each repository, so that a JSON file is then generated and saved in the file system. Below is the figure that represents the queue's repository consumption flow.

![Diagrama de Sequência do fluxo de análise de repositório(s](https://github.com/myplayareas/ppc/blob/main/out/docs/sequence%20analisar%20repositorio/sequence%20analisar%20repositorio.png)

Architecture documentation is available on [Docs](https://github.com/myplayareas/ppc/tree/main/docs/architecture)