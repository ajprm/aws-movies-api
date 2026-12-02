# 🎬 Movies API on AWS

A REST API for a movie catalog, deployed on AWS with **API Gateway, EC2 + Docker, Amazon RDS (PostgreSQL) and AWS Lambda**. The focus is on configuring and integrating core AWS services by hand: networking, routing, containers and a serverless reporting function.

<p align="center">
  <img src="docs/architecture.png" width="70%"/>
</p>

---

## 🏗️ Architecture

| Layer | Service | What it does |
|---|---|---|
| Gateway | **Amazon API Gateway (HTTP)** | Single entry point: routes `ANY /{proxy+}` to the API on EC2 and `GET /report` to Lambda |
| Backend | **EC2 + Docker** | Node.js (Express) REST API, packaged with a multi-stage Dockerfile |
| Database | **Amazon RDS (PostgreSQL)** | Private instance inside the VPC with **no public access** |
| Serverless | **AWS Lambda** | Calls the API, computes catalog statistics (total movies, count by genre) and returns a JSON report |
| Deploy | Manual | `git pull` on EC2 → `docker build` → `docker run` |

## 🔌 Endpoints

| Method | Route | Description |
|---|---|---|
| `POST` | `/filmes` | Create a movie (`titulo`, `diretor`, `ano`, `genero`) |
| `GET` | `/filmes` | List all movies |
| `GET` | `/filmes/:id` | Get one movie |
| `PUT` | `/filmes/:id` | Update a movie |
| `DELETE` | `/filmes/:id` | Delete a movie |
| `GET` | `/report` | **Lambda**: catalog statistics |
| `GET` | `/health` | Health check |

Example `/report` response:

```json
{
  "totalFilmes": 12,
  "filmesPorGenero": { "Drama": 5, "Sci-Fi": 4, "Comedy": 3 },
  "dataGeracao": "2025-11-09T18:42:10.512Z"
}
```

## ✨ Highlights

- **Private database**: RDS has no public access and lives inside the VPC
- **Parameterized SQL queries** (`$1, $2…`) to prevent SQL injection
- **Configuration through environment variables**, with SSL toggled for RDS vs. local runs
- **Multi-stage Docker build** for a smaller production image (`node:18-alpine`)
- Table is **created automatically** on startup if it doesn't exist

## 🚀 Run locally

```bash
git clone https://github.com/ajprm/aws-movies-api.git
cd aws-movies-api/api
cp .env.example .env   # fill in your local Postgres credentials
```

**With Node.js**

```bash
npm install
npm start
```

**With Docker**

```bash
docker build -t movies-api .
docker run -d -p 3000:3000 --env-file .env movies-api
```

The API runs at `http://localhost:3000`.

## 📁 Structure

```
├── api/          # Express REST API + Dockerfile
├── lambda/       # Report function (Node.js + axios)
└── docs/         # Architecture diagram
```

## 🧰 Stack

Node.js · Express · PostgreSQL · Docker · AWS (API Gateway, EC2, RDS, Lambda, VPC)

---

Built for the Cloud Developing course at Universidade Presbiteriana Mackenzie (2025).
