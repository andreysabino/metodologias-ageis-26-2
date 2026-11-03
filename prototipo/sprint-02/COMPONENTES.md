# Componentes do protótipo — Sprint 2

## Lista de comentários (US11)

Componente que renderiza os comentários públicos de um filme na
tela de detalhes, respeitando as regras de privacidade definidas
em `PRIVACIDADE.md`.

### Estrutura de cada comentário

- Avatar circular colorido do autor
- Nome do autor
- Data relativa ("há 2 dias", "há 1 semana")
- Corpo do comentário
- Ações: curtir, responder

### Comportamento

- Comentários próprios do usuário logado sempre aparecem (mesmo os privados)
- Comentários privados de outros usuários são omitidos da lista
- Ordenação padrão: mais recentes primeiro
- Paginação: carregar 10 por vez, botão "Ver mais" ao final
