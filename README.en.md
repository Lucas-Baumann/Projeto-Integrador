<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,60:512BD4,100:00BC8C&height=150&section=header&text=AvaliaAula%20%E2%80%A2%20JSchool&fontSize=38&fontColor=ffffff&fontAlignY=40&desc=Fullstack%20Course%20and%20Class%20Evaluation%20System&descSize=16&descAlignY=64" width="100%" alt="Projeto Integrador Banner" />
</div>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/🇧🇷_Português-Ler_em_Português-1f2937?style=for-the-badge" alt="Ler em Português" /></a>
  <a href="./README.en.md"><img src="https://img.shields.io/badge/🇺🇸_English-Active-512BD4?style=for-the-badge" alt="English (Active)" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET_6-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 6" />
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white" alt="jQuery" />
  <img src="https://img.shields.io/badge/Bulma-00D1B2?style=flat-square&logo=bulma&logoColor=white" alt="Bulma" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
</p>

---

## 📌 About the Project

**Projeto Integrador (AvaliaAula / JSchool)** is a **Fullstack** academic system for **rating classes and courses**. Students can submit 1-to-5 star ratings and comments for their subjects, while administrators can review, edit, delete, filter, and sort all evaluations through a web dashboard.

The repository brings together three layers:
1. **ASP.NET Core (.NET 6) REST API** powered by **Entity Framework Core** and **MySQL** (`Pomelo.EntityFrameworkCore.MySql`).
2. **Web Front-end** (`Views/`) featuring a student evaluation form and an admin dashboard (full CRUD, subject filtering, and rating sort).
3. **Flutter Mobile Prototype** (`Flutter/`) with a star-rating and comment UI.

---

## ✨ Features

### 📝 Student Evaluation Form (`Views/Formulariodecadastro.html`)
- Subject selector (*UX*, *Projeto Integrador*, *Análise de Projeto*, *DEV Mobile*)
- Interactive **1-to-5 star** rating control
- Comment field for class feedback
- Async submission via `AJAX` (`POST /Avaliacao/Enviar`)

### ⚙️ Admin Dashboard (`Views/Pagina ADM.html`)
- Complete table of submitted evaluations (rating, comment, and subject)
- **Full CRUD:** inspect details, update (`PUT`), and delete (`DELETE`) evaluations
- **Dynamic filtering** by subject
- **Sorting** by rating ascending, descending, or default order

### 📱 Mobile Prototype (`Flutter/`)
- **AvaliaAula** Flutter/Dart interface with interactive 5-star selection and comment input

---

## 🔌 API Endpoints

Default local base URL: `https://localhost:5001`

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/Avaliacao/Listar` | List all evaluations including related subject details |
| `GET` | `/Avaliacao/Visualizar?id={id}` | Retrieve a single evaluation by ID |
| `POST` | `/Avaliacao/Enviar` | Create a new evaluation (`avaliacao1`, `comentario`, `idDisciplina`) |
| `PUT` | `/Avaliacao/Alterar` | Update an existing evaluation |
| `DELETE` | `/Avaliacao/Excluir/{id}` | Delete an evaluation by ID |
| `GET` | `/Avaliacao/ListarDisciplina` | List distinct evaluated subject names |
| `GET` | `/Disciplina/ListarPorDisciplina?nome={nome}` | Filter evaluations by subject name |
| `GET` | `/Disciplina/Listar?order={c\|d\|padrao}` | List evaluations sorted by rating (`c` = ascending, `d` = descending) |

---

## 🗄️ Database Schema (`bd.sql`)

The [`bd.sql`](./bd.sql) script initializes the **`Jschool`** MySQL database with two related tables:

- **`disciplina`**: `id`, `nome`, `professor` *(pre-seeded with 4 subjects)*
- **`avaliacao`**: `id`, `comentario`, `avaliacao` (1–5), `idDisciplina` *(FK → `disciplina.id`)*

---

## 📂 Project Structure

```text
Projeto-Integrador/
├── bd.sql                              # MySQL schema & seed script (Jschool)
├── Program.cs                          # ASP.NET Core API, EF Core, and CORS setup
├── ProjetoIntegrador.csproj            # .NET 6 & Pomelo MySQL dependencies
├── appsettings.json                    # Database connection string
├── Controllers/
│   ├── AvaliacaoController.cs          # Evaluation CRUD endpoints
│   └── DisciplinaControler.cs          # Subject filtering & rating sort endpoints
├── Models/
│   ├── Avaliacao.cs                    # Evaluation entity
│   ├── Disciplina.cs                   # Subject entity
│   └── BDContexto.cs                   # Entity Framework Core DbContext
├── Views/
│   ├── Formulariodecadastro.html       # Student evaluation form (Bulma + jQuery)
│   ├── Pagina ADM.html                 # Admin dashboard (Bootstrap 4 + jQuery)
│   └── scripts/
│       ├── java.js                     # Student form AJAX integration
│       └── PaginaADM.js                # Admin dashboard AJAX integration
└── Flutter/
    ├── pubspec.yaml                    # Flutter dependencies
    └── lib/
        ├── main.dart                   # AvaliaAula screen (star rating + comment)
        └── conn.dart                   # MySQL connection prototype
```

---

## 🚀 Getting Started

### 1. Database (MySQL)
1. Create the `Jschool` database and run [`bd.sql`](./bd.sql).
2. Set your `DefaultConnection` connection string in `appsettings.json`.

### 2. Back-end API (ASP.NET Core .NET 6)
```bash
# Restore dependencies and run the API
dotnet restore
dotnet run
```
The API runs at `https://localhost:5001` (with CORS enabled for local development).

### 3. Web Front-end
With the API running, open in your browser:
- `Views/Formulariodecadastro.html` — student evaluation form
- `Views/Pagina ADM.html` — admin dashboard

### 4. Mobile Prototype (Flutter — optional)
```bash
cd Flutter
flutter pub get
flutter run
```

---

## 📚 What I Learned

This academic project served as a hands-on lab to integrate multiple layers of a full-stack system:

- **Building a REST API with C# / ASP.NET Core (.NET 6):** designing controllers, HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`), and CORS policies.
- **ORM & Relational Database Design:** modeling foreign-key relationships (`disciplina` → `avaliacao`) in **MySQL** and querying with **Entity Framework Core + Pomelo** (`Include`, `Where`, `OrderBy`, `Distinct`).
- **Front-end API Consumption:** async **jQuery AJAX** calls, dynamic table rendering, live filtering, and sorting.
- **Mobile Prototyping with Flutter:** building interactive forms, stateful star-rating widgets (`StatefulWidget`), and Dart basics.

---

## 👨‍💻 Author

Built by **[Lucas Baumann](https://github.com/Lucas-Baumann)** · [LinkedIn](https://www.linkedin.com/in/lucas-baumann1/)
