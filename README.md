# CineFlow

Plataforma web de catálogo de filmes e séries desenvolvida como projeto da
disciplina de **Metodologias Ágeis para Desenvolvimento de Software** da
UFERSA, aplicando o framework **Scrum** ao longo de 3 Sprints.

## Equipe

| Papel | Integrante |
|---|---|
| Product Owner | Andrey de Oliveira Sabino |
| Scrum Master | Fernando Umbilino Alves |
| Developer | Maria Karoline Firmino de Moura |

## Visão do produto

CineFlow é uma plataforma de descoberta e curadoria de filmes e séries em
que o usuário pode avaliar títulos, organizar favoritos, comentar
publicamente ou de forma privada, acompanhar rankings e explorar o
catálogo por categorias e gêneros.

## Estrutura do repositório

```
metodologias-ageis-26-2/
├── docs/
│   ├── product-backlog.md           Backlog completo com todas as histórias
│   ├── definition-of-done.md        DoD do projeto
│   ├── decisoes/                    Registro de decisões por Sprint
│   └── sprints/
│       ├── sprint-01/               Planning, Review, Retro, entrega
│       └── sprint-02/
└── prototipo/
    ├── shared/                      CSS compartilhado
    ├── sprint-01/                   Cadastro, Login, Catálogo, Detalhes, Perfil
    └── sprint-02/                   Filtros, Comentários, Ranking, Séries
```

## Sprints

| Sprint | Período | Entrega | Foco |
|---|---|---|---|
| 1 | 22/10/2026 a 29/10/2026 | 29/10/2026 | Experiência base (cadastro, login, catálogo, detalhes, avaliação) |
| 2 | 30/10/2026 a 05/11/2026 | 05/11/2026 | Engajamento e navegação (comentários, ranking, categorias, séries) |
| 3 | 06/11/2026 a 12/11/2026 | 12/11/2026 | Evolução (filtros de período, episódios, curtidas) |

## Protótipo

Para visualizar o protótipo abra `prototipo/sprint-01/index.html` ou
`prototipo/sprint-02/index.html` no navegador.

## Fluxo de trabalho

- Uma **branch** por história de usuário, no padrão `feature/USXX-descricao`
- Cada branch é mesclada em `main` ao final do desenvolvimento da história
- `main` sempre reflete o estado da Sprint em andamento
- Commits seguem o padrão **Conventional Commits** (`feat`, `docs`, `chore`, `style`)

## Convenções de commit

| Tipo | Uso |
|---|---|
| `feat` | Nova funcionalidade no protótipo |
| `docs` | Documentação (backlog, review, retro, planning) |
| `style` | Ajustes de layout, cor, espaçamento |
| `chore` | Configuração do repositório e tarefas de manutenção |
| `refactor` | Reorganização de código sem alterar comportamento |
