The application can be started in development-mode by _bootRun_, which automatically starts all necessary services without any further interaction. All dev-features and helper-functions are available while running in dev-mode.
  
Here Propay runs on 8888 and PostgreSQL on 5432. The folder structure is generated automatically and the app will be started first once PostgreSQL is ready. Theruns on 8080 as usual.

As demanded in the main-task, the application can be started in production-mode by doing docker-compose up. Here the application functions detached from IDE or any helper functions.
