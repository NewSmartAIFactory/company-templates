# API Specification

## Metadata

- API:
- Version:
- Owner:
- Status:

## Endpoint

```text
METHOD /api/resource
```

## Request

### Headers

| Name | Required | Description |
| --- | --- | --- |
| Authorization | Yes | Bearer token |

### Body

```json
{
  "example": "value"
}
```

## Response

### 200 OK

```json
{
  "id": "..."
}
```

## Errors

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | validation_error | Invalid request |

## Security

- 