## Response Class

```mermaid
classDiagram
    class ErrorResponse {
        -int statusCode
        -String error
        -String message
        -String path
        -LocalDateTime timestamp
        +toJSON(): String
    }

    class ValidationErrorResponse {
        -Map<String, String> fieldErrors
        +toJSON(): String
    }

    ErrorResponse <|-- ValidationErrorResponse
```