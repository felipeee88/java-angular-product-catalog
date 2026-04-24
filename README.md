# Java Angular Product Catalog

Sistema full-stack para gestão de catálogo de produtos, categorias e controle de estoque, construído com Java Spring Boot no backend e Angular no frontend.

## Objetivo
Resolver a gestão operacional de um catálogo de produtos em ambientes de varejo e e-commerce, centralizando o cadastro de produtos, organização por categorias e controle de estoque em uma única aplicação. Elimina planilhas dispersas, garante consistência dos dados e fornece uma base sólida para integrações futuras com vendas e logística.

## Stack
- Backend: Java + Spring Boot
- Frontend: Angular + Angular Material
- Banco: MySQL
- Cloud: Docker / Docker Compose (pronto para deploy em qualquer provedor)
- Testes: JUnit + Mockito (backend), Jasmine + Karma (frontend)

## Arquitetura
- Layered Architecture (Controller → Service → Repository)
- SOLID
- DTOs e Records para transporte de dados
- Separação clara entre camadas de apresentação, domínio e persistência
- API REST documentada com Swagger/OpenAPI

## Funcionalidades
- Cadastro de produtos e categorias
- Edição de registros existentes
- Exclusão com validação de integridade
- Listagem paginada
- Filtros dinâmicos de busca
- Controle de estoque
- Autenticação de usuários

## Como executar
```bash
docker-compose up -d
```

Após subir os containers:
- Backend disponível em `http://localhost:8080`
- Frontend disponível em `http://localhost:4200`
- Swagger em `http://localhost:8080/swagger-ui.html`

## Prints
Adicionar imagens das telas.

## Aprendizados demonstrados
O projeto prova tecnicamente domínio sobre:

- **Java moderno**: uso de Records e DTOs para imutabilidade e transporte de dados
- **JPA / Hibernate**: mapeamento objeto-relacional, relacionamentos entre entidades e consultas otimizadas
- **Spring Boot**: injeção de dependências, configuração por profiles e exposição de API REST
- **Angular Material**: componentização de UI com design system consistente
- **Reactive Forms**: validação reativa e formulários complexos no frontend
- **Paginação e filtros**: implementação server-side para lidar com grandes volumes de dados
- **Swagger/OpenAPI**: documentação viva da API
- **Integração full-stack**: comunicação entre SPA Angular e backend Spring via REST
- **Containerização**: empacotamento da aplicação com Docker Compose para ambientes reprodutíveis
