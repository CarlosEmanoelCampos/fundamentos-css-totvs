
# 📱 07 — Responsividade e Media Queries

## 📌 O que é responsividade?

O Design Responsivo é uma técnica de desenvolvimento que permite adaptar páginas web a diferentes tamanhos de tela, como celulares, tablets e computadores.

O objetivo é garantir que o conteúdo seja apresentado de forma organizada e acessível em diferentes dispositivos.

## 📐 Viewport

A viewport representa a área visível de uma página no dispositivo.

Para que o navegador interprete corretamente a largura da tela em dispositivos móveis, utilizamos a seguinte configuração no HTML:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

- `width=device-width`: ajusta a largura da página à largura do dispositivo.
- `initial-scale=1.0`: define o nível inicial de zoom.

## 📱 Media Queries

As Media Queries permitem aplicar estilos CSS de acordo com características do dispositivo, como a largura da tela.

Exemplo:

```css
.container {
    display: flex;
    flex-direction: column;
}

@media (min-width: 768px) {
    .container {
        flex-direction: row;
    }
}
```

Nesse exemplo:
- Em telas menores, os elementos ficam organizados em coluna.
- A partir de 768px, os elementos passam a ficar em linha.

## 📏 Breakpoints

Breakpoints são pontos de referência utilizados para definir quando o layout deve mudar de acordo com o tamanho da tela.

Alguns valores comuns:

| Dispositivo | Largura de referência |
|---|---|
| Celulares pequenos | 320px |
| Celulares maiores | 480px |
| Tablets | 768px |
| Notebooks | 1024px |
| Desktops | 1200px ou mais |

Esses valores são referências, não regras obrigatórias. Os breakpoints devem acompanhar as necessidades do layout.

## 📝 Resumo

A responsividade permite que uma página se adapte a diferentes dispositivos.

Com Media Queries, podemos modificar estilos CSS de acordo com o tamanho da tela, proporcionando uma melhor experiência para os usuários.
