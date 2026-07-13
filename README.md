# 📊 Miniguia de Estudos com NotebookLM — Fundamentos de SQL e Análise de Dados

> Caderno temático construído com Inteligência Artificial (NotebookLM) como ferramenta de aprendizagem ativa, unindo curadoria de fontes, engenharia de prompts e organização do conhecimento.

---

## 🎯 Contexto e Objetivos

Estou em transição de carreira para a área de **dados**, mirando vagas como **Analista de Dados / BI**. O SQL é uma competência-base para essas funções, então escolhi este tema para consolidar meu aprendizado de forma estruturada.

Este caderno temático foi criado no **NotebookLM** para transformar material bruto (documentações, tutoriais e artigos) em um guia de estudo objetivo e reutilizável.

**Objetivos de estudo:**

- Compreender os fundamentos de SQL: comandos DML, DDL e a ordem lógica de execução de uma query.
- Dominar `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY` e os principais `JOINs`.
- Entender funções de agregação e window functions (nível intermediário).
- Construir um material de revisão rápido para reforço antes de entrevistas e testes técnicos.

---

## 📚 Curadoria de Fontes

Fontes abertas selecionadas e carregadas no NotebookLM (3 a 5 fontes):

| # | Fonte | Tipo | Link |
|---|-------|------|------|
| 1 | Documentação oficial do PostgreSQL — Tutorial | Web/HTML | https://www.postgresql.org/docs/current/tutorial.html |
| 2 | Mode Analytics — SQL Tutorial | Web/HTML | https://mode.com/sql-tutorial |
| 3 | SQLBolt — Learn SQL with interactive exercises | Web/HTML | https://sqlbolt.com |
| 4 | W3Schools — SQL Reference | Web/HTML | https://www.w3schools.com/sql/ |
| 5 | Khan Academy — Intro to SQL (PDF/transcrições) | PDF/Texto | https://www.khanacademy.org/computing/computer-programming/sql |

> 💡 *Dica de curadoria:* priorizei fontes oficiais e didáticas, evitando conteúdo desatualizado ou de baixa qualidade. Isso melhora bastante a precisão das respostas do NotebookLM, já que ele responde com base nas fontes que você fornece.

---

## 🧪 Engenharia de Prompts e "Cicatrizes"

Documentação do raciocínio por trás dos resultados — incluindo os prompts que funcionaram, os que falharam e o troubleshooting.

### Prompt 1 — Resumo estruturado
**Prompt testado:**
> "Com base nas fontes, crie um resumo estruturado sobre os principais comandos SQL, dividido em DDL, DML e DQL. Use tópicos e dê um exemplo de código para cada comando."

**Resultado:** Excelente. Trouxe a divisão correta com exemplos.
**Cicatriz:** Na primeira tentativa pedi só "resuma SQL" e a resposta veio genérica e longa demais. **Aprendizado:** especificar a *estrutura* (DDL/DML/DQL) e o *formato* (tópicos + exemplo) melhora muito o resultado.

---

### Prompt 2 — Diferenciar conceitos que costumam confundir
**Prompt testado:**
> "Explique a diferença entre WHERE e HAVING em SQL. Mostre um exemplo prático de cada um e explique por que não se pode usar funções de agregação no WHERE."

**Resultado:** Ótimo. A explicação sobre a ordem de execução (WHERE filtra antes do GROUP BY; HAVING filtra depois) foi o insight mais valioso.
**Cicatriz:** Precisei reforçar "explique *por que*" — sem isso, a IA só listava a diferença sem o raciocínio conceitual.

---

### Prompt 3 — Few-shot para padronizar a saída
**Prompt testado:**
> "Para cada tipo de JOIN, siga este formato:
> **Tipo:** [nome]
> **O que retorna:** [descrição em 1 linha]
> **Exemplo:** [código]
> Agora faça isso para INNER, LEFT, RIGHT e FULL JOIN."

**Resultado:** A técnica *few-shot* (dar o formato como exemplo) forçou uma saída padronizada e limpa para todos os JOINs.
**Cicatriz:** Sem o modelo de formato, cada JOIN vinha com um nível de detalhe diferente, dificultando a comparação.

---

### Prompt 4 — Chain of Thought para exercícios
**Prompt testado:**
> "Explique passo a passo como escrever uma query que retorne os 5 clientes com maior valor total de compras. Detalhe seu raciocínio antes de mostrar a query final."

