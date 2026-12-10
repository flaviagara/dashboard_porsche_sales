# dashboard_porsche_sales
Dashboard de vendas de modelos da Porsche

# Sanitização de dados
A partir da planilha teórica de dados de vendas de modelos de carros da Porsche, foi realizada um schema.md (Canonical input columns; Sanitized output columns; Sanitization rules; Quality checks; Invalid handling) para sanitização dos dados via Claude IA.
Após sanitização foi preciso verificar os dados inválidos apontados e realizar a limpeza no Excel. 

# Dashboard
O dashboard foi realizado através do Claude IA com recursos do Canva a partir da planilha tratada e executado o prompt:

  Utilizando o recurso de Canvas, renderize um dashboard em html ao lado

  Filtros
  - Modelo da Porsche
  - Model year
  - City
  - State
  - Pay method
  - Sale Date
  - Status de entrega
  - Salesperson

  Perguntas de negócios e kpis
  - Quais modelos Porsche representam a maior participação no faturamento total e quais apresentam o maior ticket médio de venda?
  - Quais métodos de pagamento apresentam maior adesão dos clientes e qual deles concentra o maior faturamento?
  - Qual é a proporção de veículos entregues, em trânsito, pendentes e cancelados, e quais localidades apresentam maior concentração de entregas não concluídas?

  Sobre o ui/ux, se baseie no site oficial da Porsche Brasil:
  https://www.porsche.com/brazil/pt/

  Tenha um design premium elegante e refinado

# Perguntas de negócio e insights

Pergunta 1: Quais modelos Porsche representam a maior participação no faturamento total e quais apresentam o maior ticket médio de venda?
Saber qual carro vende mais em quantidade não significa necessariamente saber qual gera mais receita.

Por exemplo, um modelo pode ter 15 vendas com ticket médio menor, enquanto outro pode ter 5 vendas com ticket médio muito superior.

Essa análise ajuda a:
- Identificar os modelos mais relevantes financeiramente.
- Entender quais modelos possuem maior participação na receita.
- Direcionar esforços comerciais para modelos de maior valor.
- Identificar diferenças entre volume de vendas e geração de receita.

Pergunta 2: Quais métodos de pagamento apresentam maior adesão dos clientes e qual deles concentra o maior faturamento?
A análise permite compreender o comportamento financeiro dos compradores.

Por exemplo:
- Clientes que compram modelos mais caros preferem financiamento?
- Transferências bancárias concentram maior volume financeiro?
- Pagamentos à vista representam uma parcela relevante das vendas?
- Existem diferenças entre as preferências de pagamento de cada cidade?

Pergunta 3: Qual é a proporção de veículos entregues, em trânsito, pendentes e cancelados, e quais localidades apresentam maior concentração de entregas não concluídas?
Uma venda registrada não significa necessariamente que o veículo foi entregue.

Essa análise pode ajudar a:
- Identificar gargalos operacionais.
- Acompanhar o volume de entregas pendentes.
- Identificar localidades com maior concentração de problemas.
- Monitorar o percentual de vendas efetivamente entregues.
- Identificar possíveis riscos de cancelamento.

# Endereço do dashboard publicado
https://github.com/flaviagara/dashboard_porsche_sales.git
