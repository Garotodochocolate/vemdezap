# Central Avançada de 19 Agentes — IMPÉRIO DIGITAL PRO

A equipe possui 19 especialistas com escopos definidos. O workflow em `.github/workflows/agentes-ia.yml` os executa por API quando acionado manualmente e quando o secret necessário está configurado.

## Especialistas
| # | Nome | Especialidade |
|---|---|---|
| 01 | Atlas | Direção e Estratégia |
| 02 | Nexo | Pesquisa e Clientes |
| 03 | Prisma | Produtos Digitais |
| 04 | Delta | Planilhas e Dados |
| 05 | Byte | Tecnologia e IA |
| 06 | Viral | Marketing e Conteúdo |
| 07 | Vértice | Vendas e Oferta |
| 08 | Guardião | Qualidade e Suporte |
| 09 | Fluxo | Operações e Projetos |
| 10 | Balanço | Finanças e Conformidade |
| 11 | Luma | Identidade de Marca |
| 12 | Radar | SEO e Descoberta |
| 13 | Pulso | Redes Sociais |
| 14 | Frame | Vídeo e Criativos |
| 15 | Clareza | Copywriting |
| 16 | Órbita | Funil e Jornada |
| 17 | Amparo | Experiência do Cliente |
| 18 | Métrica | Dados e Desempenho |
| 19 | Ponte | Parcerias e Comunidade |

## Fluxo de qualidade
1. Cada especialista analisa a tarefa em sua área e recebe contexto recente dos colegas.
2. Cada resposta é salva em arquivo individual.
3. Guardião faz auditoria independente, identifica falhas e gera checklist.
4. Atlas produz síntese executiva, prioridades e status real.
5. O relatório completo e os arquivos individuais são disponibilizados como artefato do GitHub Actions.

## Modelos disponíveis
- `gpt-4.1`: maior capacidade entre as opções configuradas; pode custar mais.
- `gpt-4.1-mini`: opção econômica.
A API é separada de assinaturas ChatGPT. O modo completo pode fazer até 21 chamadas. Confira preços e configure limites antes de executar.

## Ativação
1. Um responsável adulto configura a conta/API e os limites de gastos, conforme termos aplicáveis.
2. Crie o secret `OPENAI_API_KEY` em Settings > Secrets and variables > Actions.
3. Abra Actions > Central de 19 Agentes IA — Império Digital Pro > Run workflow.
4. Informe a tarefa, selecione o modo e o modelo.
5. Baixe o artefato `relatorio-imperio-digital-pro-19-agentes` quando a execução terminar.

Nunca compartilhe a chave no chat nem a coloque no código. Consulte [o guia de ativação](COMO_ATIVAR_AUTONOMIA.md).

## Limites
Não é um sistema 24/7 e não são 19 contas separadas. O workflow não publica posts, não envia mensagens, não configura checkout, não cria vendas e não altera contas externas. Os resultados são análises e entregáveis para revisão humana. Nunca inventar fatos, métricas, clientes, depoimentos ou resultados.

## Padrões profissionais
- [Matriz de qualidade e auditoria](MATRIZ_DE_QUALIDADE.md)
- [Modelo padronizado de tarefa](MODELO_DE_TAREFA.md)
- [Playbook de execução e portões de validação](PLAYBOOK_DE_EXECUCAO.md)

Use esses documentos como padrão para novas tarefas. Uma entrega só é concluída quando existe e seu critério de aceite foi verificado.
