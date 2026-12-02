### 1. ¿Qué son las GitHub Actions?

GitHub Actions es una plataforma de automatización y CI/CD (integración continua y entrega/despliegue continuos) integrada directamente en GitHub. Permite automatizar tareas de desarrollo, como compilar código, ejecutar pruebas, analizar seguridad, empaquetar librerías o desplegar aplicaciones, cada vez que ocurre un evento en el repositorio (como un `push`, abrir un `pull request`, crear un `release`, lanzar una tarea programada o ejecutarla manualmente).

#### Cómo se guardan y qué contienen

- Dónde se guardan: Se definen mediante archivos en formato YAML (`.yml` o `.yaml`) dentro de la carpeta `.github/workflows/` en el repositorio. Al estar versionados en Git, los cambios en la automatización quedan registrados en el historial del proyecto.
- Qué contienen:
  - Workflows: El proceso automatizado completo definido en un archivo YAML; un repositorio puede tener varios.
  - Events: Lo que dispara el flujo, por ejemplo, `push`, `pull_request`, `issues`, `schedule`.
  - Jobs : Conjuntos de pasos que corren en una máquina o contenedor; por defecto corren en paralelo, salvo que se indiquen dependencias (`needs`) o matrices (`matrix`).
  - Steps: Tareas individuales secuenciales dentro de un job; pueden ejecutar comandos de consola (`run`) o reutilizar componentes (`uses`).
  - Actions: Piezas reutilizables propias, oficiales o del GitHub Marketplace que encapsulan tareas comunes como descargar el código o configurar un entorno.
  - Runners: Servidores o contenedores donde se ejecutan los jobs alojados por GitHub en Linux, Windows o macOS, o self-hosted en infraestructura propia.
  - Secrets, variables, caché y artifacts: Credenciales cifradas y variables de configuración, caché de dependencias entre ejecuciones y archivos generados como compilaciones o reportes de pruebas que se conservan o pasan entre jobs.

---

### 2. Otros sistemas que alojan código y sus herramientas de automatización

Además de GitHub, existen plataformas que alojan repositorios Git y ofrecen sus propias herramientas nativas de CI/CD y automatización:

- GitLab (SaaS o autoalojado): Usa GitLab CI/CD. Se configura principalmente con un archivo `.gitlab-ci.yml` en la raíz del proyecto o en otra ruta/proyecto si se especifica en los ajustes, organizado en stages y jobs ejecutados por GitLab Runners. También incluye Auto DevOps y CI/CD Components reutilizables.
- Bitbucket (de Atlassian): Usa Bitbucket Pipelines. Se define con un archivo `bitbucket-pipelines.yml` en la raíz del repositorio, donde cada paso corre en contenedores Docker y puede apoyarse en pipes (acciones preempaquetadas), variables/secretos, cachés, artifacts y despliegue vinculado a Jira.
- Azure DevOps (Azure Repos): Usa Azure Pipelines. Se define habitualmente con un archivo `azure-pipelines.yml` en la raíz del repositorio, estructurado en stages, jobs y steps/tasks sobre agentes alojados por Microsoft o propios, con variables, secretos, artifacts y seguimiento de pruebas/cobertura.
- Gitea (código abierto / autoalojado): Usa Gitea Actions, una herramienta compatible con la sintaxis de GitHub Actions (basada en el ecosistema act). Sus archivos YAML se guardan en `.gitea/workflows/` y puede leer `.github/workflows/` como respaldo al migrar repositorios, ejecutándose mediante `act_runner` con secretos, variables y artifacts.

---

### 3. Tabla comparativa de plataformas y herramientas CI/CD

| **Plataforma de alojamiento** | **Herramienta equivalente a GitHub Actions** | **Dónde se guarda la configuración**                                        | **Qué contiene y cómo funciona**                                                                                                                                                                  |
| :---------------------------- | :------------------------------------------- | :-------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| GitHub                        | GitHub Actions                               | Archivos `.yml`/`.yaml` en `.github/workflows/`                             | Workflows, events, jobs, steps, actions reutilizables, runners (GitHub o self-hosted), secrets, variables, caché y artifacts.                                                                     |
| GitLab                        | GitLab CI/CD                                 | `.gitlab-ci.yml` en la raíz del repo configurable a otra ruta o repo        | Stages y jobs con scripts y reglas (`rules`/`when`), imágenes Docker, GitLab Runners, include y CI/CD Components, variables/secretos, caché, artifacts y Auto DevOps.                             |
| Bitbucket                     | Bitbucket Pipelines                          | `bitbucket-pipelines.yml` en la raíz del repositorio                        | Pipelines (por rama, PR, default, etc.) divididos en steps (secuenciales o paralelos) sobre imágenes Docker, pipes reutilizables, variables/secretos, cachés, artifacts y entornos de despliegue. |
| Azure DevOps                  | Azure Pipelines                              | `azure-pipelines.yml` en la raíz del repo (ruta ajustable en configuración) | Triggers, pool/vmImage o matrices multiplataforma, stages, jobs y steps/tasks, variables/secretos, artifacts y reportes de pruebas/cobertura en agentes hospedados o propios.                     |
| Gitea                         | Gitea Actions                                | Archivos YAML en `.gitea/workflows/` con respaldo a `.github/workflows/`    | Sintaxis muy similar a GitHub Actions (workflows, events, jobs, steps, `uses`, matrices) ejecutada por `act_runner` (Docker o host), con secretos, variables y artifacts.                         |
