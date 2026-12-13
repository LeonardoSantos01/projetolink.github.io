# Projeto Link — Página de links

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white) ![Status](https://img.shields.io/badge/Status-Laborat%C3%B3rio-334155?style=flat-square)

## Visão geral

Exercício de desenvolvimento front-end que organiza um perfil, ícones sociais e links de conteúdo em uma página estática. O código contém conteúdo demonstrativo de terceiros e deve ser tratado como exercício de aprendizado, não como produto original ou serviço ativo.

## Funcionalidades implementadas

- Área de perfil com avatar, título e descrição.
- Lista de ícones de redes sociais com Flexbox.
- Cards de links com descrições, gradiente e estilos CSS.
- Referências a Google Fonts e Google Analytics.

## Arquitetura

```mermaid
flowchart LR
    A[Navegador] --> B[index.html]
    B --> C[CSS]
    C --> D[Interface]
```

Aplicação estática executada no navegador, sem servidor de aplicação próprio ou banco de dados.

## Estrutura

```text
index.html
css/style.css
img/
```

## Como executar

Pré-requisitos: Git e navegador moderno.

```bash
git clone https://github.com/LeonardoSantos01/projetolink.github.io.git
cd projetolink.github.io
```

Abra o arquivo `index.html` no navegador. Não há etapa de instalação ou build. Recursos externos, quando utilizados, exigem conexão à internet.

## Limitações conhecidas

- A maioria dos links está vazia; o conteúdo e os destinos precisam ser personalizados.
- O código contém referência a um contato e conteúdo demonstrativo: revise ou substitua antes de divulgar uma demonstração.
- A configuração de Analytics deve ser revisada/removida antes de uso público.
- Responsividade e acessibilidade ainda precisam de validação.

## Validação manual

Abra a página, confira o carregamento dos estilos, redimensione a janela e teste os elementos interativos. Não há suíte automatizada identificada; a execução visual não foi validada nesta revisão.

## Roadmap

- [ ] Personalizar conteúdo e ativos com autorização.
- [ ] Configurar links reais e revisar privacidade.
- [ ] Testar dispositivos móveis e navegação por teclado.

## Responsável pelo repositório

[Leonardo Santos](https://github.com/LeonardoSantos01) · Projeto de estudo.

Nenhuma licença explícita foi identificada na raiz; consulte os direitos dos materiais antes de reutilizá-los.
