# Snack Bar System (Sistema de Lanchonete)

[English](README.md)

Sistema de linha de comando pra gerenciar uma lanchonete: cadastro de produtos, controle de estoque, pedidos e relatórios de vendas. Feito em Python puro (só biblioteca padrão), com os dados salvos em um arquivo JSON.

> Trabalho escolar da turma 1C2 da **ETEC Vasco Antonio Venchiarutti** (técnico em Desenvolvimento de Sistemas).

## Funcionalidades

**Básicas**

- Cadastrar produtos (código, nome, preço e quantidade em estoque)
- Listar todos os produtos
- Fazer pedidos, com baixa automática no estoque
- Ver o histórico de pedidos

**Extras**

- Buscar produto pelo nome (trecho do nome, sem diferenciar maiúsculas)
- Atualizar o preço de um produto
- Remover produto (com confirmação)
- Relatório de vendas: total de pedidos, itens vendidos e faturamento
- Produto mais vendido
- Total vendido hoje
- Exportar pedidos para CSV
- Backup do arquivo de dados com data e hora

## Validações

- Códigos de produto repetidos são recusados
- Preço ou quantidade inválidos cancelam a operação em vez de travar o programa
- O pedido é bloqueado quando o produto não existe, a quantidade é zero ou negativa, ou o estoque não é suficiente
- Remover um produto exige confirmação explícita

## Requisitos

- **Python 3.10 ou mais novo** (o menu usa `match/case`)
- Nenhuma dependência externa

## Como rodar

```bash
git clone https://github.com/etecvav26-1C2-03/snack-bar.git
cd snack-bar
python main.py
```

Na primeira vez, o arquivo `snack_bar_data.json` é criado sozinho.

## Menu

```
===== SNACK BAR SYSTEM =====
1  - Register product
2  - List products
3  - Make order
4  - View orders history
5  - Search product by name
6  - Update product price
7  - Remove product
8  - Sales report
9  - Best-selling product
10 - Total sold today
11 - Export report to CSV
12 - Backup data file
0  - Exit
```

O menu do programa é em inglês. Detalhes dos arquivos gerados estão no [README em inglês](README.md).

## Créditos

- Felipe Barbosa Santos
- TODO: conferir se mais alguém participou deste projeto.
