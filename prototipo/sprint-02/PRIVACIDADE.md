# Privacidade dos comentários — Sprint 2

## Contexto (US10)

Comentários podem ter visibilidade pública ou privada, controlada
pelo próprio autor através de um toggle no formulário de novo
comentário.

## Regras de visibilidade

| Tipo | Quem vê | Identificação visual |
|---|---|---|
| Público | Qualquer usuário autenticado | Nenhum marcador especial |
| Privado | Apenas o autor | Badge com ícone de cadeado e texto "Privado — visível só para você" |

## Decisão da Sprint

Comentários privados aparecem com fundo levemente diferenciado (tom
azul suave) e o badge "🔒 Privado" ao lado do nome do autor. A
decisão foi validada na Sprint Review 2 (05/11/2026).

## Impacto técnico futuro

Modelo de dados precisará persistir o campo `visibility`
(`public` | `private`) por comentário. A listagem no backend deverá
filtrar comentários privados que não pertençam ao usuário logado
antes de enviar ao cliente.
