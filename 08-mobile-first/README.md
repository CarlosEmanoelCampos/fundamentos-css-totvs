
# 📱 08 — Mobile First

## 📌 O que é Mobile First?

Mobile First é uma abordagem de desenvolvimento em que começamos criando o layout pensando primeiro nos dispositivos móveis, como celulares.

Depois, adaptamos o design para telas maiores, como tablets e computadores.

A ideia é priorizar o conteúdo e as funcionalidades mais importantes, garantindo uma boa experiência em telas menores.

## 📐 Como funciona?

No Mobile First, os estilos iniciais do CSS são desenvolvidos para telas pequenas.

Depois, utilizamos Media Queries para adicionar adaptações para telas maiores.

Exemplo:

```css id="1k8b5q"
/* Estilos para celulares */
.container {
    display: flex;
    flex-direction: column;
    padding: 16px;
}

/* Estilos para telas maiores */
@media (min-width: 768px) {
    .container {
        flex-direction: row;
        padding: 32px;
    }
}
```

Nesse exemplo:

- Em celulares, os elementos ficam organizados em coluna.
- Em telas a partir de 768px, os elementos passam a ficar em linha.
- O espaçamento interno também aumenta.

## ⚖️ Mobile First x Desktop First

| Mobile First | Desktop First |
|---|---|
| Começa pelo celular | Começa pelo computador |
| Adapta para telas maiores | Adapta para telas menores |
| Utiliza principalmente `min-width` | Utiliza principalmente `max-width` |

## 💡 Vantagens do Mobile First

- Prioriza a experiência em dispositivos móveis.
- Ajuda a organizar o conteúdo.
- Incentiva layouts mais simples e objetivos.
- Facilita a adaptação para diferentes tamanhos de tela.

## 📝 Resumo

Mobile First é uma abordagem que começa o desenvolvimento pelo layout para celulares e depois adapta a página para telas maiores.

Com essa técnica e o uso de Media Queries, conseguimos criar páginas mais flexíveis e responsivas.
