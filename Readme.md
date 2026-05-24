# Portfólio Pessoal - Anson Sanabria Chen

## Descrição do Projeto

Landing Page profissional desenvolvida como projeto acadêmico para a UTFPR. O objetivo é apresentar minhas competências através de uma interface moderna, estruturada com foco em marcação semântica, modularidade do código CSS, performance e acessibilidade.

## Resoluções Técnicas e Módulos

### 01. Estrutura Semântica Rigorosa

Utilização exclusiva de tags HTML5 (como `<header>`, `<nav>`, `<main>`, `<section>` e `<footer>`) para estruturar a página, garantindo acessibilidade e SEO, com total separação da camada de estilo para o arquivo externo `style.css`.

### 02. Sistema de Design com Variáveis

Implementação de variáveis CSS (`:root`) para controle global do tema e paleta de cores. Adição de um CSS Reset universal (`margin: 0; padding: 0;`) e `box-sizing: border-box` para padronizar os espaçamentos em todos os navegadores.

### 03. Layout Híbrido (Flex & Grid)

Construção da arquitetura visual utilizando Flexbox para alinhamentos precisos no cabeçalho e cartão de perfil, e CSS Grid (`grid-template-columns: 1fr 1fr`) para organizar a vitrine de projetos em formato de galeria.

### 04. Interface Responsiva

Adaptação nativa para dispositivos móveis utilizando Media Queries (`max-width: 768px`). O layout ajusta automaticamente o empilhamento do cabeçalho e transforma o grid de atividades em uma coluna única (`1fr`) para manter a legibilidade em smartphones.

### 05. Microinterações de Feedback

Adição de respostas visuais em elementos interativos utilizando `transition` e estados de `:hover`, além da aplicação de `transform: translateY(-5px)` nos cartões para criar um efeito de profundidade ao passar o mouse.

### 06. Curadoria de Código com IA

Utilização do modelo Google Gemini 3.1 Pro como ferramenta de pair programming. O processo iniciou com prompts para estruturar a base do CSS Grid da vitrine de projetos e o sistema global de variáveis de cor. Em seguida, o código gerado foi analisado e refinado repetidamente para ajustar espaçamentos internos e garantir o contraste acessível da tipografia e bordas em ambos os temas (Dark e Light Mode).

### 07. Implementação de Dark Mode Nativo

Implementação de Dark/Light Mode nativo com a regra `@media (prefers-color-scheme)`. A aplicação detecta a preferência do sistema operacional do usuário e altera automaticamente os valores das variáveis de cor, mantendo o contraste e o conforto visual.

### 08. Sticky Headers e Scroll Snap

Configuração do cabeçalho com `position: sticky` para ficar fixo no topo durante a rolagem e aplicação de `scroll-behavior: smooth` no documento para garantir uma transição fluida entre as seções ancoradas pelo menu.

### 09. Otimização de Performance e Assets

Otimização do tempo de carregamento através da conversão de imagens para o formato WebP, integração de logotipos nativamente via SVG inline e utilização da pilha de fontes do sistema (`font-family: system-ui`), eliminando requisições externas de tipografia.

### 10. Acessibilidade Avançada com Teclado

Otimização para navegação por teclado através do seletor `:focus-visible`, gerando bordas de alto contraste em elementos ativos. Inclusão de atributos `aria-label` em links apenas com ícones para orientar corretamente leitores de tela.
