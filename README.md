# Playwright E2E Framework

Framework de testes End-to-End com **Playwright** e **TypeScript**, criado para validar o [tcc-app](https://github.com/RenatoBonettiNeto/tcc-app), uma aplicação web de gestão de pessoas e recrutamento desenvolvida no meu Trabalho de Conclusão de Curso.

Este repositório contém somente a camada de testes. O projeto está em desenvolvimento e serve para praticar e consolidar padrões de automação que uso no dia a dia de QA: Page Object Model, preparação de dados via API e cenários independentes, organizados por fluxo de negócio.

> 🇺🇸 English summary at the end of this file.

## Tecnologias

- [Playwright](https://playwright.dev/) com `@playwright/test`
- TypeScript e Node.js
- [Faker](https://fakerjs.dev/) para gerar massas de dados fictícias
- Zod e dotenv para configuração

## Cobertura atual

São 38 cenários, separados por área da aplicação.

| Área | Arquivo | O que é validado |
| --- | --- | --- |
| Cadastro de usuários | `tests/auth/register.spec.ts` | Cadastro de recrutador e colaborador, e-mail inválido, senha curta, senhas diferentes, campos obrigatórios e regras de negócio |
| Login | `tests/auth/login.spec.ts` | Login de recrutador e colaborador, campos vazios, usuário inexistente, senha incorreta e colaborador ainda não liberado |
| Departamentos | `tests/department.spec.ts` | Cadastro (completo, só com nome, com departamento pai), edição, busca por sigla, busca sem resultado, filtros por status, inativação, reativação, cancelamentos e validações de nome |
| Cargos | `tests/role.spec.ts` | Cadastro de cargo |
| Funcionários | `tests/employee.spec.ts` | Cadastro de funcionário pelo modal com várias abas |
| Consultas | `tests/queries/recordQuery.spec.ts` | Conferência de skill e vaga na tela e na API |

Os cenários de cada arquivo são agrupados em **Cenário feliz**, **Validações** e **Regras de negócio**.

## Arquitetura

```text
playwright-e2e-framework
├── tests/            # cenários, separados por área
│   ├── auth/
│   └── queries/
├── pages/            # Page Objects (seletores e ações de cada tela)
│   └── employee/     # uma classe por aba do modal de funcionário
├── fixtures/         # geração de massas com Faker
├── helpers/          # fluxos reutilizáveis (autenticação, criação de registros)
│   └── api/          # chamadas REST para preparar e conferir dados
├── docs/             # guias de uso
└── playwright.config.ts
```

### Page Object Model

Cada tela tem uma classe em `pages/`, que herda as ações comuns de `BasePage`. Os testes descrevem o fluxo de negócio e não acessam seletores diretamente. O modal de funcionários, que tem várias abas, é dividido em uma classe por aba em `pages/employee/`.

### Dados preparados via API

Usuários, departamentos e cargos são criados pela API antes do teste, com os helpers de `helpers/api/`. Isso deixa cada cenário independente e evita repetir cadastros pela interface. A autenticação também é feita pela API, e os cookies da sessão são reaproveitados no navegador.

### Massas de dados

As funções de `fixtures/` geram dados fictícios com Faker, além de variações inválidas usadas nas validações, como e-mail sem formato, senha curta ou campos obrigatórios vazios.

### Consultas após o cadastro

`RecordQueryPage` confere o registro na tabela da tela, coluna por coluna. `RecordQueryApi` consulta o registro pelo ID e valida o que foi gravado. O uso está descrito em [docs/record-queries.md](docs/record-queries.md).

## Como executar

### Pré-requisitos

- Node.js 18 ou superior
- O [tcc-app](https://github.com/RenatoBonettiNeto/tcc-app) rodando localmente, com o front-end em `http://localhost:3000` e a API em `http://localhost:8000`

### Instalação

```bash
git clone https://github.com/RenatoBonettiNeto/playwright-e2e-framework.git
cd playwright-e2e-framework
npm install
npx playwright install chromium
```

### Configuração

Copie o arquivo de exemplo para `.env`:

```bash
cp .env_example .env
```

| Variável | Exemplo | Uso |
| --- | --- | --- |
| `WEB_URL` | `http://localhost:3000/pages/` | Endereço das páginas do front-end |
| `API_URL` | `http://localhost:8000/api/` | Endereço da API, usado para preparar e conferir dados |

### Execução

```bash
# todos os testes
npx playwright test

# uma área específica
npx playwright test tests/department.spec.ts

# com o navegador visível
npx playwright test --headed

# em modo de depuração
npm run test:debug

# abrir o relatório HTML da última execução
npx playwright show-report
```

## Roadmap

### Cobertura

- [x] Cadastro de recrutador e colaborador
- [x] Login de recrutador e colaborador
- [x] Departamentos: cadastro, edição, busca, filtros, inativação e reativação
- [x] Cadastro de cargo
- [x] Cadastro de funcionário
- [ ] Cargos: edição, filtros e competências
- [ ] Funcionários: edição e aprovação de colaboradores
- [ ] Vagas, detalhes da vaga e candidaturas
- [ ] Mapa de carreira
- [ ] Perfil do usuário

### Framework

- [x] Page Object Model com `BasePage`
- [x] Preparação de dados via API
- [x] Massas de dados com Faker
- [x] Separação por Cenário feliz, Validações e Regras de negócio
- [x] Consultas reutilizáveis na tela e na API
- [ ] Limpeza automática dos dados criados
- [ ] Execução no GitHub Actions
- [ ] Relatórios personalizados

## Autor

**Renato Bonetti Neto**, Analista de Qualidade de Software (QA)

- [LinkedIn](https://www.linkedin.com/in/renato-bonetti-neto/)
- [Portfólio](https://renatobonettineto.github.io/)

---

## 🇺🇸 English summary

End-to-end test automation framework built with **Playwright** and **TypeScript** to validate [tcc-app](https://github.com/RenatoBonettiNeto/tcc-app), a people management and recruitment web application developed as my university capstone project. This repository contains only the test layer and is still under development.

- 38 scenarios covering sign-up, login, departments, roles, employees and record queries
- Page Object Model with a shared `BasePage`
- Test data created through the API before each scenario, keeping tests independent
- Fake data generated with Faker, including invalid variations for validation scenarios
- Scenarios grouped into happy path, validations and business rules

To run it, start tcc-app locally, copy `.env_example` to `.env`, then run `npm install`, `npx playwright install chromium` and `npx playwright test`.
