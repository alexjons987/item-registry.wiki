**NOTE:** This project was developed and tested using **OpenJDK 21 (tested with Microsoft OpenJDK 21.0.9)**

# Locally
### Requirements
* An IDE supporting Java 21
* A local MySQL Server 8.0

### Steps
1. Clone the repository
2. Create `application-dev.properties` (see `application-dev.properties.example` for reference)
3. Set values of necessary environment variables (see list below)
4. Run the application from `se.alexjons987.item_registry.ItemRegistryApplication`

### List of necessary environment variables
Environment variables must be configured in your OS shell or IDE run configuration.
* `DB_NAME`
* `DB_USERNAME`
* `DB_PASSWORD`
* `SECRET` (necessary for JWT)
* `SPRING_PROFILES_ACTIVE=dev`

# Docker
1. Clone the repository
2. Create a `.env` file (see `.env.example` for reference)
3. Run `mvn clean package` in the `item-registry` directory
4. Start with:
```bash
docker compose up --build
```
NOTE: The `--build` flag is required the first time and whenever application code or the Dockerfile changes.