In the development setup permissions of the database persistence folder (pgsql-01) are synchronized with the invoking user, so that it should be visible and accessible from within the IDE.

Services that are desired to be started can be enabled/configured in `./config/gradle/docker-compose.gradle`. Just make sure to set it back to the previously set configuration before doing your next commit.

Logs of all running services can be found at `./build/logs/`