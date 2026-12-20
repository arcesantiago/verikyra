# Verikyra

[Español](#español) · [English](#english)

## Español

**Verikyra** es un protocolo abierto y universal de confianza para la información que consume la IA. Cualquier IA, de cualquier fabricante y en cualquier dominio, puede verificar al instante el origen, la validación y la vigencia de cada dato que usa. Cada dato recibe un pasaporte verificable, validado por instituciones acreditadas de su misma disciplina. La medicina es el ejemplo de referencia, no el límite.

El nombre significa «el ancla de la verdad»: *veri*, verdad, y *ankyra*, ancla en griego.

### Estado: fase 0 · Validar

El proyecto está en su primera fase. Su objetivo es confirmar el problema con entrevistas y conseguir dos cartas de intención, la Puerta 1 de la hoja de ruta. En esta fase se preparan:

- 15 entrevistas para validar el problema;
- la especificación abierta del Pasaporte v0.1 y el whitepaper v0.1;
- una demo en Preprod, la red de pruebas de Cardano: un contrato de anclaje en Aiken, un servidor MCP y la detección de estudios retractados.

Todavía no hay código de producción.

### Requisitos

Versiones con las que se trabaja (diciembre de 2026):

| Herramienta | Versión | Para qué |
|---|---|---|
| Git | 2.54.0 | Control de versiones |
| GitHub CLI (`gh`) | 2.106.0 | Repositorio y backlog en GitHub |
| Python | 3.15.3 | Laboratorios y servicios |
| Rust (con rustup 1.29.3) | 1.100.1 | Verificador |
| Aiken | 1.1.24 | Contratos de Cardano |
| Node.js | 24.15.0 | Instalación de Aiken y web |

En Windows, Rust necesita además las herramientas de compilación de C++ (MSVC) y el Windows SDK, que se instalan con el instalador de Visual Studio.

### Cómo empezar

```sh
gh repo clone arcesantiago/verikyra
cd verikyra
```

Comprueba las versiones:

```sh
git --version
gh --version
python --version
rustc --version
aiken --version
node --version
```

### Seguridad

Nunca subas claves, frases semilla ni archivos `.env`: el `.gitignore` los excluye. En esta fase solo se usan claves de la red de pruebas.

### Licencia

[Apache 2.0](LICENSE).

## English

**Verikyra** is an open, universal trust protocol for the information that AI consumes. Any AI, from any vendor and in any domain, can instantly verify the origin, validation and current validity of every piece of data it uses. Each piece of data gets a verifiable passport, validated by accredited institutions from its own discipline. Medicine is the reference example, not the limit.

The name means "the anchor of truth": *veri*, truth, and *ankyra*, Greek for anchor.

### Status: phase 0 · Validate

The project is in its first phase. Its goal is to confirm the problem through interviews and secure two letters of intent, Gate 1 of the roadmap. This phase prepares:

- 15 interviews to validate the problem;
- the open Passport v0.1 specification and the v0.1 whitepaper;
- a demo on Preprod, Cardano's test network: an anchoring contract in Aiken, an MCP server and retracted-study detection.

There is no production code yet.

### Requirements

Versions in use (December 2026):

| Tool | Version | Used for |
|---|---|---|
| Git | 2.54.0 | Version control |
| GitHub CLI (`gh`) | 2.106.0 | Repository and backlog on GitHub |
| Python | 3.15.3 | Labs and services |
| Rust (with rustup 1.29.3) | 1.100.1 | Verifier |
| Aiken | 1.1.24 | Cardano contracts |
| Node.js | 24.15.0 | Aiken installation and web |

On Windows, Rust also needs the C++ build tools (MSVC) and the Windows SDK, installed with the Visual Studio Installer.

### Getting started

```sh
gh repo clone arcesantiago/verikyra
cd verikyra
```

Check the versions:

```sh
git --version
gh --version
python --version
rustc --version
aiken --version
node --version
```

### Security

Never commit keys, seed phrases or `.env` files: `.gitignore` excludes them. Only test-network keys are used in this phase.

### License

[Apache 2.0](LICENSE).
