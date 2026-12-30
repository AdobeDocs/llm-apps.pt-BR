---
title: Permissões para criar e gerenciar aplicativos
description: Entenda quais permissões do Cloud Manager, do Admin Console e do AEM você precisa para criar e alterar um aplicativo LLM do Adobe e como um aplicativo as herda do ambiente do AEM.
source-git-commit: 8c5a0bafe724eba654d9104877c949ad9263904e
workflow-type: tm+mt
source-wordcount: '875'
ht-degree: 0%
---

# Permissões para criar e gerenciar aplicativos {#permissions}

>[!IMPORTANT]
>
>Aplicativos LLM está disponível para todos os clientes do AEM Sites Cloud Service para desenvolver e gerenciar seus próprios aplicativos. Depois que a medição for iniciada, cada chamada de aplicativo será contabilizada nas Solicitações de conteúdo do AEM Sites do cliente. A Adobe anunciará a taxa de medição e a data de início antes de a medição entrar em vigor.

**Neste guia:** saiba quais permissões são necessárias para criar e alterar um aplicativo, como obtê-las e como vincular um aplicativo mais antigo a um ambiente do AEM.

Cada aplicativo com seus próprios repositórios está vinculado a um programa AEM e um ambiente AEM. O [!DNL LLM Apps] não tem suas próprias funções de usuário: ele herda quem pode gerenciar o aplicativo desse programa e ambiente e de sua organização da Adobe na Admin Console.

Você escolhe o programa e o ambiente na última etapa do assistente criar aplicativo, em **[!UICONTROL Quem pode gerenciar este aplicativo?]**. Consulte [Inserir detalhes do aplicativo](/help/guides/create-app.md#app-details). Vincular o aplicativo não altera nada em seu programa ou ambiente do AEM. [!DNL LLM Apps] usa o link somente para decidir quem pode gerenciar o aplicativo.

![Crie seu aplicativo LLM — Detalhes do aplicativo com um programa AEM e um ambiente AEM selecionados (nomes mascarados) em Quem pode gerenciar este aplicativo?, descrito em vermelho](/help/assets/guide-infrastructure/playground-app-details.png)

O programa e o ambiente não podem ser alterados após a criação do aplicativo.

## Aplicativos do Playground {#playground-apps}

Os aplicativos do Playground, que o Adobe hospeda, não precisam dos requisitos abaixo. Você ainda seleciona um programa e um ambiente do AEM ao criar um, e pode selecionar qualquer ambiente que possa acessar. Consulte [Criar um aplicativo Playground](/help/guides/create-app.md#playground).

## Aplicativos com seus próprios repositórios {#own-repositories}

Para criar um aplicativo ou fazer **qualquer** alteração em um existente, você precisa de todos os três itens a seguir na organização da Adobe em que está conectado. As alterações incluem editar, implantar e excluir o aplicativo e alterar suas ações, variáveis, colaboradores, envio ou código. Os administradores na Admin Console da sua organização concedem esse acesso.

1. **Administradores do AEM no ambiente do aplicativo.** Você deve estar listado em **Usuários** no perfil de produto Administradores do AEM para a camada Autor ou Publicação do ambiente selecionado para o aplicativo e poder acessar seu programa em [!DNL Cloud Manager]. O programa deve incluir AEM Sites ou [!DNL Edge Delivery Services]. Estar listado sob o perfil de **Administradores** não conta, e nem a associação em outro ambiente do mesmo programa.
1. **A função de Desenvolvedor** em qualquer perfil de produto em sua organização. Ele não precisa ser um perfil [!DNL App Builder]. Ser usuário ou administrador de um perfil de produto, sem a função Desenvolvedor, não conta.
1. **Um direito [!DNL App Builder] ativo** em sua organização. Normalmente, os administradores o concedem adicionando você como usuário em um perfil de produto [!DNL Adobe Developer App Builder].

### Obter acesso {#grant-access}

Solicite ao administrador os requisitos que estão faltando.

Após atualizar seu acesso, recarregue [!DNL LLM Apps]. As alterações nas permissões do AEM podem não ser aplicadas imediatamente; se o aplicativo ainda for somente leitura, aguarde alguns minutos e recarregue novamente.

## Escolha um ambiente ao criar um aplicativo {#choose-environment}

A lista **[!UICONTROL Ambiente AEM]** do assistente de criação de aplicativo mostra apenas ambientes em que você atende aos três requisitos. Se nenhum ambiente estiver listado, o assistente informará que nenhum ambiente está qualificado. Solicite o acesso ausente aos seus administradores e tente novamente.

Para um aplicativo com seus próprios repositórios, o programa AEM é o programa do repositório de ações. Ele não pode ser alterado na última etapa.

## Aplicativos somente leitura {#read-only}

Se você puder abrir um aplicativo, mas não tiver um requisito, o aplicativo será somente leitura. A página do aplicativo mostra uma marca **[!UICONTROL Somente leitura]**, e os botões que alteram o aplicativo não estão disponíveis. Passe o mouse sobre ou focalize um botão para ver o motivo.

Select a marca **[!UICONTROL Somente leitura]** para abrir **[!UICONTROL Detalhes do acesso]**. Ela lista os requisitos ausentes. Envie a lista para o administrador e recarregue a página depois que o acesso for atualizado.

Se **[!UICONTROL Não foi possível verificar seu acesso.]** for exibida, a verificação de acesso falhou, não suas permissões. Atualize a página para tentar novamente.

## Vincular um aplicativo existente a um ambiente do AEM {#link-existing-app}

Aplicativos com seus próprios repositórios que foram criados antes desse requisito podem não estar vinculados a um ambiente do AEM, e alguns também não estão vinculados a um programa. Ninguém pode editar esse aplicativo até que ele seja vinculado. Na lista de aplicativos, esses aplicativos mostram **[!UICONTROL Ambiente necessário]** ou **[!UICONTROL Programa e ambiente necessários]**. Quando você abre um, a página do aplicativo mostra **[!UICONTROL Vincular este aplicativo a um ambiente AEM]**.

O que você seleciona depende do que o aplicativo já tem:

- **O aplicativo já tem um programa:** o **[!UICONTROL programa AEM]** é exibido e não pode ser alterado. Select o **[!UICONTROL ambiente AEM]** e selecione **[!UICONTROL Vincular aplicativo]**.
- **O aplicativo não tem:** selecione o **[!UICONTROL programa AEM]**, depois o **[!UICONTROL ambiente AEM]** e, em seguida, selecione **[!UICONTROL Vincular aplicativo]**.

Somente os ambientes onde você pode vincular o aplicativo são listados. Para vincular um aplicativo, são necessários os requisitos 1 e 2 para o ambiente selecionado. Você não precisa de acesso de [!DNL App Builder]. Se você não tiver a função **Desenvolvedor**, o banner irá exibi-lo em vez de mostrar os seletores.

A vinculação não altera nada em seu programa ou ambiente do AEM. Depois que o link é salvo, ele não pode ser alterado, e todos os três requisitos se aplicam a cada alteração no aplicativo.
