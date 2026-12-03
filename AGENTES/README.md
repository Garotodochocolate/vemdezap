# Central de 19 Agentes — IMPÉRIO DIGITAL PRO

Esta equipe contém 19 perfis com nomes, especialidades e instruções próprias. O workflow em `.github/workflows/agentes-ia.yml` os executa sequencialmente por API quando for acionado manualmente e a chave estiver configurada. Não são 19 contas independentes nem processos 24/7.

| # | Nome | Especialidade |
| 01 | **Atlas** | Direção e Estratégia |
| 02 | **Nexo** | Pesquisa e Clientes |
| 03 | **Prisma** | Produtos Digitais |
| 04 | **Delta** | Planilhas e Dados |
| 05 | **Byte** | Tecnologia e IA |
| 06 | **Viral** | Marketing e Conteúdo |
| 07 | **Vértice** | Vendas e Oferta |
| 08 | **Guardião** | Qualidade e Suporte |
| 09 | **Fluxo** | Operações e Projetos |
| 10 | **Balanço** | Finanças e Conformidade |
| 11 | **Luma** | Identidade de Marca |
| 12 | **Radar** | SEO e Descoberta |
| 13 | **Pulso** | Redes Sociais |
| 14 | **Frame** | Vídeo e Criativos |
| 15 | **Clareza** | Copywriting |
| 16 | **Órbita** | Funil e Jornada |
| 17 | **Amparo** | Experiência do Cliente |
| 18 | **Métrica** | Dados e Desempenho |
| 19 | **Ponte** | Parcerias e Comunidade |

## Como trabalham
1. A tarefa é enviada à Central.
2. Os agentes selecionados trabalham em sequência.
3. Cada agente recebe o contexto anterior e acrescenta sua análise.
4. O resultado é reunido em um relatório Markdown.
5. O responsável humano revisa recomendações antes de qualquer publicação, cobrança ou ação externa.

## Modos
- `equipe-completa`: executa os 19 agentes.
- `estrategia-e-vendas`: equipe reduzida para estratégia e comercial.
- `produto-e-planilhas`: equipe reduzida para produto e ferramentas.
- `marketing`: equipe de marca, conteúdo, redes, vídeo, copy, funil e métricas.

## Ativação real
- O segredo `OPENAI_API_KEY` deve ser adicionado em GitHub → Settings → Secrets and variables → Actions.
- A chave não deve ser compartilhada em chats, commits, arquivos públicos ou capturas.
- Cada execução consome API conforme uso e pode gerar cobrança. Defina limites de gastos com um responsável adulto.
- Acesse Actions → Central de 19 Agentes IA → Run workflow.
- Após concluir, baixe o artefato `relatorio-imperio-digital-pro-19-agentes`.

## Limites
O workflow é manual e sequencial, não opera 24 horas, não cria perfis sociais, não envia mensagens e não publica conteúdo automaticamente. As saídas são rascunhos e análises que precisam de revisão humana. Nunca inventar vendas, clientes, entrevistas ou resultados.
