# Matriz de Qualidade — IMPÉRIO DIGITAL PRO

Esta matriz define quando uma entrega está pronta para revisão humana. O relatório de IA não é prova de execução.

## Escala de avaliação
Cada dimensão recebe nota de 0 a 4:
- 0 — ausente ou incorreto
- 1 — fraco, com lacunas graves
- 2 — parcialmente adequado; precisa de correções
- 3 — bom; atende ao objetivo e possui evidências razoáveis
- 4 — excelente; completo, claro, testado e documentado

## Dimensões obrigatórias
| Dimensão | Pergunta de auditoria | Evidência esperada |
|---|---|---|
| Adequação | Resolve o problema solicitado? | Requisitos mapeados para entregas |
| Precisão | Os fatos e cálculos estão corretos? | Fontes, premissas e recálculos |
| Aplicabilidade | Uma pessoa iniciante consegue usar? | Passos claros e exemplos |
| Completude | Faltam partes essenciais? | Checklist de requisitos |
| Testabilidade | É possível verificar o resultado? | Casos de teste e resultado esperado |
| Segurança | Protege dados, contas e usuários? | Revisão de permissões e riscos |
| Viabilidade | Cabe no orçamento e nas ferramentas disponíveis? | Custos conhecidos e dependências |
| Transparência | Distingue feito, sugerido e não verificado? | Status e evidências |
| Manutenção | Outra pessoa consegue atualizar? | Documentação e versão |
| Experiência | É claro e acessível no celular? | Teste de leitura e navegação |

## Regras de aprovação
- Nota abaixo de 2 em precisão, segurança ou transparência: REPROVADO.
- Qualquer risco crítico sem mitigação: BLOQUEADO.
- Nota média menor que 3: precisa de revisão.
- Nota média igual ou maior que 3, sem bloqueadores: pronto para revisão humana, não automaticamente publicado.
- Nunca transformar uma nota gerada por IA em certificação independente.

## Severidade dos defeitos
- P0 — crítico: risco de segurança, perda de dados, cobrança indevida ou informação gravemente enganosa.
- P1 — alto: função central quebrada, fórmula errada ou entrega impossível de usar.
- P2 — médio: instrução confusa, link secundário quebrado ou problema de compatibilidade.
- P3 — baixo: melhoria visual, estilo ou conveniência.

## Casos mínimos para planilhas
Testar células vazias, zero, valores negativos quando aplicável, limites altos, entradas inválidas, arredondamento, fórmulas copiadas e visualização no celular. Registrar valor de entrada, resultado esperado e resultado observado.

## Casos mínimos para páginas e ferramentas
Testar celular, desktop quando disponível, links, formulários, validação, estados vazios, mensagens de erro, acessibilidade básica e privacidade. Não inserir dados reais de clientes nos testes.

## Relatório do Guardião
O auditor deve entregar:
1. Escopo avaliado e versão.
2. Critérios testados.
3. Evidências efetivamente observadas.
4. Defeitos por severidade.
5. Correções necessárias.
6. Itens não testados e motivo.
7. Veredito: reprovado, revisão necessária ou pronto para revisão humana.
