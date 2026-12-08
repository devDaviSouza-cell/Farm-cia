# Controle Inteligente de Validade — Farmácia São João (simulação)

Protótipo acadêmico de um sistema de controle de validade de **alimentos e cosméticos** em farmácia, com dados fictícios. Não é um sistema de gestão de medicamentos e não usa o logotipo oficial da Farmácia São João.

## Funcionalidades
- Dashboard com indicadores e gráfico de lotes por situação
- Produtos e lotes (um produto pode ter vários lotes, cada um com sua validade)
- Cadastro de entrada, com validação de campos e datas
- Prevenção de perdas: lotes ordenados do vencimento mais próximo ao mais distante, com indicador de urgência
- Quebras e avarias
- Configurações: período de alerta (padrão 90 dias) e restauração dos dados de demonstração

Os dias restantes usam a data do computador. Os cadastros ficam salvos no navegador (localStorage).

## Como usar
Acesse o link do site publicado ou baixe o `index.html` e abra com duplo clique.

## Publicado com GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → branch `main`, pasta `/ (root)`.
