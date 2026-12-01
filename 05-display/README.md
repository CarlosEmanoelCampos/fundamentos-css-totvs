
# 🧱 05 — Display: Block e Inline

## 📌 O que é a propriedade Display?

A propriedade `display` define como um elemento HTML será exibido e como ocupará espaço na página.

## 1. Display Block

Os elementos com `display: block`:

- Ocupam toda a largura disponível por padrão.
- Começam em uma nova linha.
- Permitem definir largura (`width`) e altura (`height`).

Exemplos de elementos que possuem comportamento block por padrão:

- `div`
- `p`
- `h1`

Exemplo:

```css
.bloco {
    display: block;
    width: 200px;
    height: 100px;
}
```

## 2. Display Inline

Os elementos com `display: inline`:

- Ocupam apenas o espaço necessário para o conteúdo.
- Não começam em uma nova linha.
- Não permitem controlar `width` e `height` da mesma forma que elementos block.

Exemplos:

- `span`
- `a`
- `strong`

Exemplo:

```css
.texto {
    display: inline;
    color: blue;
}
```

## 3. Display Inline-block

O `inline-block` combina características dos dois comportamentos:

- Não começa em uma nova linha.
- Permite definir largura e altura.
- Pode ficar ao lado de outros elementos.

Exemplo:

```css
.caixa {
    display: inline-block;
    width: 150px;
    height: 100px;
}
```

## 📊 Comparação

| Característica | Block | Inline | Inline-block |
|---|---|---|---|
| Nova linha | Sim | Não | Não |
| Ocupa largura disponível | Sim, por padrão | Não | Não |
| Permite width e height | Sim | Não, da mesma forma | Sim |

## 📝 Resumo

A propriedade `display` controla o comportamento visual dos elementos HTML.

- `block`: ocupa uma linha.
- `inline`: permanece na mesma linha e ocupa o espaço necessário.
- `inline-block`: permanece na mesma linha, mas permite definir largura e altura.
