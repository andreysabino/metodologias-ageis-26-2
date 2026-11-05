# Decisões — Sprint 2

Registro das decisões tomadas durante a Sprint 2, suas justificativas,
pendências e impactos.

## Tabela de decisões

| Situação ou decisão | O que foi decidido | Justificativa | Impacto |
|---|---|---|---|
| Introduzir toggle Público/Privado nos comentários | Todo comentário terá um seletor explícito de visibilidade. Comentários privados exibem ícone de cadeado e aparecem apenas para o autor | O cliente pediu que a privacidade do usuário fosse respeitada e que ficasse visualmente claro quais comentários são privados | Impacta modelo de dados e telas de detalhes de filmes e, na Sprint 3, detalhes de episódios. Exigirá regra de autorização no backend futuro |
| Separar o catálogo em abas Filmes e Séries, com chips de gênero | Catálogo passa a ter duas abas no topo e uma linha de filtros por gênero logo abaixo. O conteúdo exibido respeita o filtro ativo | Séries têm estrutura diferente dos filmes (temporadas e episódios). Separar visualmente reduz confusão e cria espaço para filtros específicos de cada tipo | Exige ajuste da home e novo fluxo de navegação. Facilita a implementação das histórias de série na Sprint 3 |
| Postergar filtros de período e ranking por curtidas para a Sprint 3 | Na Sprint 2 foi entregue apenas o ranking geral por nota. Os filtros de período (semanal, mensal, anual) e o ranking por curtidas ficam para a Sprint 3 | O escopo da Sprint 2 já incluía quatro novos épicos. Entregar tudo comprometeria a qualidade. Optou-se por fatiar | Sprint Goal preservado. Backlog atualizado com US14 e US15 priorizadas na Sprint 3 |
| Pendência: revisar critérios de aceite das histórias de ranking | Agendar refinement específico antes da Sprint Planning 3 para detalhar critérios das US14, US15 e US16 | Durante a Review surgiram dúvidas sobre o cálculo dos períodos e o critério de desempate em ranking por curtidas | Garante que a Sprint Planning 3 aconteça dentro do timebox e sem retrabalho de escopo |
