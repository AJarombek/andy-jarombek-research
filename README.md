# andy-jarombek-research

![Maintained Label](https://img.shields.io/badge/Maintained-No-red?style=for-the-badge)
![Deprecated Label](https://img.shields.io/badge/Deprecated-Yes-lightgray?style=for-the-badge)
![Archived Label](https://img.shields.io/badge/Archived-Yes-lightgray?style=for-the-badge)

### Overview

Monorepo for engineering research written by Andy Jarombek.  This repository will eventually replace existing 
research repositories, such as [assembly-programming](https://github.com/AJarombek/assembly-programming/) and 
[devops-prototypes](https://github.com/AJarombek/devops-prototypes/).  Fully tested code samples
from those repositories will be migrated here, and the old repositories will be archived.

Hopefully, this approach will make it easier to find and reference research code samples.  It will also make it easier 
to keep research code samples up to date with the latest technologies.

### Commands

**MacOS Setup**

```bash
# Linter for GitHub Actions
brew install actionlint

# Install the act CLI
brew install act
```

**Run GitHub Actions Locally**

```bash
# Run a specific GitHub Actions workflow
act -W '.github/workflows/go-tests.yml'

# Run a specific GitHub Actions workflow, with verbose output
act -W '.github/workflows/vue.yml' -v

# Run a specific GitHub Actions workflow, detecting the event type automatically
act -W '.github/workflows/vue.yml' --detect-event

# Run a specific GitHub Actions workflow and a specific job, detecting the event type automatically 
act -W '.github/workflows/vue.yml' -j vue_e2e_tests --detect-event
```

### Files

| Filename           | Description                                     |
|--------------------|-------------------------------------------------|
| `.github`          | GitHub Actions for CI/CD pipelines.             |
| `ai`               | Artificial intelligence and prompt engineering. |
| `airflow`          | Airflow DAGs.                                   |
| `assembly`         | Various dialects of assembly language.          |
| `aws`              | AWS cloud infrastructure.                       |
| `c`                | C programming.                                  |
| `cpp`              | C++ programming.                                |
| `data-analytics`   | Data Analytics engineering.                     |
| `databricks`       | Databricks platform programming with Spark.     |
| `fortran`          | Fortran programming.                            |
| `go`               | Go programming.                                 |
| `grpc`             | gRPC service and client/server applications.    |
| `htmx`             | HTMX front-end applications.                    |
| `javascript`       | JavaScript programming.                         |
| `jenkins`          | Jenkins CI/CD platform setup.                   |
| `linux`            | Linux system programming.                       |
| `llvm`             | LLVM IR programming.                            |
| `machine-learning` | Machine learning engineering.                   |
| `mojo`             | Mojo programming.                               |
| `python`           | Python programming.                             |
| `r`                | R programming.                                  |
| `react`            | React.js front-end applications.                |
| `splunk`           | Splunk enterprise queries and dashboards.       |
| `vue`              | Vue.js front-end applications.                  |
| `Makefile`         | Make build commands for the entire repository.  |

### Version History

**[v0.0.15](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.15) - gRPC Running Client/Server**

> Release Date: April 5th, 2024

* Basic gRPC client/server application with running data.
  * gRPC service in Python & Protobuf.
  * gRPC server in Python.
  * gRPC client in Python.
* GitHub Actions for gRPC client/server application.
* CODEOWNERS and pull request template for the repository.

**[v0.0.14](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.14) - Vue.js Language Poll App**

> Release Date: January 26th, 2024

* Vue.js application "AJ Top 25 Poll" with GitHub Actions support

**[v0.0.13](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.13) - AI Prompt Engineering Basics**

> Release Date: January 11th, 2024

* AI Prompt engineering "French Chatbot" application that uses OpenAI and LangChain.

**[v0.0.12](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.12) - Mojo Basics, Jenkins & React 16.3 Infrastructure**

> Release Date: December 23rd, 2023

* Mojo programming basics
* Jenkins Kubernetes infrastructure
* React 16.3 Application infrastructure

**[v0.0.11](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.11) - DevOps & SQLite Programs**

> Release Date: December 7th, 2023

* Port over DevOps programs from the [devops-prototypes](https://github.com/AJarombek/devops-prototypes/) 
repository and SQLite API programs from the [go-python-sqlite-api-example](https://github.com/AJarombek/go-python-sqlite-api-example/) 
repository.
* Refactor Python Lint & Format GitHub Actions
* GitHub Action to Commit Formatting Changes

**[v0.0.10](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.10) - Linux System Programs**

> Release Date: November 27th, 2023

* Port over Linux System programs from the [system-programming-prototypes](https://github.com/AJarombek/system-programming-prototypes/) 
repository.

**[v0.0.9](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.9) - Data Analytics & Machine Learning**

> Release Date: November 26th, 2023

* Port over Machine Learning programs from the [machine-learning-programs](https://github.com/AJarombek/machine-learning-programs/) 
repository and Data Analytics programs from the [data-analytics-prototypes](https://github.com/AJarombek/data-analytics-prototypes/) 
repository.

**[v0.0.8](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.8) - Databricks & Apollo Programs**

> Release Date: November 26th, 2023

* Port over Databricks programs from the [databricks-spark-programs](https://github.com/AJarombek/databricks-spark-programs/) 
repository and an Apollo app from the [apollo-client-server-prototype](https://github.com/AJarombek/apollo-client-server-prototype/) 
repository.

**[v0.0.7](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.7) - Front-End Programs**

> Release Date: November 26th, 2023

* Port over Front-End programs from the [front-end-prototypes](https://github.com/AJarombek/front-end-prototypes/) 
repository.

**[v0.0.6](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.6) - C & C++ Programs**

> Release Date: November 25th, 2023

* Port over C & C++ programs from the [cpp-c-programming](https://github.com/AJarombek/cpp-c-programming/) 
repository.

**[v0.0.5](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.5) - Go Programs**

> Release Date: November 24th, 2023

* Port over Go programs from the [go-programming](https://github.com/AJarombek/go-programming/) 
repository.

**[v0.0.4](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.4) - GraphQL React Prototype**

> Release Date: November 22nd, 2023

* Port over **GraphQL React Prototype** from the [graphql-react-prototype](https://github.com/AJarombek/graphql-react-prototype/) 
repository.

**[v0.0.3](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.3) - React Webpack Seed**

> Release Date: November 22nd, 2023

* Port over the **React Webpack Seed** application from the 
[react-webpack-seed](https://github.com/AJarombek/react-webpack-seed/) repository.

**[v0.0.2](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.2) - Python Programs**

> Release Date: November 22nd, 2023

* Port over Python programs from the [python-programming](https://github.com/AJarombek/python-programming/) 
repository.

**[v0.0.1](https://github.com/AJarombek/andy-jarombek-research/tree/v0.0.1) - Assembly x86/NASM Programs**

> Release Date: November 21st, 2023

* Port over assembly programs from the [assembly-programming](https://github.com/AJarombek/assembly-programming/) 
repository.