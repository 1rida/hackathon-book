# Environment Variable Management Strategy for Local-First AI Applications

This document outlines a strategy for managing environment variables in a local-first AI application, encompassing a desktop frontend (Docusaurus) and a local backend (LLM, vector DB, Python logic), packaged with Docker and distributed via platforms like Railway/Render. The strategy emphasizes secure and efficient configuration while adhering to local-first and cloud-free principles.

## 1. Types of Environment Variables

Environment variables for this architecture can be categorized as follows:

*   **Application Configuration:**
    *   `APP_NAME`: Name of the application.
    *   `LOG_LEVEL`: Logging verbosity (e.g., `INFO`, `DEBUG`).
    *   `DEFAULT_MODEL`: Default LLM to load.
    *   `VECTOR_DB_PATH`: Local path to the vector database files.
    *   `DATA_STORAGE_PATH`: Local path for application data.
*   **Asset URLs/Paths:**
    *   `LLM_MODEL_PATH`: Local path or URL to download LLM models.
    *   `EMBEDDING_MODEL_PATH`: Local path or URL to download embedding models.
    *   `UPDATE_SERVICE_URL`: URL for checking and downloading application updates (if applicable).
*   **Feature Flags:**
    *   `ENABLE_DEBUG_FEATURES`: Boolean to enable/disable experimental features.
    *   `SHOW_BETA_WARNING`: Boolean to display beta warnings to users.
*   **Internal API Keys (for Update Service/Telemetry - if applicable):**
    *   `UPDATE_API_KEY`: API key for a secure update service. (Strictly for services internal to the application's distribution, not for external cloud services).
    *   `TELEMETRY_KEY`: Key for anonymous usage telemetry (if implemented and opt-in).

## 2. Frontend Usage (Docusaurus)

For a Docusaurus frontend, environment variables can be handled at build-time.

*   **Build-Time Environment Variables:**
    *   Docusaurus, being a static site generator, processes variables during the build phase.
    *   Variables prefixed with `DANGEROUSLY_SET_INNER_HTML` (or configured via webpack) can be injected into the build.
    *   **Access:** In Docusaurus configuration or React components, these can be accessed via `process.env.YOUR_VARIABLE_NAME`.
    *   **Mechanism:** When building the Docusaurus application (e.g., `npm run build`), the environment variables present in the shell where the build command is run will be embedded into the static assets.
    *   **Example:** `DANGEROUSLY_SET_INNER_HTML_APP_NAME="My AI App" npm run build`
    *   **Security:** Avoid passing sensitive information directly to the frontend, as it will be publicly accessible in the client-side JavaScript bundle. Frontend variables should primarily be for configuration that is not secret.

## 3. Backend Usage (Dockerized)

The local backend, being Dockerized, offers robust environment variable management.

*   **During Container Startup:**
    *   **Docker Run:** Environment variables can be passed directly using the `-e` or `--env` flag during `docker run`.
        *   Example: `docker run -e LOG_LEVEL=DEBUG -e VECTOR_DB_PATH=/app/data/vectordb my-ai-backend`
    *   **Docker Compose:** For multi-service applications, `docker-compose.yml` can define variables using the `environment` key or reference an `.env` file for the compose project.
        *   Example (`docker-compose.yml`):
            ```yaml
            services:
              backend:
                image: my-ai-backend
                environment:
                  - LOG_LEVEL=INFO
                  - VECTOR_DB_PATH=/app/data/vectordb
            ```
*   **`.env` Files within the Container (for local dev/default fallback):**
    *   A `.env` file can be included within the Docker image for default or fallback values. This is generally discouraged for production deployments on platforms like Railway/Render, where platform-specific secret management should be used.
    *   During local development, a `.env` file can be used with tools like `python-dotenv` to load variables into the Python application.
    *   **Mechanism:** The Dockerfile can `COPY` a `.env.template` or similar file into the image. The Python application code would then load these using `dotenv.load_dotenv()`.
    *   **Precedence:** Variables passed via `docker run -e` or `docker-compose.yml` will override values in an `.env` file inside the container.

## 4. Security Best Practices

Secure handling of environment variables is paramount.

*   **Avoid Hardcoding:** Never hardcode any configuration, especially sensitive data, directly into the codebase.
*   **`.env` for Local Development:** Use `.env` files for local development to manage non-sensitive application configurations and paths. Crucially, `.env` files **must** be added to `.gitignore` to prevent accidental commits.
*   **Secure Secrets Management for Distribution:**
    *   **For Platforms (Railway/Render):** Utilize the platform's native secrets management features. These platforms provide secure interfaces to define environment variables that are injected into containers at runtime, without exposing them in repositories.
    *   **For Desktop Distribution:**
        *   **Bundling (Installer):** During the application packaging (e.g., using PyInstaller, Electron builder), configuration files can be generated or updated based on build-time variables.
        *   **Runtime Configuration:** The application could read non-sensitive configuration from a user-editable configuration file (e.g., `config.ini`, `settings.json`) that resides outside the application bundle.
        *   **No Sensitive Data:** For a purely local-first, cloud-free application, there should be minimal to no "sensitive" API keys in the traditional sense, as there are no external cloud services to authenticate with. Any internal API keys (e.g., for an update service) must be handled with extreme care, potentially encrypted or fetched securely during installation from a trusted source, if not directly embedded in a hardened executable.
*   **Least Privilege:** Only expose the necessary environment variables to each component (frontend/backend).
*   **Validation:** Implement input validation for all environment variables within the application logic to prevent misconfigurations or injection vulnerabilities.

## 5. Local-First Context

The environment variable strategy is specifically tailored to reinforce local-first and cloud-free principles.

*   **Configuration over Cloud Integration:** Environment variables primarily configure the *distributed application itself* (local paths, feature toggles, default models), rather than connecting to external cloud services.
*   **Portable Configuration:** The goal is to make the application portable and self-contained. Environment variables allow users or distributors to easily adjust local settings (e.g., where LLM models are stored, logging levels) without modifying code or recompiling.
*   **Cloud-Free by Design:** The absence of API keys for major cloud providers (AWS, GCP, Azure, OpenAI, etc.) in the core application's environment variables is a direct reflection of its cloud-free nature. Any "API keys" mentioned are strictly for internal services like application update mechanisms, which themselves should be designed with minimal external dependencies.
*   **Offline Functionality:** By configuring local paths for models and databases, environment variables enable the application to function entirely offline, a core tenet of local-first design.

This strategy ensures that the application remains configurable, secure, and true to its local-first, cloud-free ethos, whether running in development, packaged for desktop distribution, or deployed on a platform like Railway/Render for demonstration or specific use cases.
