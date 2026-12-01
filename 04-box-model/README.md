
# 📦 04 — Box Model

## 📌 O que é Box Model?

O Box Model (Modelo de Caixa) é a forma como o CSS representa cada elemento HTML como uma caixa retangular.

Cada caixa é formada por quatro partes:

1. **Content (Conteúdo):** área onde ficam textos, imagens e outros conteúdos.
2. **Padding (Preenchimento):** espaço interno entre o conteúdo e a borda.
3. **Border (Borda):** contorno ao redor do conteúdo e do padding.
4. **Margin (Margem):** espaço externo entre um elemento e outros elementos.
 
 ![Infográfico explicativo do Box Model](./Infográfico%20CSS_%20Modelo%20de%20Caixa.png)

## 📐 Entendendo na prática

Exemplo:

```css
.caixa {
    width: 200px;
    padding: 20px;
    border: 5px solid black;
    margin: 10px;
}
```

Nesse exemplo:

- Conteúdo: 200px.
- Padding: 20px de cada lado.
- Borda: 5px de cada lado.
- Margin: 10px de cada lado.

Com o `box-sizing: content-box`, a largura total será:

200 + 40 + 10 = **250px**.

A margem não está incluída nessa largura.

## ⚙️ Box-sizing

A propriedade `box-sizing` define como a largura e a altura de um elemento são calculadas.

### 1. Content-box

É o comportamento padrão do CSS.

O padding e a borda são adicionados à largura e à altura definidas.

```css
.caixa {
    box-sizing: content-box;
    width: 200px;
}
```

### 2. Border-box

Com `border-box`, o padding e a borda ficam incluídos na largura e na altura definidas.

```css
* {
    box-sizing: border-box;
}
```

Essa configuração é bastante utilizada para facilitar o controle dos tamanhos dos elementos.

## 🧱 Display: Block e Inline

Os elementos HTML podem apresentar comportamentos diferentes na página.

### Block

- Ocupa toda a largura disponível por padrão.
- Começa em uma nova linha.
- Permite definir largura e altura.

Exemplos: `div`, `p` e `h1`.

### Inline

- Ocupa apenas o espaço necessário para o conteúdo.
- Não começa em uma nova linha.
- Largura e altura não funcionam da mesma maneira que em elementos block.

Exemplos: `span`, `a` e `strong`.

## 📝 Resumo

O Box Model ajuda a entender como os elementos ocupam espaço na página. Conhecer content, padding, border e margin é essencial para controlar dimensões, espaçamentos e layouts com CSS.