**Resultado:** O pedido de "passo a passo" (Chain of Thought) fez a IA explicar a lógica — agrupar por cliente, somar, ordenar decrescente e limitar — antes de entregar o código, o que ajudou muito no entendimento.
**Cicatriz:** Sem pedir o raciocínio explícito, a IA entregava só a query pronta, o que ensina menos.

---

### ⚠️ Troubleshooting geral
- **Respostas genéricas:** resolvido especificando formato de saída e restrições.
- **Respostas longas demais:** resolvido pedindo "em no máximo X tópicos" ou "de forma concisa".
- **IA "inventando" além das fontes:** o NotebookLM tende a se ancorar nas fontes; quando a resposta parecia genérica, pedia explicitamente "com base nas fontes carregadas" e citava melhor.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumos Estruturados

**Categorias de comandos SQL**
- **DDL (Data Definition Language):** define a estrutura. `CREATE`, `ALTER`, `DROP`.
- **DML (Data Manipulation Language):** manipula os dados. `INSERT`, `UPDATE`, `DELETE`.
- **DQL (Data Query Language):** consulta dados. `SELECT`.

**Ordem lógica de execução de uma query**
`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

> Entender essa ordem explica por que não se pode usar um alias do SELECT no WHERE, ou funções de agregação no WHERE.

**JOINs (resumo)**
- `INNER JOIN`: só as linhas com correspondência em ambas as tabelas.
- `LEFT JOIN`: todas da tabela esquerda + correspondentes da direita (NULL quando não há match).
- `RIGHT JOIN`: o inverso do LEFT.
- `FULL JOIN`: todas as linhas de ambas as tabelas.

---

### 2. Glossário

| Conceito | Definição |
|----------|-----------|
| **Query** | Consulta enviada ao banco para recuperar ou manipular dados. |
| **Chave primária (PK)** | Coluna que identifica unicamente cada registro de uma tabela. |
| **Chave estrangeira (FK)** | Coluna que referencia a PK de outra tabela, criando o relacionamento. |
| **Função de agregação** | Opera sobre um conjunto de linhas retornando um único valor: `SUM`, `AVG`, `COUNT`, `MIN`, `MAX`. |
| **GROUP BY** | Agrupa linhas com os mesmos valores para aplicar agregações. |
| **HAVING** | Filtra grupos *depois* da agregação (diferente do WHERE, que filtra antes). |
| **Window Function** | Função que faz cálculos sobre um conjunto de linhas relacionadas sem colapsá-las em uma só (`ROW_NUMBER`, `RANK`, `OVER`). |
| **Alias** | Apelido temporário dado a uma coluna ou tabela (`AS`). |
| **Índice (Index)** | Estrutura que acelera a busca de dados em uma tabela. |
| **Subquery** | Consulta aninhada dentro de outra consulta. |

---

### 3. Prompts Reutilizáveis para Revisão

Copie e cole no NotebookLM (ou em qualquer IA) para revisar o tema:

```
1. "Crie 5 questões de múltipla escolha sobre JOINs em SQL, com gabarito
    comentado ao final."

2. "Explique a diferença entre [CONCEITO A] e [CONCEITO B] com um exemplo
    prático de código para cada um."

3. "Me dê um exercício prático de SQL nível intermediário envolvendo
    GROUP BY e HAVING. Não mostre a resposta ainda; espere eu tentar."

4. "Revise a query abaixo, aponte erros e sugira melhorias de performance:
    [COLE SUA QUERY]"

5. "Resuma em 5 bullet points os conceitos mais importantes que eu
    preciso saber sobre window functions para uma entrevista de emprego."
```

---

## ✅ Conclusão

Este projeto demonstra o uso do NotebookLM como ferramenta de **aprendizagem ativa**: da curadoria de fontes confiáveis, passando pela engenharia de prompts (com documentação honesta das dificuldades), até a consolidação de um material de estudo reutilizável.

**Principal aprendizado:** a qualidade da resposta de uma IA é diretamente proporcional à qualidade das fontes fornecidas e à clareza do prompt. Especificar *estrutura*, *formato* e *raciocínio* transforma respostas genéricas em material de estudo de verdade.

---

*Projeto desenvolvido como parte do Desafio de Projeto da [DIO](https://dio.me).*
