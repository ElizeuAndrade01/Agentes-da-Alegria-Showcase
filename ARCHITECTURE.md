# 🏗️ Arquitetura e Modelagem de Dados

A API foi projetada em **Node.js** utilizando o framework **NestJS**, seguindo um rigoroso padrão de injeção de dependências e separação por domínios. O banco de dados escolhido foi o **PostgreSQL** manipulado via `Sequelize`.

## ⚙️ Fluxo e Camadas REST
A arquitetura garante segurança em cada requisição. O payload passa por validadores, controle de autenticação (JWT) e camadas de autorização (`RolesGuard`) antes de atingir os Controladores e Serviços.

A estrutura da aplicação em NestJS foi dividida nos seguintes módulos de domínio:
```text
src/
├── auth/                 # Autenticação e validação JWT
├── contactInfoElement/   # Gerenciamento de informações de contato
├── discussionElements/   # Tópicos e comentários aninhados (Estrutura em Árvore)
├── event/                # Gestão de ações e eventos da ONG
├── profile/              # Perfis de usuário
├── registeredUser/       # Entidade principal de Usuários (CRUD)
├── tags/                 # Sistema de categorização dinâmica
├── userpassword/         # Isolamento e armazenamento seguro de credenciais
├── app.controller.ts     
├── app.module.ts         # Módulo raiz
├── app.service.ts        
└── main.ts               # Bootstrap da aplicação
```

## 👤 Modelagem de Casos de Uso

Para mapear as interações, permissões e regras de negócio da API, foi elaborado o Diagrama de Casos de Uso. Ele detalha o fluxo de ações permitidas para os três atores principais do ecossistema: Visitante, Voluntário e Coordenador. 

Através dessa modelagem, estruturamos os limites de acesso do sistema, garantindo que funcionalidades de gestão (como aprovar novos usuários, gerenciar informações da ONG ou deletar tópicos irrestritamente) ficassem isoladas para os Coordenadores. Já a participação ativa em eventos (confirmar presença) e a interação no fórum ficam liberadas para os Voluntários cadastrados.

![Diagrama de Casos de Uso](./docs/imgs/AGENTES%20DA%20ALEGRIA%20APP%20-%20DIAGRAMA%20CASOS%20DE%20USO.png)

## 🗄️ Modelagem do Banco de Dados (MER)

O banco de dados relacional foi modelado estrategicamente para evitar redundância e priorizar o desempenho nas consultas complexas envolvendo eventos, usuários e as interações do fórum.

![Diagrama Entidade Relacionamento](./docs/imgs/AGENTES%20DA%20ALEGRIA%20-%20DIAGRAMA%20ENTIDADE%20RELACIONAMENTO.png)

### 📌 Decisões Arquiteturais de Destaque

* **Single Table Design para Permissões:** 
  Em vez de fragmentar os dados em tabelas separadas para "Voluntários" e "Coordenadores", utilizou-se uma variável `ENUM ('Volunteer', 'Coordinator')` na entidade `RegisteredUser`. As permissões das rotas são atreladas diretamente a este valor, otimizando o processamento e evitando *JOINs* desnecessários.

* **Polimorfismo no Fórum:** 
  Para comportar os tópicos gerais da comunidade e os tópicos específicos de eventos sem gerar duplicidade de tabelas, aplicou-se a lógica de `Pool Refered`. Isso vincula referências cruzadas (`object id match`) entre as entidades de Fórum e Eventos de forma dinâmica.

* **Isolamento de Credenciais (Segurança):** 
  As senhas e os hashes de segurança (*salts*) possuem uma modelagem blindada em uma tabela isolada chamada `PASSWORD`. Essa separação (refletida na pasta de domínio `userpassword`) garante que o consumo das informações públicas do perfil (`Profile`) nunca exponha ou cruze com dados sensíveis de autenticação.

  ---
⬅️ **[2. Concepção e UX](./CONCEPTION.md)** | 🏠 **[Início](./README.md)** | **[4. Endpoints e API ➡️](./API-ENDPOINTS.md)**