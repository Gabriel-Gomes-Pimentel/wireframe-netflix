# Atividade de UX: Análise da Interface da Netflix Brasil

Aluno: Gabriel Pimentel
Data: 08/05/2026
Site analisado: [https://www.netflix.com/br/](https://www.netflix.com/br/)

---

## 1. Introdução

Essa atividade é parte da disciplina de UX e o objetivo é analisar uma interface real, entendendo como ela foi construída e como conduz a interação do usuário. A proposta não é julgar se o site é bonito ou feio, e sim observar as decisões de design que estão por trás dele.

O site que escolhi foi a página inicial da Netflix Brasil acessada sem login, ou seja, a tela que aparece pra qualquer pessoa que entra em netflix.com/br no desktop. Escolhi essa página porque ela é uma landing super estratégica: ela precisa, ao mesmo tempo, vender o serviço, mostrar o catálogo de forma indireta, tirar dúvidas comuns e fazer a pessoa se cadastrar. Tem muita coisa acontecendo de propósito ali e isso rende bastante material para análise.

Link da página: <https://www.netflix.com/br/>

---

## 2. Sobre a interface

### 2.1. Screenshot da tela analisada

Os screenshots abaixo foram tirados no dia 08/05/2026, com data e hora visíveis na barra de tarefas. A página é longa, então o registro foi dividido em cinco partes que cobrem cada bloco da rolagem.

![Hero / Banner principal da Netflix BR](./assets/screenshot-1-hero.png)

![Seção Em alta com banner do plano com anúncios e Top 10](./assets/screenshot-2-em-alta.png)

![Seção Mais motivos para assinar com quatro cards](./assets/screenshot-3-motivos.png)

![Perguntas frequentes em accordion](./assets/screenshot-4-faq.png)

![Footer com telefone, links, idioma e aviso reCAPTCHA](./assets/screenshot-5-footer.png)

### 2.2. Descrição da interface

A página que analisei é a home pública da Netflix no Brasil, ou seja, o que aparece pra quem ainda não fez login. A tela é construída em uma única página longa com rolagem vertical, com fundo predominantemente preto e blocos de conteúdo bem demarcados.

No topo fica um header transparente sobre a seção de destaque, com o logo da Netflix em vermelho do lado esquerdo, e do lado direito um seletor de idioma "Português" e um botão vermelho "Entrar". Logo abaixo aparece o banner de destaque, que ocupa quase toda a primeira dobra da tela. O banner principal tem como fundo uma colagem grande de capas de filmes e séries que ficam meio embaçadas para não competir com o conteúdo principal. Sobre essa imagem aparece o headline "Filmes, séries e muito mais, sem limites" em fonte enorme e branca, um sub texto com o preço "A partir de R$20,90. Cancele quando quiser.", uma frase explicando "Quer assistir? Informe seu email para criar ou reiniciar sua assinatura." e logo abaixo um campo de email com um botão vermelho escrito "Vamos lá". Esse é o CTA(Call to Action) principal.

Descendo, vem a seção "Em alta" com um banner promocional sobre o plano com anúncios (mostrando o preço de R$20,90 e um botão "Saiba mais") seguido de um carrossel horizontal das 10 séries e filmes mais assistidos no Brasil. Cada card mostra a capa da produção e um número gigante (1, 2, 3, etc) sobreposto, indicando a posição no ranking. Tem setas para navegar entre os cards.

Depois vem o bloco "Mais motivos para assinar" com quatro cards lado a lado, cada um curto, cobrindo: "Aproveite na TV", "Baixe séries para assistir offline", "Assista onde quiser" e "Crie perfis para crianças". Cada card tem um título, uma descrição de poucas linhas e um ícone ilustrativo no canto inferior.

Depois das features tem o bloco "Perguntas frequentes" com seis itens em formato de accordion (cada item é uma barra clicável com um sinal de mais do lado direito que abre a resposta): "O que é a Netflix?", "Quanto custa a Netflix?", "Onde posso assistir?", "Como faço para cancelar?", "O que eu posso assistir na Netflix?" e "A Netflix é adequada para crianças?". Embaixo do FAQ o site repete o mesmo formulário de email + botão "Vamos lá" da seção de destaque, reforçando o CTA(Call to Action).

Por último vem o footer, com fundo preto, um telefone de atendimento ("Dúvidas? Ligue 0800 591 8943"), quatro colunas de links (perguntas frequentes, central de ajuda, conta, mídia, privacidade etc), um seletor de idioma, a marcação "Netflix Brasil" e uma linha pequena dizendo que a página é protegida pelo reCAPTCHA.

Os principais componentes da página são: header com logo e botão de entrar, banner principal com headline e formulário de email, carrossel de Top 10, banner promocional, cards de motivos, accordion de FAQ, formulário de email reforçado e footer com links e seletor de idioma. O objetivo claro da página é converter o visitante em assinante, e tudo é construído para "empurrar" o usuário para esse objetivo: o CTA(Call to Action) aparece logo no topo, é repetido no meio e tudo no caminho serve pra reduzir objeção (catálogo, FAQ, mensagem de "cancele quando quiser").

---

## 3. Análise da interface (Plano de Garrett)

O Plano de Garrett divide o design de uma interface em cinco camadas, indo da mais abstrata para a mais concreta: estratégia, escopo, estrutura, esqueleto e superfície.

### Estratégia

A estratégia da Netflix nesta página é bem definida: converter visitantes em assinantes pagos. O público alvo é qualquer pessoa que ainda não tem conta (ou que cancelou e pode voltar), e a meta de negócio é claramente a inscrição. Isso explica por que a página inteira gira em torno do campo de email e do botão "Vamos lá".

### Escopo

O escopo da página inclui só o que é necessário para essa conversão: apresentação do produto em poucas frases, prova social passiva por meio do Top 10, proposta de valor resumida em 4 cards, dúvidas mais comuns respondidas no FAQ e formulário de cadastro. Nada de catálogo completo, nada de comparativo de planos detalhados, nada que possa distrair. O que o usuário precisa saber para decidir está ali, e o que sobra fica de fora de propósito.

### Estrutura

Aqui é onde começa a parte que o barema pede com mais atenção. A estrutura da página é linear e em scroll vertical, sem submenu ou múltiplas abas. A arquitetura da informação segue uma ordem que faz sentido pra quem está chegando agora: primeiro a proposta de valor (hero), depois prova passiva de que o catálogo é relevante (Top 10 do Brasil), depois os benefícios concretos (cards de motivos), depois o tira dúvidas (FAQ) e por último as informações secundárias (footer). Essa ordem espelha o funil de decisão do usuário, que primeiro entende o que é, depois se interessa, depois ganha confiança e por fim resolve as últimas objeções antes de assinar.

A navegação é praticamente ausente no sentido tradicional: não tem menu com várias seções, só "Entrar" e seletor de idioma. Isso é proposital, porque qualquer link extra no header poderia tirar o usuário do fluxo de conversão. A única forma real de "navegar" é rolando a página.

O design de interação também é simples por opção: o accordion do FAQ abre e fecha clicando, o carrossel de Em Alta tem setas laterais para avançar entre os títulos, o formulário de email recebe o input e o botão leva pro próximo passo do cadastro. Não tem nada inesperado, o que diminui a fricção para um usuário que provavelmente quer resolver isso rápido.

### Esqueleto

O esqueleto trata do layout, da disposição dos componentes e das affordances (ou seja, da pista visual que um elemento dá sobre o que ele faz). Aqui dá pra ver várias decisões claras.

A seção principal usa uma hierarquia visual forte: o headline está em fonte enorme e branca contra fundo escuro/embaçado, o sub texto vem em tamanho médio, e o formulário de email aparece logo embaixo, alinhado ao centro. A leitura segue uma sequência natural de cima para baixo, exatamente na direção do CTA(Call to Action).

O Top 10 usa um padrão clássico de carrossel com cards do mesmo tamanho lado a lado e setas nas laterais como affordance de navegação. O número gigante em cada card resolve dois problemas ao mesmo tempo: comunica o ranking e cria um elemento visual marcante que segura o olho.

Os 4 cards de motivos seguem um grid simétrico simples (4 colunas iguais), com o mesmo padrão interno (título, descrição curta, ícone). Esse paralelismo facilita a leitura comparativa, o usuário entende rápido que são todos benefícios equivalentes.

O FAQ é organizado em uma lista vertical centralizada com largura controlada (não vai até a borda), e cada item tem um sinal de mais bem visível à direita. Esse sinal é a affordance de que o item pode ser expandido. Quando o usuário clica, o sinal vira menos, deixando claro o estado.

O footer é em quatro colunas alinhadas, o que organiza muito link em pouco espaço sem virar bagunça. Os links são curtos e diretos, agrupados por tipo (institucional, conta, legal etc.).

Os componentes principais são reutilizados ao longo da página: o mesmo formulário de email + botão vermelho aparece no hero e logo abaixo do FAQ. Isso reforça o CTA e cria consistência.

### Superfície

A superfície é a camada mais visual, é o que o usuário vê de fato. Aqui a Netflix faz escolhas bem características.

A paleta é dominada pelo preto como fundo, branco no texto e o vermelho icônico (#E50914 mais ou menos) usado só em pontos chave: o logo, o botão "Vamos lá", o botão "Entrar" e detalhes específicos. Esse uso restrito do vermelho transforma ele num sinal direto de "ação" ou "marca", o usuário aprende rápido que tudo que é vermelho é clicável ou importante. Em alguns trechos (como o banner do plano com anúncios e os cards de motivos) aparece também um tom de azul/roxo escuro, que dá variação sem competir com o vermelho.

A tipografia é sem serifa, limpa, com pesos bem distintos entre headline (extra bold) e corpo (regular). Isso cria uma hierarquia clara mesmo sem precisar de muitas cores.

As imagens são icônicas e são as próprias capas do catálogo (na seção principal como colagem desfocada e no Top 10 como cards definidos). Isso reforça a proposta de valor de forma visual em vez de só textual: o usuário já vê o que poderia estar assistindo.

O contraste entre fundo escuro e elementos claros garante boa leitura e é coerente com a identidade visual de uma empresa de streaming, que remete a uma sala de cinema escura. O espaçamento entre seções é generoso, o que dá ar pra página e impede que ela fique pesada apesar de ter muito conteúdo.

Em resumo, a superfície é o que mais comunica que aquela página é da Netflix: dá pra reconhecer a marca em qualquer lugar só pelo conjunto preto, vermelho e fonte branca grande.

---

## 4. Wireframe

O wireframe foi feito digitalmente no Figma em estilo de baixa fidelidade (sketch), só com preto, branco e tons de cinza, justamente para deixar claro que é uma versão inicial e não um mockup acabado. As imagens viraram retângulos cinzas com o ícone padrão de placeholder, os botões ficaram como retângulos com apenas o texto da ação, e cada bloco da página é separado por uma linha fina horizontal. A intenção é mostrar a estrutura e a hierarquia da página sem se prender a cor ou identidade visual, exatamente como deveria ser uma primeira versão de design.

Link do wireframe no Figma: <https://www.figma.com/design/zUuCyHIOaZN9STKCfyxH8c/Wireframe-Netflix-BR---Atividade-UX-Gabriel?node-id=0-1&t=MOEGWudXq73Jrxih-1>

![Wireframe da home Netflix BR em estilo sketch](./assets/wireframe-netflix.png)

Estrutura do wireframe (na ordem em que aparece no scroll):

1. Header com placeholder de logo, seletor de idioma e botão "Entrar"
2. Hero com placeholder de imagem de fundo, título principal, subtítulo de preço, texto auxiliar e formulário de email + botão "Vamos lá"
3. Seção "Em alta" com banner do plano com anúncios e carrossel de cinco cards numerados representando o Top 10
4. Seção "Mais motivos para assinar" com quatro cards em grid: Aproveite na TV, Baixe séries para assistir offline, Assista onde quiser e Crie perfis para crianças
5. Perguntas frequentes com seis itens em accordion + CTA de email reforçado
6. Footer com telefone, quatro colunas de links, seletor de idioma, marcação "Netflix Brasil" e aviso do reCAPTCHA

---

## 5. Revisão do colega

### 5.1. Nome do revisor

Fernanda Steiner

### 5.2. Feedback recebido

O wireframe ficou muito bem estruturado e coerente com a descrição feita no documento. Dá pra entender claramente o fluxo da página, a hierarquia das seções e onde cada elemento está posicionado.
O wireframe já usa bem os retângulos com “X” para representar imagens, o que é o padrão correto para baixa fidelidade. No entanto, o cabeçalho principal “Filmes, séries e muito mais, sem limites” está escrito com o texto real e em negrito, o que dá uma aparência de avançado em vez de esboço. Em wireframes de baixa fidelidade, o ideal seria substituir esse texto por um bloco cinza ou linhas simuladas, deixando claro que o conteúdo final ainda será definido. O mesmo vale para alguns labels como “Email” e “Vamos lá” no formulário poderiam ser representados só como retângulos com indicação de função. Assim o foco fica na estrutura e no posicionamento, não no conteúdo final.


### 5.3. Demonstração da melhoria (antes x depois da revisão)

Depois da revisão:

Alterei o texto principal, substituindo-o por retângulos, assim como os campos de E-mail e o botão “Vamos lá”, simulando a ação de Enter. Essa alteração deixa o layout mais coerente com a proposta de um wireframe de baixa fidelidade.

![Wireframe revisado com texto principal e campos de email representados por blocos cinza](./assets/wireframe-netflix-revisado.png)

---
