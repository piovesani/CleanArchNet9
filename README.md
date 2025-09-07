# Projeto Clean Architecture - ASP.NET

Este projeto é um exemplo de uma **Web API com Controllers** desenvolvida em **.NET 8/9**, seguindo os princípios da **Clean Architecture**.  
A aplicação implementa um CRUD simples de `Person`, demonstrando a separação em camadas e boas práticas de arquitetura.


## Tecnologias Utilizadas
- **.NET 8/9 (ASP.NET Core Web API)** → camada de apresentação (Controllers)
- **Clean Architecture** → separação em `Domain`, `Application`, `Infrastructure` e `API`
- **Dependency Injection (DI)** → gerenciamento de serviços
- **Swagger / Scalar** → documentação e testes da API

---

## Estrutura do Projeto

src/
├── API/ # Camada de apresentação (controllers, Program.cs)
├── Application/ # Regras de negócio, DTOs e interfaces
├── Domain/ # Entidades (modelos puros)
├── Infrastructure/ # Implementações (ex: repositórios, banco)
└── Tests/ # Testes unitários e de integração

yaml
Copiar código

---

## Como Rodar o Projeto

### 1. Clonar o repositório
```bash
git clone https://github.com/piovesani/CleanArchNet9.git

Abra o projeto com visual Studio
 voce verá o Swagger em https://localhost:5000/swagger
 ou Scalar em voce verá o Swagger em https://localhost:5000/scalar