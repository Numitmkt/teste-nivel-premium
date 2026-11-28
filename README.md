# Teste: em que nível de premium está a sua clínica?

Página de captura + teste de 5 perguntas (nota de 0 a 10) + agendamento do diagnóstico gratuito.
CTA do reel "Se a Silvia Braz me contratasse" (comente TESTE).

## Configurar (topo do index.html, `window.CONFIG`)
- `WEBHOOK_URL`: webhook do n8n que leva o lead para o Kommo. Recebe POST `application/x-www-form-urlencoded` em 3 momentos:
  - `etapa=captura`: nome, whatsapp (com 55), email, especialidade, sessao, utm_*
  - `etapa=resultado`: mesmos campos + nota (0 a 10), nivel (Jornada em construção 0-4, em desenvolvimento 5-7, avançada 8-9, de alto padrão 10), pts_atrair (0-2), pts_converter (0-6), pts_reter (0-2), p1..p5 (texto da resposta), faturamento (inclui "Prefiro não informar")
  - `etapa=clicou_agendar`: sessao, nota, nivel
  - Use `sessao` para atualizar o mesmo lead nas 3 etapas.
- `AGENDA_URL`: link de agendamento (Calendly recebe nome, e-mail e WhatsApp preenchidos).
- `PIXEL_ID` (opcional): dispara Lead, CompleteRegistration e Schedule.

## Link para o ManyChat
https://numitmkt.github.io/teste-nivel-premium/?utm_source=instagram&utm_medium=reels&utm_campaign=teste-premium
