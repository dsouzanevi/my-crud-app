# Patient Registration CRUD API

A simple Spring Boot REST API for registering patients.

## Fields

- `id` - generated patient ID
- `fullName` - patient name
- `dateOfBirth` - date in `YYYY-MM-DD` format
- `gender` - patient gender
- `phoneNumber` - contact number
- `email` - optional email address

## Run

```bash
mvn spring-boot:run
```

The API runs on `http://localhost:8080`.

## Endpoints

| Method | URL | Description |
| --- | --- | --- |
| `GET` | `/api/patients` | List all patients |
| `GET` | `/api/patients/{id}` | Get one patient |
| `POST` | `/api/patients` | Create a patient |
| `PUT` | `/api/patients/{id}` | Update a patient |
| `DELETE` | `/api/patients/{id}` | Delete a patient |

## Example create request

```bash
curl -X POST http://localhost:8080/api/patients \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Asha Kumar",
    "dateOfBirth": "1992-04-18",
    "gender": "Female",
    "phoneNumber": "+91 9876543210",
    "email": "asha.kumar@example.com"
  }'
```

## H2 Console

Open `http://localhost:8080/h2-console` and use:

- JDBC URL: `jdbc:h2:mem:patientdb`
- User Name: `sa`
- Password: leave blank

