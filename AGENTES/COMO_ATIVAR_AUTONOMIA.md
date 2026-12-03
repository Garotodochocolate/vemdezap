# Ativação e operação da Central Avançada de 19 Agentes

## O que a equipe faz
O workflow `.github/workflows/agentes-ia.yml` executa os perfis especialistas em sequência, compartilha contexto recente entre eles, salva arquivos individuais, chama uma auditoria independente de qualidade e gera uma síntese executiva final.

Não são 19 contas independentes nem agentes trabalhando continuamente em segundo plano. São chamadas de modelo coordenadas por um workflow do GitHub Actions.

## Modelos
Na execução manual, escolha:
- `gpt-4.1`: opção de maior capacidade entre as duas disponíveis neste workflow; tende a oferecer análises mais elaboradas, mas pode custar mais.
- `gpt-4.1-mini`: opção econômica para tarefas simples, rascunhos e testes.

A escolha não equivale a uma assinatura ChatGPT Plus ou Claude. A API é cobrada separadamente conforme modelo e uso. Verifique os preços atuais no painel oficial antes de executar. O workflow faz até 21 chamadas no modo completo (19 especialistas, auditoria e síntese), portanto defina limite de gastos e supervisão de um responsável adulto.

## Configuração segura
1. Um responsável adulto deve verificar os requisitos de idade e os termos do provedor, criar/configurar a conta de API e estabelecer limites de gastos.
2. No repositório, abrir Settings > Secrets and variables > Actions.
3. Criar um secret chamado exatamente `OPENAI_API_KEY`.
4. Inserir a chave diretamente no campo do GitHub. Nunca enviar a chave por chat, e-mail, captura de tela, commit ou arquivo público.
5. Abrir Actions > Central de 19 Agentes IA — Império Digital Pro > Run workflow.
6. Escrever uma tarefa específica, escolher o modo e o modelo, e executar.
7. Quando terminar, baixar o artefato `relatorio-imperio-digital-pro-19-agentes`.

## Arquivos produzidos
- `relatorio-agentes.md`: relatório consolidado.
- `agente-01.md` até os agentes selecionados: entregas individuais.
- `auditoria.md`: revisão independente com bloqueadores e checklist.
- `status-execucao.txt`: resumo técnico da execução.

## Padrão de qualidade
Cada especialista deve apresentar diagnóstico, plano executável, entregáveis, dependências, riscos e critérios de aceite. Deve separar fatos fornecidos, hipóteses e recomendações. A auditoria procura contradições, lacunas, custos, riscos de privacidade e promessas sem evidência. A síntese executiva transforma os resultados em prioridades.

## Limites reais
- O workflow é iniciado manualmente; não trabalha 24/7.
- Ele produz análises, código/textos e planos, mas não publica em redes sociais, não envia mensagens, não cria vendas, não configura checkout e não altera contas externas.
- A equipe não pode inventar pesquisa de mercado, depoimentos, vendas, métricas ou testes.
- Toda saída deve ser revisada por uma pessoa antes de publicar, cobrar, contatar clientes ou tomar decisões importantes.
- Não inclua dados pessoais de clientes, senhas, tokens, códigos de autenticação ou informações bancárias nas tarefas.
