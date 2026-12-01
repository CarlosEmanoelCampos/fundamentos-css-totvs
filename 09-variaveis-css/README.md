
# 🎨 09 — Variáveis CSS

## 📌 O que são variáveis CSS?

As variáveis CSS permitem armazenar valores que podem ser reutilizados em diferentes partes de um projeto.

Elas ajudam a manter o código organizado e facilitam alterações de cores, fontes, espaçamentos e outros estilos.

## ⚙️ Como criar variáveis CSS?

As variáveis CSS são criadas utilizando dois traços (`--`) antes do nome.

Geralmente, declaramos as variáveis dentro do seletor `:root`, que representa o elemento raiz do documento HTML.

Exemplo:

```css
:root {
    --cor-principal: #2563eb;
    --cor-secundaria: #1e293b;
    --espacamento: 16px;
}
```

## 🔗 Como utilizar as variáveis?

Para utilizar uma variável CSS, usamos a função `var()`.

Exemplo:

```css
:root {
    --cor-principal: #2563eb;
}

h1 {
    color: var(--cor-principal);
}

button {
    background-color: var(--cor-principal);
}
```

Nesse exemplo, tanto o título quanto o botão utilizam a mesma cor.

Se alterarmos o valor de `--cor-principal`, os dois elementos serão atualizados.

## 🧩 Design System

As variáveis CSS também podem ser utilizadas para criar uma identidade visual padronizada, conhecida como Design System.

Podemos armazenar:

- Cores principais e secundárias.
- Fontes.
- Tamanhos de texto.
- Espaçamentos.
- Bordas.
- Sombras.

Exemplo:

```css
:root {
    --cor-principal: #2563eb;
    --cor-fundo: #f1f5f9;
    --cor-texto: #1e293b;
    --fonte-principal: Arial, sans-serif;
    --espacamento: 20px;
}

body {
    background-color: var(--cor-fundo);
    color: var(--cor-texto);
    font-family: var(--fonte-principal);
}

.card {
    padding: var(--espacamento);
}
```

## 💡 Vantagens das variáveis CSS

- Evitam repetir os mesmos valores.
- Facilitam a manutenção do código.
- Permitem alterar vários elementos de uma só vez.
- Ajudam a manter a identidade visual do projeto.

## 📝 Resumo

As variáveis CSS armazenam valores reutilizáveis no projeto. Com `:root` e `var()`, podemos centralizar cores, fontes, espaçamentos e outros estilos, deixando o código mais organizado e fácil de manter.
