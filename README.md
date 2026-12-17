<p align="center">
  <img src="https://cdn-icons-png.flaticon.com/512/5968/5968517.png" width="110" alt="Language School">
</p>

<h1 align="center">Language School</h1>

<p align="center">

![linguagem](https://img.shields.io/badge/linguagem-TypeScript-3178C6?logo=typescript&logoColor=white)
![stack](https://img.shields.io/badge/stack-Next.js-000000?logo=nextdotjs&logoColor=white)
![stack](https://img.shields.io/badge/stack-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![stack](https://img.shields.io/badge/stack-MySQL-4479A1?logo=mysql&logoColor=white)
![status](https://img.shields.io/badge/status-em%20desenvolvimento-DBAB09)

</p>

> Plataforma para consultar e gerenciar as notas dos alunos de uma escola de idiomas.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Front-end | Next.js 14, React 18, TypeScript |
| Back-end | Java 17, Spring Boot 3, Spring Data JPA |
| Banco de dados | MySQL 8 (Docker Compose) |

## Estrutura

| Diretório | Descrição |
| --- | --- |
| `front-end/` | Aplicação Next.js |
| `back-end/` | API REST em Spring Boot |

## Rotas da API

### Alunos

| Método | Rota | Descrição |
| --- | --- | --- |
| GET | `/students` | Lista os alunos |
| POST | `/students` | Cadastra um aluno |
| PUT | `/students/update/{registration}` | Atualiza um aluno |
| DELETE | `/students/delete/{registration}` | Remove um aluno |

## Requisitos

- Node.js 20 ou superior
- Java 17 e Maven
- Docker e Docker Compose

## Como executar

```bash
git clone https://github.com/antonioclp/language-school.git
cd language-school
```

Back-end:

```bash
cd back-end
docker compose up -d
./mvnw spring-boot:run
```

Front-end, em outro terminal:

```bash
cd front-end
npm install
npm run dev
```

Exemplo de corpo para `POST /students`:

```json
{
  "registration": 3,
  "studentName": "Aluno",
  "averageGrade": 0,
  "englishGrade": 10,
  "portugueseGrade": 9,
  "japaneseGrade": 7
}
```

## Testes

Os testes do back-end precisam do MySQL do `docker compose` em execução:

```bash
cd back-end
./mvnw test
```

## Autoria

Desenvolvido por **Antonio Santana**.

[LinkedIn](https://www.linkedin.com/in/antoniosgn/) · [GitHub](https://github.com/antonioclp)
