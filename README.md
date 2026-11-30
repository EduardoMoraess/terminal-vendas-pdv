<div align="center">

# 🌽 AgroPDV

**Terminal de Vendas para Feira da Agricultura Familiar**

Registra a venda, soma o total e calcula o troco, direto no terminal.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow?style=flat-square)
![Licença](https://img.shields.io/badge/Projeto-Acadêmico-blue?style=flat-square)

</div>

---

## Sobre

Sistema em **Python** que simula o caixa de um pequeno produtor da agricultura familiar. Permite vender macaxeira, feijão de corda, queijo coalho e rapadura sem planilhas e sem complicação.

> Projeto da disciplina **Introdução à Programação (IP)** · UAST/UFRPE

---

## Funcionalidades

| Módulo | Descrição |
|:--|:--|
| **Abrir caixa** | Carrega o catálogo de produtos com seus preços |
| **Carrinho** | Recebe produto e quantidade e calcula o subtotal |
| **Checkout** | Soma o total, recebe o pagamento e devolve o troco |

---

## Fluxo

```
[Abrir caixa]
      │
      ▼
 ┌─► Produto? ──► "Finalizar" ──► [Checkout] ──► Total ──► Pago ──► Troco
 │      │
 │      ▼
 │  Quantidade?
 │      │
 └── [Adicionar ao carrinho]
```

---

## Conceitos Aplicados

| Conceito | Uso no projeto |
|:--|:--|
| `dict` | Catálogo (produto → preço) e carrinho de compras |
| `while` | Mantém o caixa aberto até digitar `Finalizar` |
| `f-string` | Formatação monetária: `f"R$ {valor:.2f}"` |

---

## Como Executar

**Requisito:** [Python 3](https://www.python.org/downloads/)

```bash
git clone <url-do-repositorio>
cd <nome-da-pasta>
python main.py
```

---

## Exemplo de Uso

```
=== PDV // FEIRA DA AGRICULTURA FAMILIAR ===

Produto (ou 'Finalizar'): Macaxeira
Quantidade: 2
[+] Adicionado! Subtotal: R$ 9.00

Produto (ou 'Finalizar'): Finalizar

Total da compra: R$ 9.00
Valor pago: R$ 50.00
Troco: R$ 41.00
```

---

## Tratamento de Erros

- **Produto inexistente:** exibe aviso e solicita novamente
- **Pagamento insuficiente:** informa o valor que falta

---

## Roadmap

- [ ] Remover itens do carrinho
- [ ] Salvar histórico de vendas em arquivo
- [ ] Controle de estoque
- [ ] Cadastro de novos produtos

---

## Equipe

| Desenvolvedores |
|:--|
| Eduardo Moraes |
| Antonio Salatiel |
| Amanda Vieira |
| Thyago Silva |

**Bacharelado em Sistemas de Informação** · UAST – UFRPE · 2026
