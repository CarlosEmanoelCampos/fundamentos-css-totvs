# 🎨 01 — Introdução ao CSS

## 📌 O que é CSS?

CSS (Cascading Style Sheets) é uma linguagem utilizada para estilizar páginas HTML, definindo cores, fontes, tamanhos, espaçamentos, posicionamentos e layouts.

Enquanto o HTML organiza a estrutura da página, o CSS controla sua aparência visual.

## 🔗 Formas de utilizar CSS

Existem três maneiras de adicionar CSS ao HTML:

### 1. CSS Inline
É aplicado diretamente na tag HTML, utilizando o atributo `style`.

```html
<p style="color: blue;">Olá, mundo!</p>
```

### 2. CSS Interno
É escrito dentro da tag `<style>`, geralmente no `<head>` do documento HTML.

```html
<head>
    <style>
        p {
            color: blue;
        }
    </style>
</head>
```

### 3. CSS Externo
É escrito em um arquivo separado com extensão `.css` e conectado ao HTML por meio da tag `<link>`.

```html
<link rel="stylesheet" href="style.css">
```

## 💡 Por que utilizar CSS externo?

- Melhor organização do código.
- Separação entre estrutura HTML e aparência visual.
- Facilidade de manutenção.
- Possibilidade de reutilizar estilos em várias páginas.

## 📝 Resumo

O CSS é responsável pela apresentação visual das páginas web. Entre suas formas de utilização, o CSS externo é o mais recomendado para manter projetos organizados e facilitar a manutenção.
