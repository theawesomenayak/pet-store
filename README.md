# Pet Store (AWS SAM)

A serverless REST API for managing pets, built with **Java 11**, **AWS SAM**, and **DynamoDB**.

## Endpoints

| Method | Path | Handler |
| --- | --- | --- |
| `PUT` | `/pets` | `com.petstore.App::handleRequest` |
| `GET` | `/pets` | `com.petstore.App::handleRequest` |

## Prerequisites

- Java 11+
- [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)
- Docker (for local API & DynamoDB)

## Local Development

1. Start local DynamoDB and initialize the table:
   ```bash
   docker-compose up -d
   ./setup_db.sh
   ```
2. Build and start the API locally with SAM:
   ```bash
   sam build
   sam local start-api
   ```

## License

This project is licensed under the [MIT License](LICENSE).