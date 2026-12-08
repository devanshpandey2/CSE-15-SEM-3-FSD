# Student API (Express + MongoDB)

## Setup
```bash
npm install
cp .env.example .env     # edit MONGO_URI if needed
npm start                # or: npm run dev
```

## Endpoints
| Method | Route            | Description          |
|--------|------------------|----------------------|
| POST   | /students        | Add a new student    |
| GET    | /students        | Get all students     |
| PUT    | /students/:id    | Update student by ID |
| DELETE | /students/:id    | Delete student by ID |

## Examples
```bash
curl -X POST http://localhost:3000/students -H "Content-Type: application/json" \
  -d '{"name":"Aarav Sharma","email":"aarav@example.com","age":20,"course":"CSE"}'

curl http://localhost:3000/students

curl -X PUT http://localhost:3000/students/<id> -H "Content-Type: application/json" \
  -d '{"course":"IT"}'

curl -X DELETE http://localhost:3000/students/<id>
```
