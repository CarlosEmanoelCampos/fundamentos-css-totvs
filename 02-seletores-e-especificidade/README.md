
# 🎯 02 — Seletores e especificidade

## 📌 O que são seletores CSS?

Os seletores identificam quais elementos HTML receberão estilos CSS.

## 🔎 Tipos de seletores

### 1. Seletor de elemento

Seleciona todas as tags HTML de um determinado tipo.

```css
p {
    color: blue;
}
```

### 2. Seletor de classe

Utiliza o ponto (`.`) para selecionar elementos que possuem uma determinada classe.

```css
.destaque {
    color: red;
}
```

### 3. Seletor de ID

Utiliza o símbolo `#` para selecionar um elemento pelo seu ID.

```css
#titulo {
    color: green;
}
```

### 4. Seletor universal

O asterisco (`*`) seleciona todos os elementos da página.

```css
* {
    margin: 0;
    padding: 0;
}
```

### 5. Seletor de atributo

Seleciona elementos com base em seus atributos.

```css
input[type="text"] {
    border: 1px solid gray;
}
```

## 🖱️ Pseudoclasses

As pseudoclasses permitem aplicar estilos quando um elemento está em determinado estado.

```css
button:hover {
    background-color: blue;
}

input:focus {
    border-color: green;
}
```

- `:hover`: quando o mouse passa sobre o elemento.
- `:focus`: quando o elemento recebe foco.

## ⚖️ Especificidade CSS

A especificidade define qual regra CSS terá prioridade quando diferentes seletores tentam estilizar o mesmo elemento.

Ordem geral de prioridade:

1. Estilo inline.
2. Seletor de ID.
3. Classes, atributos e pseudoclasses.
4. Seletores de elementos.

O `!important` pode alterar essa prioridade, mas deve ser utilizado com cuidado.

## 📝 Resumo

Os seletores permitem escolher os elementos HTML que receberão estilos. A especificidade determina qual regra CSS prevalece quando existem conflitos entre diferentes seletores.
