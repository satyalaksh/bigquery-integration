# Employee Management API using MuleSoft & Google BigQuery

## 📖 Overview

This project is a RESTful Employee Management API built using **MuleSoft 4** with **Google BigQuery** as the backend database.

The application provides CRUD (Create, Read, Update, Delete) operations for employee records stored in BigQuery.

---

## 🚀 Technologies Used

* MuleSoft 4
* DataWeave 2.0
* Google BigQuery Connector
* HTTP Listener
* Maven

---

## 📌 API Endpoints

| Operation          | Method | Endpoint                               |
| ------------------ | ------ | -------------------------------------- |
| Get All Employees  | GET    | `http://localhost:8081/employees`      |
| Get Employee By ID | GET    | `http://localhost:8081/employees/{id}` |
| Create Employee    | POST   | `http://localhost:8081/employees`      |
| Update Employee    | PUT    | `http://localhost:8081/employees/{id}` |
| Delete Employee    | DELETE | `http://localhost:8081/employees/{id}` |

---

## 📥 Request Examples

### Get All Employees

```http
GET http://localhost:8081/employees
```

### Get Employee By ID

```http
GET http://localhost:8081/employees/1
```

### Create Employee

```http
POST http://localhost:8081/employees
```

Request Body

```json
{
  "id": "9",
  "name": "John Doe",
  "department": "IT",
  "salary": "90000",
  "city": "Hyderabad"
}
```

### Update Employee

```http
PUT http://localhost:8081/employees/9
```

Request Body

```json
{
  "name": "John Updated",
  "department": "IT",
  "salary": "95000",
  "city": "Pune"
}
```

### Delete Employee

```http
DELETE http://localhost:8081/employees/9
```

---

## 🗂️ BigQuery Table Schema

| Column     | Type   |
| ---------- | ------ |
| id         | STRING |
| name       | STRING |
| department | STRING |
| salary     | STRING |
| city       | STRING |

---

## ⚙️ Configuration

Update `src/main/resources/application.yaml` with your own Google BigQuery credentials before running the application.

```yaml
bigquery:
  projectId: "<YOUR_PROJECT_ID>"
  clientId: "<YOUR_CLIENT_ID>"
  clientSecret: "<YOUR_CLIENT_SECRET>"
  refreshToken: "<YOUR_REFRESH_TOKEN>"

http:
  port: "8081"
```

> **Note:** This repository does **not** include real credentials. Use your own Google Cloud OAuth credentials to connect to BigQuery.

---

## ▶️ Running the Application

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Open the project in **Anypoint Studio**.

3. Update the `application.yaml` file with your Google Cloud credentials.

4. Run the Mule application.

5. Test the APIs using Postman or any REST client.

---

## 📁 Project Structure

```text
employee-management-api/
├── src/
│   ├── main/
│   │   ├── mule/
│   │   ├── resources/
│   │   │   ├── application.yaml
│   │   │   └── log4j2.xml
│   └── test/
├── pom.xml
├── README.md
└── .gitignore
```

---

## ⚠️ Important Notes

* Do not commit real credentials or secrets to GitHub.
* Replace the placeholder values in `application.yaml` with your own Google Cloud OAuth credentials.
* Ensure your Google Cloud project has the BigQuery API enabled.
* The authenticated user/service must have the required permissions on the BigQuery dataset and table.

---

## 👨‍💻 Author

**Satyalaksh Jawade**

MuleSoft Developer | Google BigQuery Integration | REST API Development
