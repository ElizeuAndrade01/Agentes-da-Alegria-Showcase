**To read the English version, click here (Para ler a versão em Inglês, clique aqui):** [SHOWCASE in English](./README.en.md)


# 🌟 Agentes da Alegria (Back-End Showcase)

> **Nota:** Este é um repositório *Showcase*. O código-fonte original é privado, mas este espaço documenta toda a engenharia, arquitetura e fluxo de produto desenvolvidos voluntariamente para a ONG Agentes da Alegria.

A plataforma foi criada para tirar a ONG do caos dos grupos de mensagens, oferecendo uma solução estruturada para gestão de eventos, engajamento de voluntários e fóruns de discussão.

## 🚀 Tecnologias Utilizadas
* **Backend:** NestJS, TypeScript, Node.js
* **Banco de Dados:** PostgreSQL, Sequelize (ORM)
* **Arquitetura:** RESTful API, Single Table Design (Controle via ENUM)
* **Infraestrutura:** Docker, Docker Compose

## 📖 Documentação do Projeto (Por Etapas)

Para demonstrar o ciclo completo de desenvolvimento, a documentação foi dividida nas seguintes etapas:

1. 🔗 [Levantamento de Requisitos (Product Discovery)](./REQUIREMENTS.md)
   Personas, Histórias de Usuário e Briefing do projeto.
2. 🔗 [Concepção e UX (Ecossistema)](./CONCEPTION.md)
   Papéis de interação e a metáfora de interface ("A Praça").
3. 🔗 [Arquitetura e Engenharia de Dados](./ARCHITECTURE.md)
   Diagramas MER, Design Patterns do NestJS e a lógica de Comentários Aninhados (Árvore/Matrioska).
4. 🔗 [Endpoints e Output da API (Postman)](./API-ENDPOINTS.md)
   Exemplos de requisições e respostas do banco de dados (JSON).

## ⚡ Documentação da API (Swagger)
O mapa de rotas desenvolvidas (como o CRUD de usuários e o payload hierárquico de discussões) está disponível em nosso Swagger base. 
* Acesse o arquivo [`docs/swagger.json`](./docs/swagger.json).
* Cole o conteúdo no [Swagger Editor](https://editor.swagger.io/) para visualizar a interface interativa.

## 👨‍💻 Autor
**Elizeu Andrade** 
Desenvolvedor Back-End | [LinkedIn](https://www.linkedin.com/in/elizeuandrade/) | [Portfólio](https://github.com/ElizeuAndrade01)