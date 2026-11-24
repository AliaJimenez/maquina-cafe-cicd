<h1 align="center">☕ Coffee Machine — TDD + CI</h1>

<p align="center">
  <a href="https://github.com/AliaJimenez/maquina-cafe-cicd/actions/workflows/ci-pipeline.yml"><img src="https://github.com/AliaJimenez/maquina-cafe-cicd/actions/workflows/ci-pipeline.yml/badge.svg" alt="CI"/></a>
  <img src="https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17"/>
  <img src="https://img.shields.io/badge/JUnit-4-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
</p>

**EN** — A coffee machine domain (cup, coffee maker, sugar bowl and the machine that orchestrates them) built with **Test-Driven Development**: 19 JUnit tests drive the design, and a GitHub Actions pipeline compiles and tests every push and pull request. The repo also follows a Git Flow branching model.

**ES** — Proyecto Java/Maven desarrollado con **TDD** (JUnit 4): 19 pruebas guían el diseño de la máquina de café (vaso, cafetera, azucarero y la máquina que los coordina) y un pipeline de integración continua las ejecuta en cada cambio.

## 🚀 Run the tests · Ejecutar las pruebas

```bash
git clone https://github.com/AliaJimenez/maquina-cafe-cicd.git
cd maquina-cafe-cicd
mvn test
```

## ⚙️ Pipeline

El workflow [`.github/workflows/ci-pipeline.yml`](.github/workflows/ci-pipeline.yml) se ejecuta en cada `push` y `pull_request`:

1. Clona el repositorio.
2. Configura Java 17 (Temurin) con caché de Maven.
3. Compila el proyecto (`mvn compile`).
4. Ejecuta las pruebas (`mvn test`).

## 🌿 Branches · Ramas

- `main`: versión estable.
- `develop`: integración del desarrollo.
- `feature/*`: nuevas funcionalidades, se integran a `develop` mediante pull request.

## 👩‍💻 Author · Autora

**Aliandy Jimenez** — [@AliaJimenez](https://github.com/AliaJimenez)
