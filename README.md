# Dashboard-e-Controle-Financeiro-Excel-Power-BI

Projeto completo de gestão financeira composto pela estruturação da **planilha de controle financeiro**
e pelo painel interativo em **Power BI** para acompanhar vendas líquidas por operador,
previsibilidade de recebimentos e pagamento de insumos e despesas.

**Estruturação da Base (Excel)**
Desenvolvi do zero a planilha de controle financeiro para registrar e organizar
as movimentações de fechamento de caixa por operador, formas de pagamento,
contas a receber e lançamentos de despesas operacionais.

**Vendas e Operadores**
Exibe o valor total líquido vendido individualmente por cada operador de caixa,
permitindo acompanhar o desempenho comercial e a participação de cada um no faturamento.

**Recebimentos e Liquidez**
Cruza por forma de pagamento o valor vendido, o que já entrou e o previsto no dia.
Calcula o **% Recebido sobre Vendido** (conversão imediata em caixa)
e o **Índice Vendido sobre Recebido** (proporção vendida em relação ao valor já liquidado).

**Despesas e Fluxo Diário**
Detalha os insumos e despesas pagas por categoria (pessoal, insumos, bebidas, aluguel),
ajustando-se dinamicamente à data filtrada. Na base, apresenta a evolução diária
comparando quanto entrou no dia, quanto foi vendido e quanto ainda se espera receber.

**Tecnologias e Modelagem**
Integrado ao **Excel** como fonte de dados, utilizando **Power Query** para tratamento
e relacionamento das bases e medidas em **DAX** para cálculos temporais,
índices percentuais e filtragem dinâmica entre datas.
