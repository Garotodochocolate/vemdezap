# Biblioteca de especialistas — Império Digital Pro

Esta pasta contém **19 perfis individuais**, cada um com missão, escopo, entradas, entregáveis, regras profissionais e limites de autonomia. Eles são instruções especializadas para chamadas de um modelo de IA; não são 19 modelos independentes nem 19 contas separadas.

## Onde estão os arquivos individuais

Abra a pasta [ESPECIALISTAS](ESPECIALISTAS/) ou selecione diretamente:

01. [Atlas — Direção estratégica](ESPECIALISTAS/01-atlas.md)
02. [Nexo — Pesquisa de mercado e clientes](ESPECIALISTAS/02-nexo.md)
03. [Prisma — Produtos digitais](ESPECIALISTAS/03-prisma.md)
04. [Delta — Planilhas e dados](ESPECIALISTAS/04-delta.md)
05. [Byte — Tecnologia e IA](ESPECIALISTAS/05-byte.md)
06. [Viral — Marketing e conteúdo](ESPECIALISTAS/06-viral.md)
07. [Vértice — Vendas e oferta](ESPECIALISTAS/07-vertice.md)
08. [Guardião — Auditoria e qualidade](ESPECIALISTAS/08-guardiao.md)
09. [Fluxo — Operações e projetos](ESPECIALISTAS/09-fluxo.md)
10. [Balanço — Finanças e conformidade](ESPECIALISTAS/10-balanco.md)
11. [Luma — Marca e identidade](ESPECIALISTAS/11-luma.md)
12. [Radar — SEO e descoberta](ESPECIALISTAS/12-radar.md)
13. [Pulso — Redes sociais e comunidade](ESPECIALISTAS/13-pulso.md)
14. [Frame — Vídeo e criativos](ESPECIALISTAS/14-frame.md)
15. [Clareza — Copywriting](ESPECIALISTAS/15-clareza.md)
16. [Órbita — Funil e jornada do cliente](ESPECIALISTAS/16-orbita.md)
17. [Amparo — Experiência e suporte](ESPECIALISTAS/17-amparo.md)
18. [Métrica — Métricas e desempenho](ESPECIALISTAS/18-metrica.md)
19. [Ponte — Parcerias e comunidade](ESPECIALISTAS/19-ponte.md)

## Como executar a equipe

O workflow está em [Central de 19 Agentes IA](../.github/workflows/agentes-ia.yml).

1. Um responsável adulto configura a chave da API em **Settings → Secrets and variables → Actions**, com limites de gastos.
2. Abra a aba **Actions** do repositório.
3. Selecione **Central de 19 Agentes IA — Império Digital Pro** e toque em **Run workflow**.
4. Informe uma tarefa concreta, escolha o modo e o modelo.
5. Quando terminar, abra a execução e baixe o artefato `relatorio-imperio-digital-pro-19-agentes`.

## O que a execução faz
- Chama os especialistas em sequência, compartilhando contexto entre eles.
- Salva uma resposta individual por agente selecionado.
- Executa uma auditoria de qualidade com o Guardião.
- Produz uma síntese executiva final com o Atlas.
- Disponibiliza relatórios como artefato da execução.

## Status real e limitações
- **Definidos:** os 19 perfis individuais estão documentados nesta pasta.
- **Preparado:** o workflow central está versionado no repositório.
- **Ativados:** somente depois de configurar a chave de API e iniciar uma execução válida.
- **Validados:** somente depois de uma execução concluída e revisão dos resultados.

A API é cobrada separadamente da assinatura ChatGPT e pode gerar custos por chamada. O modo completo pode fazer até 21 chamadas. Não execute sem limites de orçamento. A equipe não funciona 24 horas em segundo plano, não publica posts, não envia mensagens, não configura checkout e não realiza vendas automaticamente. Os resultados são análises e entregáveis para revisão humana.

**Nunca coloque chaves, senhas ou códigos de acesso no repositório ou no chat.**
