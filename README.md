<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,60:512BD4,100:00BC8C&height=150&section=header&text=AvaliaAula%20%E2%80%A2%20JSchool&fontSize=38&fontColor=ffffff&fontAlignY=40&desc=Sistema%20Fullstack%20de%20Avalia%C3%A7%C3%A3o%20de%20Disciplinas&descSize=16&descAlignY=64" width="100%" alt="Projeto Integrador Banner" />
</div>

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/🇧🇷_Português-Ativo-512BD4?style=for-the-badge" alt="Português (Ativo)" /></a>
  <a href="./README.en.md"><img src="https://img.shields.io/badge/🇺🇸_English-Read_in_English-1f2937?style=for-the-badge" alt="Read in English" /></a>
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

## 📌 Sobre o Projeto

O **Projeto Integrador (AvaliaAula / JSchool)** é um sistema acadêmico **Fullstack** para **avaliação de aulas e disciplinas**. Ele permite que estudantes avaliem suas disciplinas com notas de 1 a 5 estrelas e comentários, enquanto administradores gerenciam, filtram e ordenam os feedbacks recebidos em um painel web.

O repositório reúne três frentes integradas:
1. **API REST em ASP.NET Core (.NET 6)** com **Entity Framework Core** e **MySQL** (`Pomelo.EntityFrameworkCore.MySql`).
2. **Front-end Web** (`Views/`) com formulário de avaliação para alunos e painel administrativo completo (CRUD, filtro por disciplina e ordenação por nota).
3. **Protótipo Mobile em Flutter** (`Flutter/`) com tela de avaliação por estrelas e comentário.

---

## ✨ Funcionalidades

### 📝 Formulário do Aluno (`Views/Formulariodecadastro.html`)
- Seleção da disciplina (*UX*, *Projeto Integrador*, *Análise de Projeto*, *DEV Mobile*)
- Avaliação interativa de **1 a 5 estrelas**
- Campo de comentário sobre a aula
- Envio assíncrono via `AJAX` para a API (`POST /Avaliacao/Enviar`)

### ⚙️ Painel Administrativo (`Views/Pagina ADM.html`)
- Listagem completa das avaliações registradas (nota, comentário e disciplina)
- **CRUD completo:** visualizar detalhes, editar (`PUT`) e excluir (`DELETE`) avaliações
- **Filtro dinâmico** por disciplina
- **Ordenação** das avaliações por nota crescente, decrescente ou padrão

### 📱 Protótipo Mobile (`Flutter/`)
- Interface **AvaliaAula** em Flutter/Dart com seletor interativo de 1 a 5 estrelas e campo de comentário

---

## 🔌 Endpoints da API

Base URL padrão em desenvolvimento: `https://localhost:5001`

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/Avaliacao/Listar` | Lista todas as avaliações com dados da disciplina relacionada |
| `GET` | `/Avaliacao/Visualizar?id={id}` | Retorna uma avaliação específica pelo ID |
| `POST` | `/Avaliacao/Enviar` | Cadastra uma nova avaliação (`avaliacao1`, `comentario`, `idDisciplina`) |
| `PUT` | `/Avaliacao/Alterar` | Atualiza uma avaliação existente |
| `DELETE` | `/Avaliacao/Excluir/{id}` | Remove uma avaliação pelo ID |
| `GET` | `/Avaliacao/ListarDisciplina` | Lista os nomes distintos das disciplinas avaliadas |
| `GET` | `/Disciplina/ListarPorDisciplina?nome={nome}` | Filtra avaliações pelo nome da disciplina |
| `GET` | `/Disciplina/Listar?order={c\|d\|padrao}` | Lista avaliações ordenadas por nota (`c` = crescente, `d` = decrescente) |

---

## 🗄️ Banco de Dados (`bd.sql`)

O script `bd.sql` cria o schema **`Jschool`** com duas tabelas relacionadas:

- **`disciplina`**: `id`, `nome`, `professor` *(já populada com 4 disciplinas iniciais)*
- **`avaliacao`**: `id`, `comentario`, `avaliacao` (1–5), `idDisciplina` *(FK → `disciplina.id`)*

---

## 📂 Estrutura do Projeto

```text
Projeto-Integrador/
├── bd.sql                              # Script de criação e seed do banco MySQL (Jschool)
├── Program.cs                          # Configuração da API ASP.NET Core, EF Core e CORS
├── ProjetoIntegrador.csproj            # Dependências .NET 6 e Pomelo MySQL
├── appsettings.json                    # String de conexão com o banco de dados
├── Controllers/
│   ├── AvaliacaoController.cs          # Endpoints CRUD de avaliações
│   └── DisciplinaControler.cs          # Endpoints de filtro e ordenação por disciplina/nota
├── Models/
│   ├── Avaliacao.cs                    # Entidade Avaliação
│   ├── Disciplina.cs                   # Entidade Disciplina
│   └── BDContexto.cs                   # DbContext do Entity Framework Core
├── Views/
│   ├── Formulariodecadastro.html       # Formulário web de avaliação (Bulma + jQuery)
│   ├── Pagina ADM.html                 # Painel administrativo (Bootstrap 4 + jQuery)
│   └── scripts/
│       ├── java.js                     # Integração AJAX do formulário
│       └── PaginaADM.js                # Integração AJAX do painel ADM
└── Flutter/
    ├── pubspec.yaml                    # Dependências do app Flutter
    └── lib/
        ├── main.dart                   # Tela AvaliaAula (estrelas + comentário)
        └── conn.dart                   # Protótipo de conexão MySQL
```

---

## 🚀 Como Rodar Localmente

### 1. Banco de Dados (MySQL)
1. Crie o banco `Jschool` e execute o script [`bd.sql`](./bd.sql).
2. Configure sua string de conexão `DefaultConnection` em `appsettings.json`.

### 2. Back-end (ASP.NET Core .NET 6)
```bash
# Restaurar pacotes e iniciar a API
dotnet restore
dotnet run
```
A API ficará disponível em `https://localhost:5001` (CORS liberado para testes locais).

### 3. Front-end Web
Com a API rodando, abra no navegador:
- `Views/Formulariodecadastro.html` — formulário de avaliação do aluno
- `Views/Pagina ADM.html` — painel administrativo

### 4. Protótipo Mobile (Flutter — opcional)
```bash
cd Flutter
flutter pub get
flutter run
```

---

## 📚 O que foi Aprendido

Este projeto acadêmico serviu como laboratório prático para integrar múltiplas camadas de um sistema real:

- **Construção de API REST em C# / ASP.NET Core (.NET 6):** criação de controllers, rotas HTTP (`GET`, `POST`, `PUT`, `DELETE`) e configuração de CORS.
- **ORM e Banco Relacional:** modelagem de tabelas com chave estrangeira (`disciplina` → `avaliacao`) em **MySQL** e consultas relacionais (`Include`, `Where`, `OrderBy`, `Distinct`) usando **Entity Framework Core + Pomelo**.
- **Consumo de API no Front-end:** integração assíncrona via **jQuery AJAX**, renderização dinâmica de tabelas, filtros e ordenação em tempo real.
- **Primeiros passos em Mobile com Flutter:** criação de formulários, estado interativo (`StatefulWidget`) e avaliação por estrelas em Dart.

---

## 👨‍💻 Autor

Desenvolvido por **[Lucas Baumann](https://github.com/Lucas-Baumann)** · [LinkedIn](https://www.linkedin.com/in/lucas-baumann1/)
