# Ativar a autonomia dos 10 agentes

## O que foi implementado
O workflow `.github/workflows/agentes-ia.yml` executa uma equipe de agentes de IA em sequência, passando o resultado de cada função para a seguinte e produzindo um relatório Markdown para baixar. Ele usa a API da OpenAI e o modelo `gpt-4.1-mini`.

## Requisito indispensável
É necessário ter uma chave de API válida e faturamento/API habilitados em uma conta OpenAI. A API pode gerar custos por uso e não é incluída automaticamente em uma assinatura ChatGPT. Como o responsável pela conta e pelos pagamentos precisa cumprir os requisitos de idade e os termos aplicáveis, peça a um responsável adulto para criar/configurar essa parte e supervisionar os gastos. Não compartilhe a chave no chat, em arquivos públicos ou no código.

## Configuração pelo celular
1. Abra o repositório: https://github.com/Garotodochocolate/vemdezap
2. Entre em **Settings** (Configurações).
3. Abra **Secrets and variables** > **Actions**.
4. Toque em **New repository secret**.
5. Nome: `OPENAI_API_KEY`. Valor: a chave criada pelo responsável adulto no painel oficial da OpenAI. Salve.
6. Abra a aba **Actions** do repositório.
7. Selecione **Central de Agentes IA** > **Run workflow**.
8. Escreva a tarefa e escolha o modo. Execute.
9. Ao terminar, abra a execução concluída e baixe o artefato `relatorio-império-digital-pro`.

## Modos
- `equipe-completa`: passa pelos 10 agentes.
- `estrategia-e-vendas`: estratégia, pesquisa, marketing, vendas, qualidade e conformidade.
- `produto-e-planilhas`: produto, planilhas, tecnologia, qualidade e conformidade.
- `marketing`: pesquisa, marketing, vendas, qualidade e conformidade.

## Limites honestos
- A execução é iniciada manualmente pela aba Actions; não fica trabalhando 24 horas em segundo plano.
- Os agentes são chamadas sequenciais ao modelo, não dez pessoas nem dez contas independentes.
- O relatório é uma proposta de trabalho; uma pessoa deve revisar antes de publicar, gastar dinheiro, contactar clientes ou alterar sistemas.
- Não há integração automática com Kiwify, Shopify, WhatsApp ou Instagram neste workflow.
- Nunca coloque tokens, senhas, dados de clientes ou informações bancárias nos prompts.
