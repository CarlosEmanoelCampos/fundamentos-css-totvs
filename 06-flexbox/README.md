
# 📐 06 — Flexbox

## 📌 O que é Flexbox?

Flexbox (Flexible Box Layout) é um modelo de layout do CSS utilizado para organizar elementos em linhas ou colunas, facilitando o alinhamento e a distribuição de espaços.

Para ativar o Flexbox, utilizamos:

```css
.container {
    display: flex;
}
```

## ↔️ Direção dos elementos — flex-direction

Define a direção em que os elementos serão organizados.

- `row`: organiza os elementos em uma linha (padrão).
- `row-reverse`: organiza em uma linha, mas em ordem inversa.
- `column`: organiza os elementos em uma coluna.
- `column-reverse`: organiza em uma coluna, em ordem inversa.

```css
.container {
    display: flex;
    flex-direction: row;
}
```

## 📍 Alinhamento — justify-content

Controla a distribuição dos elementos no eixo principal.

Principais valores:

- `flex-start`: início.
- `flex-end`: final.
- `center`: centro.
- `space-between`: espaço entre os elementos.
- `space-around`: espaço ao redor dos elementos.
- `space-evenly`: espaços iguais entre e ao redor dos elementos.

```css
.container {
    display: flex;
    justify-content: center;
}
```

## 📏 Alinhamento — align-items

Controla o alinhamento dos elementos no eixo transversal.

Valores comuns:

- `flex-start`
- `flex-end`
- `center`
- `stretch`
- `baseline`

```css
.container {
    display: flex;
    align-items: center;
}
```

## 🔄 Quebra de linha — flex-wrap

Define se os elementos podem passar para a próxima linha quando não existe espaço suficiente.

- `nowrap`: não permite quebra (padrão).
- `wrap`: permite quebra.
- `wrap-reverse`: permite quebra em ordem inversa.

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

## 📦 Alinhamento de várias linhas — align-content

Controla a distribuição das linhas quando existe espaço disponível no eixo transversal.

Exemplo:

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
}
```

## 📈 Flex-grow, flex-shrink e flex-basis

Essas propriedades controlam como os elementos flexíveis ocupam e distribuem o espaço.

- `flex-grow`: define quanto um elemento pode crescer.
- `flex-shrink`: define quanto um elemento pode encolher.
- `flex-basis`: define o tamanho inicial do elemento.

Também podemos utilizar a propriedade abreviada `flex`:

```css
.item {
    flex: 1 1 200px;
}
```

Nesse exemplo:
- `1`: permite crescer.
- `1`: permite encolher.
- `200px`: tamanho inicial.

## 🔢 Ordem dos elementos — order

A propriedade `order` altera a ordem visual dos elementos dentro de um container Flexbox.

```css
.item1 {
    order: 2;
}

.item2 {
    order: 1;
}
```

O elemento com menor valor de `order` aparece primeiro. O valor padrão é `0`.

Essa propriedade altera apenas a ordem visual, não a ordem original dos elementos no HTML.

## 📝 Resumo

O Flexbox facilita a criação de layouts organizados e flexíveis.

Com ele podemos:
- Organizar elementos em linhas ou colunas.
- Alinhar e distribuir espaços.
- Permitir que elementos quebrem para outras linhas.
- Controlar o crescimento e a redução dos elementos.
- Alterar a ordem visual dos itens.
