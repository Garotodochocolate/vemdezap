# Roadmap de Produto — IMPÉRIO DIGITAL PRO

## Objetivo do primeiro ciclo
Entregar um kit digital simples e confiável para pequenos vendedores organizarem preços, pedidos e divulgação. Validar utilidade com usuários reais antes de ampliar catálogo ou investir em automações pagas.

## P0 — Confiabilidade do MVP
- [ ] Revisar todas as fórmulas da planilha de precificação.
- [ ] Testar pedidos vazios, pagos, cancelados e valores inválidos.
- [ ] Conferir o resumo e as somas com dados de teste fictícios.
- [ ] Revisar o guia de instruções em linguagem simples.
- [ ] Abrir a página no celular e testar todos os links.
- [ ] Registrar limitações e compatibilidade.
**Aceite:** arquivos abrem, instruções são compreensíveis, cálculos batem com casos de teste e defeitos P0/P1 estão resolvidos.

## P1 — Validação do problema
- [ ] Preparar uma amostra gratuita que não exija cadastro.
- [ ] Conversar individualmente com potenciais usuários somente com consentimento.
- [ ] Fazer perguntas neutras sobre como controlam pedidos e preços.
- [ ] Registrar feedback sem dados pessoais desnecessários.
- [ ] Identificar quais recursos são realmente usados.
**Aceite:** feedback real documentado, sem fabricar entrevistas ou depoimentos.

## P2 — Oferta e experiência
- [ ] Descrever exatamente o que o kit inclui.
- [ ] Explicar para quem serve e para quem não serve.
- [ ] Criar FAQ, instruções e política de suporte.
- [ ] Conferir preço, taxas e condições diretamente na plataforma de venda.
- [ ] Confirmar como o cliente recebe o arquivo após a compra.
**Aceite:** conteúdo, preço, checkout, entrega e reembolso compreendidos e verificados por pessoa autorizada.

## P3 — Lançamento controlado
- [ ] Publicar conteúdo educativo original.
- [ ] Usar chamadas para ação transparentes.
- [ ] Medir visitas, dúvidas, cliques e compras reais.
- [ ] Corrigir os principais pontos de confusão.
**Aceite:** métricas obtidas de fontes reais e decisões baseadas nos dados disponíveis.

## P4 — Automação
Só automatizar após o processo manual funcionar e haver demanda suficiente.
- [ ] Mapear tarefas repetitivas.
- [ ] Calcular custo mensal e custo por operação.
- [ ] Definir permissões mínimas e proteção de dados.
- [ ] Testar em ambiente controlado.
- [ ] Criar procedimento para pausar e reverter.
**Aceite:** automação testada, custos conhecidos, logs disponíveis e aprovação humana.

## Bloqueios conhecidos
- A execução do workflow dos 19 agentes depende do secret `OPENAI_API_KEY` e de acionamento manual no GitHub Actions.
- Não há comprovação de que o workflow já tenha executado com sucesso.
- O funcionamento do checkout e da entrega automática precisa de teste real autorizado.
- A publicação do GitHub Pages não foi confirmada nesta verificação.
- Integrações com Instagram, WhatsApp e Kiwify não devem ser anunciadas como funcionais sem teste.

## Regra de prioridade
Não ampliar o sistema antes de concluir P0. Primeiro entregar uma solução pequena, segura e útil; depois validar; só então investir em escala.
