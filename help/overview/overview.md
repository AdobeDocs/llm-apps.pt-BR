---
title: Uma visão geral dos aplicativos Adobe LLM
description: Saiba o que são os aplicativos Adobe LM, como funcionam e como começar a criar seu aplicativo.
source-git-commit: fbc1bfee7703e26ab739e08d214846d562bee95d
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 1%
---

# Aplicativos Adobe LLM - Uma visão geral {#adobe-llm-apps-an-overview}

## O que é [!DNL Adobe LLM Apps]?

>[!NOTE]
>
>O Adobe LLM Apps está disponível para todos os clientes do AEM as a Cloud Service e do AEM 6.5 AMS.

O [!DNL Adobe LLM Apps] permite que sua marca ofereça ações úteis — como descoberta de produtos, verificações de disponibilidade ou reservas de serviços — dentro de assistentes de IA com suporte, como o [!DNL ChatGPT] e o [!DNL Claude].

**Neste guia:** saiba o que o [!DNL LLM Apps] faz, os principais conceitos por trás de um aplicativo e como começar a criar seu primeiro aplicativo.

>[!VIDEO](https://video.tv.adobe.com/v/3504879/?captions=por_br&learn=on&enablevpops)

Você pode abrir [!DNL LLM Apps] de [[!DNL AEM Experience Hub]](https://experience.adobe.com/experiencemanager/) ou ir diretamente para [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps).


## O que você pode fazer com [!DNL LLM Apps]

- **Criar ações LLM de propriedade da marca** — Defina os fluxos comerciais específicos que você deseja ativar dentro dos assistentes de IA (por exemplo, *Agendar um Teste*, *Comparar Produtos*, *Reservar um Serviço*).
- **Criar widgets LLM interativos** — crie componentes visuais de interface do usuário (cartões de produto, formulários de reserva, localizadores de lojas) gerenciados como componentes do AEM no seu repositório Git, em qualquer plataforma Git com suporte.
- **Manter o controle centralizado de marcas** — Os autores e desenvolvedores mantêm controle total sobre todo o conteúdo, cópia e visuais expostos na plataforma LLM, com aprovações gerenciadas pelo AEM.
- **Implantar para preparo e produção** — um pipeline de implantação controlada permite que você teste a experiência em um ambiente de preparo antes de promover para produção.
- **Controlar visibilidade no nível de ação** — Habilite ou desabilite ações individuais e implante o aplicativo para aplicar a alteração.
- **Meça o que impulsiona as decisões** — contagens de acionadores de ação de superfície de análise interna (viabilizada pelo Adobe Customer Journey Analytics), taxas de sucesso, taxas de abandono, principais prompts de usuário e pontuações de visibilidade.

## Por que [!DNL LLM Apps] é importante

As interações LLM são fundamentalmente diferentes da pesquisa tradicional. A duração média das sessões LLM é quatro vezes maior do que a de uma sessão de pesquisa tradicional. Mais de 40% dos consumidores dependem de ferramentas de IA para decisões de compra complexas. Sem o [!DNL LLM Apps], você poderá ganhar a menção, mas perderá o cliente. O [!DNL LLM Apps] garante que sua marca não só fique visível, como também seja acionável no exato momento em que um usuário estiver pronto para decidir.

## Principais conceitos {#key-concepts}

### Aplicativo LLM

Seu assistente de marca com o qual os usuários interagem dentro do [!DNL ChatGPT] ou de outras plataformas do LLM. Ele agrupa todas as suas ações e faz a implantação como uma única unidade.

### Ação {#actions}

Um recurso que seu aplicativo oferece, como *Localizar um distribuidor* ou *Procurar produtos*. A plataforma LLM invoca uma ação quando uma solicitação corresponde à sua descrição. [!DNL LLM Apps] gerencia metadados de ação, e o repositório [!DNL GitHub] armazena o código do manipulador.

### Manipulador de ação

A função do lado do servidor executada quando a plataforma LLM chama uma ação. Use o manipulador para validar a entrada, chamar as APIs e retornar texto e dados estruturados.

### Widget {#widgets-eds}

A resposta visual mostrada com a resposta do LLM, como um cartão, carrossel ou tabela. Os widgets gerados são blocos em um repositório [!DNL Edge Delivery Services] (EDS). Em um aplicativo Playground, o Adobe prepara e hospeda o repositório para você. Como alternativa, conecte seu próprio repositório.

### Servidor MCP

O endpoint exposto após a implantação. Uma plataforma LLM compatível se conecta a esse endpoint para descobrir e invocar suas ações.

## Como funciona

Você define os recursos da sua marca no [!DNL LLM Apps]. A plataforma disponibiliza esses recursos como ações, e um assistente de IA usa as ações para responder às solicitações do cliente na conversa.

```
┌────────────────────┐          ┌────────────────────┐          ┌────────────────────┐
│     Your brand     │          │      LLM Apps      │          │    AI assistant    │
│                    │          │                    │          │                    │
│   What you offer   │   ───▶   │  Turns that into   │   ───▶   │ Answers with your  │
│  and how you help  │          │    something AI    │          │    brand, live     │
│  customers today   │          │     can act on     │          │  inside the chat   │
└────────────────────┘          └────────────────────┘          └────────────────────┘
```

Para obter detalhes técnicos sobre o que criar e como os componentes funcionam juntos, consulte [Como conectar um aplicativo](/help/guides/app-architecture.md).

## Introdução {#choose-your-journey}

Crie seu aplicativo em três etapas:

1. [Crie seu aplicativo](/help/guides/create-app.md). Select **[!UICONTROL Experimente no Playground]** para obter um aplicativo pronto para teste criado em seu site ou **[!UICONTROL Crie um Aplicativo LLM]** para usar seus próprios repositórios adicionados a [!DNL Cloud Manager].
2. [Crie suas ações](/help/guides/creating-actions.md). Um aplicativo do Playground gera, revisa e implanta suas ações no Stage automaticamente. Para um aplicativo com seus próprios repositórios, peça à plataforma que analise seu site e gere ações ou crie você mesmo.
3. [Implante e teste o aplicativo](/help/guides/deploy-your-app.md). Revise o trabalho gerado, implante no ambiente de preparo e teste em uma plataforma de LLM compatível.

Para criar ou alterar um aplicativo com seus próprios repositórios, você precisa de permissões específicas do [!DNL Cloud Manager], Admin Console e AEM. Consulte [Permissões para criar e gerenciar aplicativos](/help/guides/permissions.md).

A geração automática oferece um ponto de partida com comportamento de amostra. Antes de disponibilizar o aplicativo para os clientes, [conecte os manipuladores aos seus sistemas](/help/guides/customize-handler.md) e [personalize os widgets](/help/guides/widgets.md).

Para criar relatórios sobre seu aplicativo em seu próprio [!DNL Adobe Analytics] ou [!DNL Customer Journey Analytics], consulte [Configurar o Adobe Analytics e o Customer Journey Analytics](/help/guides/analytics-setup.md).
