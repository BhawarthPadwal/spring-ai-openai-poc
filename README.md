# spring-ai-openai-sample

A small Spring Boot sample application demonstrating Spring AI with the OpenAI model.

## Summary

This project is a minimal Spring Boot application (Java 21) that uses Spring AI's OpenAI model integration.

Key points:
- Runs on port 8081 by default (see `src/main/resources/application.properties`).
- Uses the `spring-ai` starter configured to talk to OpenAI (model: gpt-4 by default).

## Requirements

- Java 21 (as configured in `pom.xml`)
- Maven (the project includes the Maven wrapper; you can use `mvnw` / `mvnw.cmd`)
- An OpenAI API key

## Configuration

Set your OpenAI API key in an environment variable named `OPENAI_API_KEY`. Example (PowerShell):

```powershell
$env:OPENAI_API_KEY = "sk-..."        # current PowerShell session only
# or to persist across sessions (Windows):
setx OPENAI_API_KEY "sk-..."
```

The application reads configuration from `src/main/resources/application.properties`. Important entries:

- `spring.ai.openai.api-key` — read from `${OPENAI_API_KEY}` environment variable
- `spring.ai.openai.chat.options.model` — configured model (default: `gpt-4`)
- `server.port` — HTTP port (default: `8081`)

Be mindful of API usage and costs when using `gpt-4`.

## Build and run

Build the project (Windows PowerShell):

```powershell
.
# From the repository root (where mvnw.cmd exists)
./mvnw.cmd clean package
```

Run with the Maven Spring Boot plugin:

```powershell
./mvnw.cmd spring-boot:run
```

Or run the packaged jar:

```powershell
java -jar target/first-project-0.0.1-SNAPSHOT.jar
```

When running, the application will listen on http://localhost:8081/ (unless you changed `server.port`).

## Tests

Run unit tests with:

```powershell
./mvnw.cmd test
```

## Notes

- This repository contains example controller(s) in `src/main/java/com/spring/ai/firstproject/controllers`.
- The project uses Lombok; ensure your IDE has Lombok support enabled for proper compilation and editing experience.

## License

This project does not include a license file. Add one if you intend to publish or reuse the code.

