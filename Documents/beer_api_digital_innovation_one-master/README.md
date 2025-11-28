<h2>🍺 Beer Stock API

API REST para gerenciamento de estoques de cerveja
Projeto baseado no Labs da Digital Innovation One (DIO) <h2>

 📘 Sobre o Projeto

Este projeto consiste em uma API REST desenvolvida em Java com Spring Boot para gerenciar estoques de cerveja.

Durante o desenvolvimento, foram aplicados conceitos fundamentais como:

Desenvolvimento orientado a testes (TDD)

Criação de testes unitários com JUnit 5

Uso de Mockito para mocks e validação de comportamento

Boas práticas de arquitetura e padrão REST

O objetivo é demonstrar como criar e testar uma API de forma limpa, escalável e confiável.

📦 Funcionalidades da API

A API permite:

✔ Cadastrar uma nova cerveja

✔ Listar todas as cervejas

✔ Buscar por nome

✔ Incrementar e decrementar estoque

✔ Excluir cervejas cadastradas

Também possui regras de validação, incluindo limite máximo de estoque configurável.

🧪 Testes Unitários

Nesta aplicação foram desenvolvidos diversos testes unitários com foco em:

Testar regras de negócio

Validar incremento/decremento de estoque

Garantir que exceções específicas sejam lançadas

Aplicar mocks para isolar dependências

Cobrir cenários de sucesso e falha

O uso de TDD garantiu que as funcionalidades fossem desenvolvidas junto aos testes.