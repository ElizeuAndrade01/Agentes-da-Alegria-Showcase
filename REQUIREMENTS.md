# 📋 Requisitos e Descoberta de Produto

A iniciativa do app surgiu da necessidade de melhorar a comunicação, a organização de ações sociais e o engajamento dos voluntários da ONG Agentes da Alegria. O aplicativo foi pensado após conversas com os stakeholders e entrevistas diversas.

## 👥 Personas
Com base nos dados obtidos por meio de formulários e entrevistas, identificamos os principais perfis de usuários:
* **Mariana (Membro Inativo):** Estuda e trabalha. Precisa participar da ONG de forma mais flexível devido à agenda cheia.
* **Carlos (Membro Inativo):** Possui dificuldade de locomoção. Quer contribuir com a ONG sentindo-se incluído, sem precisar se deslocar tanto.
* **Júlia (Membro Ativo):** Participa há mais de 1 ano. Quer fortalecer os laços da ONG e ter mais união entre os membros.

## 🎯 Principais Requisitos Funcionais
O sistema foi dividido em níveis hierárquicos de acesso:

**Geral / Segurança**
* O sistema deve possuir senhas armazenadas de forma segura e usar UUIDs para proteger as transações.

**Usuário Visitante**
* Poderá visualizar as próximas ações, perfis públicos e o fórum, mas de forma passiva (somente leitura).

**Usuário Voluntário**
* Pode criar conta, confirmar/negar presença nas ações sociais e interagir (criar tópicos, comentários e respostas) na comunidade.

**Usuário Coordenador**
* Tem os mesmos direitos do voluntário, somados à capacidade de adicionar/deletar ações (eventos), aprovar novos cadastros e moderar (deletar) tópicos e usuários irregulares.

## 📝 Histórias do Usuário (Destaques)
Para guiar o desenvolvimento Back-End, as seguintes Histórias de Usuário foram priorizadas:

> **Como** Coordenador, **quero** adicionar novas ações planejadas **para** disponibilizar aos voluntários uma seção onde podem confirmar presença.

> **Como** Voluntário, **quero** criar um tópico de discussão **para** iniciar algum debate ou esclarecer dúvidas de uma ação.

## Documentações Referenciadas

Se quiser olhar mais a fundo toda a documentação e processo de desenvolvimento, na pasta **"[docs/pdfs](./docs/pdfs/)"** tem à disponibilidade todos os arquivos gerados ao longo do desenvolvimento desde os briefs e a pré-concepção, levando ao levantamento de requisitos, elaboração dos diagramas de casos de uso e MER para o desenvolvimento até o relatório geral parcial prestado à cadeira de PROJETO na UFC em parceria com a ONG Agentes da Alegria.

---
🏠 **[Voltar para o Início](./README.md)** | **[2. Concepção e UX ➡️](./CONCEPTION.md)**