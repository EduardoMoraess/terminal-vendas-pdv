<div align="center">

<img src="assets/banner.svg" alt="AGRO_PDV - Terminal de Vendas para Agricultura Familiar" width="100%">

<br>

![Python](https://img.shields.io/badge/PYTHON-3.x-00fff7?style=for-the-badge&logo=python&logoColor=00fff7&labelColor=0d0221)
![Status](https://img.shields.io/badge/STATUS-CONCLUÍDO-39ff14?style=for-the-badge&labelColor=0d0221)
![UFRPE](https://img.shields.io/badge/UAST-UFRPE-ff00c8?style=for-the-badge&labelColor=0d0221)

**Um caixa de feira livre que roda no terminal: registra a venda, soma o total e calcula o troco.**

[Visão geral](#-visão-geral) •
[Como funciona](#-como-funciona) •
[Executar](#-executar) •
[Demo](#-demo) •
[Equipe](#-equipe)

</div>

---

## 🧠 Visão geral

Pequenos produtores da agricultura familiar vendem **macaxeira, feijão de corda, queijo coalho e rapadura** e precisam de uma forma rápida de fechar a conta. O **AGRO_PDV** faz isso em três passos:

| | Etapa | O que acontece |
|:-:|:--|:--|
| **1** | 🟦 **Abrir caixa** | Carrega o catálogo com os produtos e preços |
| **2** | 🟪 **Montar carrinho** | Informa produto e quantidade, e o subtotal é calculado na hora |
| **3** | 🟩 **Fechar venda** | Soma o total, recebe o pagamento e devolve o troco |

> 🎓 Projeto da disciplina **Introdução à Programação (IP)** · Sistemas de Informação · UAST/UFRPE

---

## ⚙️ Como funciona

```mermaid
flowchart LR
    A([Abrir caixa]) --> B[/Produto/]
    B -->|Finalizar| E[Somar total]
    B -->|Produto válido| C[/Quantidade/]
    C --> D[Subtotal → Carrinho]
    D --> B
    E --> F[/Valor pago/]
    F -->|Suficiente| G([Troco])
    F -->|Insuficiente| H[Avisa quanto falta]
    H --> F
```

**Conceitos de programação usados:**

| Conceito | Papel no projeto |
|:--|:--|
| `dict` | Guarda o catálogo (produto → preço) e o carrinho |
| `while` | Mantém o caixa aberto até digitar `Finalizar` |
| `f-string` | Formata dinheiro, ex.: `f"R$ {valor:.2f}"` |

**Erros tratados:** produto fora do catálogo (pede de novo) e pagamento insuficiente (informa quanto falta).

---

## ▶️ Executar

Precisa apenas do [Python 3](https://www.python.org/downloads/).

```bash
git clone <url-do-repositorio>
cd <nome-da-pasta>
python main.py
```

---

## 🎬 Demo

<div align="center">
<img src="assets/demo.svg" alt="Demonstração do PDV rodando no terminal" width="100%">
</div>

---

## 🚀 Próximos passos

- [ ] Remover itens do carrinho
- [ ] Salvar histórico de vendas em arquivo
- [ ] Controle de estoque
- [ ] Cadastro de novos produtos pelo produtor

---

## 👥 Equipe

| Nome |
|:--|
| Eduardo Moraes |
| Antonio Salatiel |
| Amanda Vieira |
| Thyago Silva |

<div align="center">

**UAST – UFRPE · 2026**

</div>
