# CRM Clientes (protótipo de estudo)

Protótipo de CRM com API em Django REST Framework e painel em React + TypeScript.

**Stack:** Django · Django REST Framework · React · TypeScript · Docker

## Implementado

- Modelo `Cliente` (nome, e-mail único, telefone, empresa)
- CRUD completo de clientes via `ModelViewSet` em `/clientes/`
- Painel React que lista os clientes consumindo a API

## Em andamento

- Autenticação JWT (`djangorestframework-simplejwt` já incluído nas dependências)
- Usuários e controle de permissões
- Troca do SQLite pelo PostgreSQL do `docker-compose`

## Autor

Nicollas Gonçalves Vilela
