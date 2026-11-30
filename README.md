<div align="center">

```
██████╗ ██████╗ ██╗   ██╗
██╔══██╗██╔══██╗██║   ██║
██████╔╝██║  ██║██║   ██║
██╔═══╝ ██║  ██║╚██╗ ██╔╝
██║     ██████╔╝ ╚████╔╝ 
╚═╝     ╚═════╝   ╚═══╝  
```

# 🌽 `AGRO_PDV://` Terminal de Vendas da Feira

**Caixa de feira livre rodando direto no terminal.**
*Registra a venda. Soma o total. Calcula o troco.*

![Python](https://img.shields.io/badge/PYTHON-3.x-00fff7?style=for-the-badge&logo=python&logoColor=00fff7&labelColor=0d0221)
![Status](https://img.shields.io/badge/STATUS-ONLINE-39ff14?style=for-the-badge&labelColor=0d0221)
![Projeto](https://img.shields.io/badge/PROJETO-04-ff00c8?style=for-the-badge&labelColor=0d0221)

</div>

---

## `> SOBRE`

Sistema em **Python** que simula o caixa de um pequeno produtor da **agricultura familiar**. Vende **macaxeira, feijão de corda, queijo coalho e rapadura** sem planilha e sem complicação.

> 🎓 Projeto da disciplina **Introdução à Programação (IP)** · UAST/UFRPE

---

## `> FUNCIONALIDADES`

| Módulo | O que faz |
|:--|:--|
| 🟦 **ABRIR CAIXA** | Carrega o catálogo de produtos com preços |
| 🟪 **CARRINHO** | Você digita produto + quantidade, ele calcula o subtotal |
| 🟩 **CHECKOUT** | Soma tudo, recebe o pagamento e devolve o troco |

---

## `> FLUXO`

```
 [ABRIR CAIXA]
      │
      ▼
 ┌─► produto? ──► "Finalizar" ──► [CHECKOUT] ──► total ──► pago ──► TROCO
 │      │
 │      ▼
 │  quantidade?
 │      │
 └── [+ carrinho]
```

---

## `> SOB O CAPÔ`

| Conceito | Uso no projeto |
|:--|:--|
| `dict` | Catálogo (produto → preço) e carrinho de compras |
| `while` | Mantém o caixa aberto até digitar `Finalizar` |
| `f-string` | Formata dinheiro: `f"R$ {valor:.2f}"` |

---

## `> EXECUTAR`

Requer [Python 3](https://www.python.org/downloads/).

```bash
git clone <url-do-repositorio>
cd <nome-da-pasta>
python main.py
```

---

## `> DEMO`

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

## `> ERROS TRATADOS`

- ⚠️ **Produto inexistente** → avisa e pede de novo
- ⚠️ **Pagamento insuficiente** → informa quanto falta

---

## `> PRÓXIMAS ATUALIZAÇÕES`

- [ ] Remover itens do carrinho
- [ ] Salvar histórico de vendas em arquivo
- [ ] Controle de estoque
- [ ] Cadastro de novos produtos

---

## `> CREW`

| Dev |
|:--|
| Eduardo Moraes |
| Antonio Salatiel |
| Amanda Vieira |
| Thyago Silva |

**Sistemas de Informação** · IP – Introdução à Programação · **UAST – UFRPE, 2026**

<div align="center">

`// FIM DA TRANSMISSÃO //`

</div>
