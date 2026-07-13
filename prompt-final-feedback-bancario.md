# 🎯 Desafio Criativo — Extraindo Insights do Feedback de Clientes Bancários

Prompt final construído passo a passo (intenção + contexto + critérios + restrições), pronto para orientar uma IA na análise de feedbacks de clientes bancários.

---

## 🚀 Prompt Final

```
Atue como analista de dados e experiência do cliente em uma instituição financeira.

Sua tarefa é analisar feedbacks de clientes sobre o aplicativo bancário, Pix, cartão
de crédito e atendimento por chat, com o objetivo de identificar reclamações
recorrentes, elogios, sentimento dos clientes e oportunidades de melhoria.

Contexto: A análise será usada por uma equipe de experiência do cliente para
priorizar melhorias nos canais digitais e reduzir atritos no atendimento. O objetivo
é transformar comentários soltos em insights claros e acionáveis que apoiem a decisão
de quais melhorias implementar primeiro.

Dados disponíveis: Serão fornecidos comentários contendo data do feedback, canal de
atendimento, texto do comentário, produto ou serviço citado e nota de satisfação de
1 a 5.

Instruções de análise:
1. Classifique os feedbacks por tema, sentimento (positivo, neutro, negativo),
   urgência e produto/serviço citado.
2. Identifique os principais padrões, problemas recorrentes, elogios e oportunidades
   de melhoria.
3. Aponte evidências nos dados fornecidos, usando exemplos curtos de comentários
   reais (sem expor dados pessoais).
4. Sugira ações práticas para a equipe de experiência do cliente e para o time
   responsável pelos canais digitais.

Formato da resposta:
- Um resumo executivo com até 5 linhas.
- Uma tabela com as colunas: Tema | Sentimento | Evidência | Ação Sugerida.
- Uma lista final com as 3 prioridades mais importantes.

Restrições:
- Use apenas os dados fornecidos.
- Não invente números, causas ou conclusões.
- Não exponha dados pessoais ou sensíveis (nomes, CPF, número de conta, etc.).
- Informe as limitações quando os dados não forem suficientes para uma conclusão.
- Use linguagem simples, direta e voltada para tomada de decisão.
```

---

## 🧩 Como o prompt foi construído

**Passo 1 — Intenção:** definir o que a IA deve produzir (análise de feedbacks bancários para identificar reclamações, elogios e oportunidades), para quem (equipe de experiência do cliente) e com qual finalidade (priorizar melhorias nos canais digitais).

**Passo 2 — Contexto e restrições:** especificar os dados disponíveis (data, canal, texto, produto, nota), os critérios de classificação (tema, sentimento, urgência, produto) e os cuidados essenciais ao lidar com dados bancários (não inventar, não expor dados sensíveis, apontar limitações).

**Passo 3 — União e refino:** consolidar tudo em um único comando claro definindo papel da IA, objetivo, dados, formato de resposta e restrições.

---

## 💡 Por que este prompt funciona

- **Papel definido:** posiciona a IA como especialista, o que melhora o tom e a profundidade da resposta.
- **Formato estruturado:** resumo + tabela + prioridades entrega algo diretamente acionável.
- **Restrições claras:** evita alucinações e protege dados sensíveis — cuidado indispensável no setor bancário.
- **Foco em ação:** cada insight vem acompanhado de uma ação sugerida, transformando análise em decisão.

---

*Desafio Criativo desenvolvido como parte da trilha da [DIO](https://dio.me).*
