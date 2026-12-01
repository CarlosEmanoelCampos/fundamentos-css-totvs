
# 🎨 03 — Cores e tipografia

## 📌 Cores no CSS

O CSS permite definir cores para textos, fundos, bordas e outros elementos de uma página.

Existem diferentes formas de representar cores:

### 1. Nome das cores

Podemos utilizar nomes de cores já reconhecidos pelo CSS.

```css
h1 {
    color: blue;
}
```

### 2. RGB

O RGB representa as cores por meio de três valores: vermelho (Red), verde (Green) e azul (Blue).

```css
p {
    color: rgb(255, 0, 0);
}
```

### 3. RGBA

O RGBA funciona como o RGB, mas adiciona um quarto valor que representa a transparência (Alpha).

```css
div {
    background-color: rgba(0, 0, 255, 0.5);
}
```

### 4. HSLA

O HSLA representa cores por meio de:

- Hue: tonalidade.
- Saturation: saturação.
- Lightness: luminosidade.
- Alpha: transparência.

```css
h2 {
    color: hsla(120, 100%, 50%, 1);
}
```

## 🔤 Tipografia no CSS

A tipografia permite personalizar a aparência dos textos de uma página.

Algumas propriedades importantes:

- `font-family`: define a família da fonte.
- `font-size`: define o tamanho do texto.
- `font-weight`: define a espessura da fonte.
- `text-align`: define o alinhamento do texto.
- `text-decoration`: adiciona ou remove decorações do texto.

Exemplo:

```css
h1 {
    font-family: Arial, sans-serif;
    font-size: 32px;
    font-weight: bold;
    text-align: center;
}
```

## 🔠 Google Fonts

O Google Fonts permite utilizar diferentes fontes em projetos web.

Podemos importar fontes utilizando um link no HTML ou uma declaração `@import` no CSS.

Exemplo utilizando `@import`:

```css
@import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');

body {
    font-family: 'Roboto', sans-serif;
}
```

## 📏 Unidades de medida

Duas unidades bastante utilizadas para definir tamanhos de texto são:

- `px`: representa pixels.
- `rem`: utiliza como referência o tamanho da fonte do elemento raiz (`html`).

Exemplo:

```css
h1 {
    font-size: 2rem;
}

p {
    font-size: 16px;
}
```

## 📝 Resumo

O CSS permite personalizar cores e textos utilizando diferentes formatos e propriedades. Também podemos utilizar fontes externas, como as disponibilizadas pelo Google Fonts, para melhorar a aparência e a identidade visual das páginas.
