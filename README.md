# Portal de Notícias

Um portal de notícias sobre tecnologia, desenvolvido com **HTML5** e **CSS3**. O projeto apresenta uma página inicial com notícias em destaque, conteúdos mais lidos, uma seção dedicada à Inteligência Artificial e uma área de recomendações.

## 📸 Sobre o projeto

A interface utiliza um tema escuro, cards com imagens, categorias de notícias e organização do conteúdo em grades (CSS Grid). O layout foi construído para apresentar diferentes blocos editoriais em uma única página.

### Seções da página

- **Cabeçalho:** identificação do portal, área visual de menu e busca e navegação por categorias.
- **Notícias em destaque:** uma notícia principal acompanhada por quatro chamadas secundárias.
- **Mais lidas da semana:** seleção de notícias organizada em cards.
- **Destaques de Inteligência Artificial:** artigos com título, resumo e imagem.
- **Viu isso aqui?:** lista de conteúdos adicionais.
- **Publicidade:** espaço reservado para anúncio.

## 🛠️ Tecnologias utilizadas

- **HTML5** — estrutura e organização semântica do conteúdo.
- **CSS3** — estilização, cores, tipografia e layout com CSS Grid.
- **Google Fonts (Archivo)** — tipografia utilizada na interface.
- **SVG e PNG** — ícones, logotipo, imagens das notícias e publicidade.

## 📁 Estrutura do projeto

```text
portal-noticias/
├── assets/
│   ├── icons/
│   │   ├── ArrowRight.svg
│   │   ├── ArrowRightHover.svg
│   │   ├── List.svg
│   │   └── MagnifyingGlass.svg
│   ├── images/
│   │   ├── Ads.png
│   │   └── Image 01.png ... Image 18.png
│   └── Logo.png
├── styles/
│   ├── global.css
│   ├── header.css
│   ├── index.css
│   ├── section.css
│   └── utility.css
└── index.html
```

## ▶️ Como executar

O projeto é estático e não exige instalação de dependências ou configuração de backend.

1. Faça o clone do repositório:

   ```bash
   git clone URL_DO_SEU_REPOSITORIO
   ```

2. Acesse a pasta:

   ```bash
   cd portal-noticias
   ```

3. Abra o arquivo `index.html` no navegador.

   Se preferir, utilize a extensão **Live Server** no Visual Studio Code para executar a página em um servidor local.

## 🎨 Organização dos estilos

Os estilos estão separados por responsabilidade:

| Arquivo | Responsabilidade |
|---|---|
| `global.css` | Reset, variáveis CSS, tipografia, cores e configurações globais. |
| `header.css` | Estilização dos menus e da navegação do cabeçalho. |
| `section.css` | Layout e aparência das seções de conteúdo. |
| `utility.css` | Classes utilitárias de grid, espaçamento e tamanhos de texto. |
| `index.css` | Importação dos demais arquivos CSS. |

## 📌 Observações

- O conteúdo exibido é estático e está definido diretamente no `index.html`.
- Os links de navegação e ações de menu/busca são elementos visuais; não há implementação de busca, filtros ou carregamento dinâmico de notícias no código atual.
- O projeto utiliza imagens e ícones armazenados localmente na pasta `assets`.
- A fonte Archivo é carregada do Google Fonts, portanto sua disponibilidade depende de conexão com a internet.

## 🚀 Possíveis melhorias

- Implementar a funcionalidade de busca de notícias.
- Tornar os links de categorias navegáveis e adicionar filtros.
- Adicionar páginas individuais para leitura completa das notícias.
- Integrar uma API ou sistema de gerenciamento de conteúdo para atualizar as notícias dinamicamente.
- Aprimorar a adaptação do layout para diferentes tamanhos de tela.

## 📄 Licença

Nenhuma licença específica foi identificada no projeto. Caso ele seja publicado ou reutilizado por terceiros, defina uma licença e verifique os direitos de uso das imagens e demais recursos incluídos.

---

Desenvolvido como projeto de portal de notícias com HTML e CSS.
