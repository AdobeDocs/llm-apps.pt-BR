---
title: Criar seu aplicativo
description: Crie um aplicativo Adobe LLM no Playground a partir de seu site ou com seus próprios repositórios adicionados ao Cloud Manager.
source-git-commit: 62aaf04d1baea91a6df4cf052a05831007a739e0
workflow-type: tm+mt
source-wordcount: '2546'
ht-degree: 0%
---

# Criar seu aplicativo {#create-first-app}

>[!IMPORTANT]
>
>Aplicativos LLM está disponível para todos os clientes do AEM Sites Cloud Service para desenvolver e gerenciar seus próprios aplicativos. Depois que a medição for iniciada, cada chamada de aplicativo será contabilizada nas Solicitações de conteúdo do AEM Sites do cliente. A Adobe anunciará a taxa de medição e a data de início antes de a medição entrar em vigor.

Um aplicativo LLM precisa de dois repositórios, um para seus manipuladores de ação e um para seus widgets, além dos serviços que os executam. Conforme explicado na [visão geral](/help/overview/overview.md#key-concepts), um **manipulador de ações** executa uma tarefa, como localizar produtos, enquanto um **widget** apresenta o resultado como uma experiência interativa na conversa. [!DNL Adobe I/O Runtime] executa os manipuladores implantados e [!DNL Edge Delivery Services] fornece os widgets.

**Neste guia:** saiba como escolher entre o Playground e seus próprios repositórios e como criar o aplicativo com cada opção. Em seguida, teste o aplicativo Playground ou continue para [Criar ações](/help/guides/creating-actions.md) para um aplicativo com seus próprios repositórios.

## Escolha como criar seu aplicativo {#choose-option}

Abra os [Aplicativos Adobe LLM](https://experience.adobe.com/llm-apps). A página de boas-vindas oferece duas maneiras de criar um aplicativo:

![Página de boas-vindas — crie um aplicativo LLM e experimente no Playground; as duas opções estão marcadas em vermelho](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL Testar no Playground]** | **[!UICONTROL Criar aplicativo LLM]** |
|---|---|---|
| Use-o para | Explore a experiência em minutos com um aplicativo pronto para testar criado em seu site. | Crie um aplicativo nos repositórios que possui. |
| Você fornece | Um nome de aplicativo, o URL do site, um programa e um ambiente do AEM, e uma região de dados. | Dois repositórios adicionados a [!DNL Cloud Manager], um nome de aplicativo, um ambiente AEM e uma região de dados. Você também precisa de [permissões nesse ambiente](/help/guides/permissions.md#own-repositories). |
| Repositórios | O Adobe os cria e hospeda em [!DNL GitHub]. Você pode convidar colaboradores para trabalharem neles. | Seus repositórios, em [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket] ou [!DNL Azure DevOps]. |
| Ações | O Adobe analisa o site, gera as ações, as revisa e implanta o aplicativo no Stage automaticamente, geralmente em 30 a 40 minutos. | Você inicia a geração de ação a partir da página do aplicativo ou cria ações por conta própria, depois as revisa e implanta. |

A interface descreve o Playground como um ambiente de sandbox: o site de produção, os aplicativos e as configurações existentes não são alterados. Mover um aplicativo do Playground para seus próprios repositórios ainda não está disponível. Consulte [Mover para seus próprios repositórios](#move-to-your-own-repositories).

## Criar um aplicativo Playground {#playground}

1. Na página de boas-vindas, selecione **[!UICONTROL Testar no Playground]**. Você também pode selecionar **[!UICONTROL Criar um aplicativo do Playground]** no menu ao lado de **Seu aplicativo** na página de um aplicativo com seus próprios repositórios.
1. Insira o **[!UICONTROL Nome do Aplicativo LLM]**. Use um nome que identifique a marca ou experiência, como *Frescopa Coffee*.
1. Insira a **[!UICONTROL URL do site]** de um site público que represente os produtos, serviços ou tarefas do cliente da sua marca, por exemplo `https://frescopa.coffee/`. A plataforma analisa este site para gerar as ações do aplicativo. Use um site que você está autorizado a analisar.
1. Em **[!UICONTROL Quem pode gerenciar este aplicativo?]**, selecione o **[!UICONTROL programa AEM]** e o **[!UICONTROL ambiente AEM]** ao qual o aplicativo pertence. Seu programa e ambiente do AEM não são alterados.
1. Em **[!UICONTROL região de dados do Application Insights]**, escolha **[!UICONTROL Estados Unidos (EUA)]** ou **[!UICONTROL Europa (UE)]**.
1. Selecione **[!UICONTROL Criar aplicativo]**.

![Crie seu aplicativo LLM — Detalhes do aplicativo Playground com o nome do aplicativo, a URL do site, um programa AEM selecionado e o ambiente AEM (nomes mascarados), além da região de dados; as marcas de estrutura de tópicos vermelhas Quem pode gerenciar este aplicativo?](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>O programa AEM, o ambiente AEM e a região de dados do Application Insights não podem ser alterados após a criação do aplicativo. A região determina onde os dados do Application Insights do aplicativo são armazenados.

Para sair sem criar o aplicativo, selecione **[!UICONTROL Cancelar]** e **[!UICONTROL Descartar]**.

### Aguarde o Playground ficar pronto {#playground-setup}

A página do aplicativo mostra **[!UICONTROL Estamos configurando seu playground]** com o estágio atual, desde a configuração do espaço de trabalho e a criação de ações até a criação do ambiente de teste. A configuração geralmente leva de 30 a 40 minutos. Você pode sair da página; a configuração continua em segundo plano.

Durante a configuração, a plataforma:

1. Cria os repositórios do aplicativo e conecta o site do widget.
1. Analisa o site e identifica as tarefas do cliente para o aplicativo.
1. Gera as ações: metadados, manipuladores com testes e widgets.
1. Revisa as ações geradas e implanta o aplicativo no preparo.

Se a instalação falhar, leia a mensagem em **[!UICONTROL A instalação não foi concluída]** e selecione **[!UICONTROL Repetir]**. Se a página não puder verificar o progresso, a instalação continuará em segundo plano; selecione **[!UICONTROL Verificar novamente]**. Se a página mostrar **[!UICONTROL Seu aplicativo não foi implantado no Palco]**, [examine as ações](/help/guides/creating-actions.md#review-generated-actions) e [implante o aplicativo](/help/guides/deploy-your-app.md) você mesmo.

>[!IMPORTANT]
>
>Os manipuladores gerados usam dados de amostra representativos do seu site. O Playground não conecta seu aplicativo a APIs de produção, inventário em tempo real, serviços de pagamento ou sistemas de reserva.

### Usar o Playground {#use-the-playground}

Quando a instalação for concluída, a página do aplicativo mostrará **Seu caminho para iniciar** e **Como usar o playground**:

![Página do aplicativo Playground — Seu caminho para iniciar, o link Testar ambiente, as ações geradas com visualizações de widget e implantar; os contornos vermelhos marcam Copiar URL, Gerenciar ações e Implantar](/help/assets/guide-infrastructure/playground-home.png)

1. **Teste seu aplicativo e compartilhe o link com seus colegas de equipe.** Selecione **[!UICONTROL Copiar URL]** para copiar o link **[!UICONTROL Ambiente de teste]**, a URL do servidor do MCP de Preparo do aplicativo. Use-o para testar o aplicativo no [ChatGPT](/help/guides/test-in-chatgpt.md) ou no [Claude](/help/guides/test-in-claude.md) e compartilhe-o com a sua equipe. Selecione **[!UICONTROL Ver diretrizes]** para diretrizes de teste.
1. **Verifique as ações e os widgets que criamos para você.** Cada cartão mostra uma ação e uma pré-visualização do widget. Selecione **[!UICONTROL Gerenciar ações]** para abrir as ações, editá-las ou adicionar novas ações. Consulte [Revisar as ações geradas](/help/guides/creating-actions.md#review-generated-actions).
1. **Personalize seu aplicativo e implante suas alterações.** Altere a lógica de negócios no repositório do manipulador ou a interface no repositório do widget e selecione **[!UICONTROL Implantar]**. Selecione **[!UICONTROL Guia de personalização]** para obter ajuda. Consulte [Personalizar um manipulador gerado](/help/guides/customize-handler.md) e [Personalizar um widget gerado](/help/guides/widgets.md).

### Trabalhar nos repositórios do Playground {#playground-repository-access}

O Adobe hospeda os repositórios do aplicativo Playground em [!DNL GitHub]. Para trabalhar neles, abra as **[!UICONTROL Configurações]** e **[!UICONTROL Geral]** do aplicativo. Em **[!UICONTROL Acesso ao repositório]**:

1. Insira um **[!UICONTROL nome de usuário do GitHub]**. Os colaboradores não precisam pertencer à sua organização.
1. Em **[!UICONTROL Acesso]**, selecione **[!UICONTROL Pode editar]** ou **[!UICONTROL Pode visualizar]**.
1. Selecione **[!UICONTROL Convidar]**.

![Configurações do aplicativo — Seção do repositório com nomes de repositório mascarados e acesso ao Repositório com os controles de nome de usuário, Acesso e Convite do GitHub descritos](/help/assets/guide-infrastructure/playground-repository-access.png)

Cada convite dá acesso a ambos os repositórios. Um aplicativo pode ter até 10 colaboradores. A seção **[!UICONTROL Repositório]** acima lista os repositórios; eles não podem ser alterados após a criação do aplicativo.

### Mover para seus próprios repositórios {#move-to-your-own-repositories}

**O caminho para a inicialização** continua com **Migrar**, **Enviar para plataformas** e **Ativar**. A migração de um aplicativo do Playground para seus próprios repositórios ainda não está disponível. Para mover para repositórios que você possui agora, [crie um aplicativo com seus próprios repositórios](#your-own-repositories); a plataforma ainda gera suas ações do site. Você também pode entrar em contato com o Suporte da AEM para obter ajuda sobre como mover o aplicativo.

## Criar um aplicativo com seus próprios repositórios {#your-own-repositories}

Na página de boas-vindas, selecione **[!UICONTROL Criar Aplicativo LLM]**. Você também pode selecionar **[!UICONTROL Criar um novo aplicativo]** no menu ao lado de **Seu aplicativo** na página de um aplicativo com seus próprios repositórios. O assistente **[!UICONTROL Criar seu Aplicativo LLM]** tem três etapas:

**Configuração da infraestrutura de ação → Configuração da infraestrutura do widget → Detalhes do aplicativo.**

O [!DNL LLM Apps] alcança seus repositórios por meio do [!DNL Cloud Manager], usando sua conta da Adobe. Você não instala um aplicativo [!DNL GitHub].

### Antes de começar {#own-repositories-prerequisites}

- As permissões para gerenciar aplicativos no ambiente do AEM ao qual o aplicativo pertencerá: acesso ao programa [!DNL Cloud Manager], função de **Desenvolvedor**, direito de [!DNL App Builder] e associação de **Administradores do AEM** no ambiente. Consulte [Permissões para criar e gerenciar aplicativos](/help/guides/permissions.md).
- Dois repositórios no mesmo programa [!DNL Cloud Manager], um para manipuladores de ação e outro para widgets. Repositórios vazios são adequados, incluindo um repositório que contém somente o arquivo README cujo host Git foi criado.
- Ambos os repositórios [adicionados ao Cloud Manager](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-manager/content/managing-code/external-repositories) como repositórios privados, com propriedade validada e status **Pronto**. [!DNL Cloud Manager] deve ser capaz de gravar neles; um token de acesso somente leitura não é suficiente.

Somente os repositórios que você hospeda são listados. Repositórios hospedados pela Adobe em [!DNL Cloud Manager] não são suportados.

#### O repositório de widgets é um site do Edge Delivery Services {#widget-repository-is-an-eds-site}

Os widgets são fornecidos por um site do [!DNL Edge Delivery Services] (EDS), e seu repositório de widgets contém o código desse site. Certifique-se de que o repositório do widget pertence a um site EDS ou pertencerá a. Há duas maneiras de configurar uma:

- **Qualquer provedor Git, com Traga seu próprio Git.** Crie o site de EDS em [!DNL Cloud Manager] e vincule-o ao seu repositório com **Traga seu próprio Git**. [!DNL Cloud Manager] então sincroniza o código do repositório no site. Faça isso antes de iniciar o assistente. Consulte [Traga seu próprio Git](https://www.aem.live/developer/byo-git).
- **Um repositório [!DNL GitHub], com a Sincronização de Código AEM.** Configure você mesmo o site de EDS, como no [tutorial do Edge Delivery Services](https://www.aem.live/developer/tutorial). O assistente o orienta durante a instalação da Sincronização de código do AEM e a verificação do acesso após a validação do repositório.

A etapa do widget detecta qual caso se aplica. Consulte [Configurar a infraestrutura do widget](#set-up-the-widget-infrastructure).

>[!TIP]
>
>Mesmo que sua empresa já tenha um site EDS, crie um site EDS separado para seus widgets do [!DNL LLM Apps].

>[!NOTE]
>
>Para um repositório vazio, a validação grava os arquivos iniciais do projeto. Escolha os repositórios destinados a este aplicativo antes de selecionar **[!UICONTROL Validar repositório]**.

### Configurar a infraestrutura de ação

O repositório de ações contém os manipuladores do lado do servidor e os testes que são executados quando uma plataforma LLM chama uma ação.

1. Em **[!UICONTROL programa Cloud Manager]**, selecione o programa que contém seu repositório de ações.
2. Em **[!UICONTROL repositório do Cloud Manager]**, selecione o repositório de ações. Se estiver ausente, adicione-o em [!DNL Cloud Manager] com **[!UICONTROL Vá para Cloud Manager]** e atualize a lista.
3. Selecione **[!UICONTROL Validar repositório]**. A validação inicializa um repositório vazio com o modelo de aplicativos Adobe LLM. Um repositório existente deve conter um projeto de ações compatíveis.
4. Quando **[!UICONTROL Repositório validado]** aparecer, selecione **[!UICONTROL Próxima etapa]**.

![Configuração da infraestrutura de ação — programa e repositório do Cloud Manager selecionados, com Repositório validado](/help/assets/guide-infrastructure/action-repository.png)

A plataforma envia o código de ação gerado para uma ramificação desse repositório. Selecionar **[!UICONTROL Marcar como revisado]** mescla a ramificação. Consulte [Criar ações](/help/guides/creating-actions.md).

### Configurar a infraestrutura do widget {#set-up-the-widget-infrastructure}

Os widgets são respostas visuais opcionais anexadas a ações, como cartões de produto ou formulários de reserva. O Edge Delivery Services (EDS) os envia de um site que usa o repositório de widgets.

1. Em **[!UICONTROL Origem do widget]**, selecione **[!UICONTROL Selecionar repositório de widget manualmente]**.

   ![Configuração da infraestrutura do widget — Origem do widget com Selecionar repositório do widget manualmente](/help/assets/guide-infrastructure/widget-source.png)

2. O **[!UICONTROL programa Cloud Manager]** é o programa do repositório de ações e não pode ser alterado.
3. Em **[!UICONTROL repositório do Edge Delivery Services]**, selecione o repositório de widgets. Não selecione o repositório de ações.
4. Selecione **[!UICONTROL Validar repositório]**. A validação inicializa um repositório vazio com o modelo do AEM. Um repositório existente deve ser um projeto de EDS compatível.

O que acontece a seguir depende de onde o repositório de widgets está hospedado.

#### Repositório de widgets em outro provedor (Traga seu próprio Git) {#widget-repository-byog}

Para um repositório em [!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps] ou [!DNL GitHub Enterprise], a validação encontra o site de EDS que [!DNL Cloud Manager] vincula ao repositório. O assistente mostra o site em **[!UICONTROL site do Edge Delivery Services]**.

![Configuração da infraestrutura do dispositivo — o repositório do dispositivo foi validado e o site do Edge Delivery Services ao qual o Cloud Manager o sincroniza](/help/assets/guide-infrastructure/widget-repository.png)

O [!DNL Cloud Manager] sincroniza o código do repositório para esse site, de modo que você não precisa da Sincronização de Código do AEM. Selecione **[!UICONTROL Próxima etapa]**.

Se a validação relatar que nenhum site está vinculado, vincule o repositório a um site EDS em [!DNL Cloud Manager] com **Traga seu próprio Git** e, em seguida, valide novamente. Consulte [Traga seu próprio Git](https://www.aem.live/developer/byo-git).

#### Repositório de widgets no GitHub {#widget-repository-github}

Um repositório do [!DNL GitHub] usa a Sincronização de código do AEM para publicar seu código. Após a validação, o assistente mostra **[!UICONTROL Instalar Sincronização de Código do AEM]**. Use a mesma conta do Adobe para [!DNL LLM Apps], acesso ao site do AEM e acesso de gravação do DA.

##### Configurar o acesso ao site do AEM {#aem-site-access}

**Nova instalação:** Selecione **[!UICONTROL Instalar Sincronização de Código AEM]** e conceda a ele acesso ao repositório de widgets. Conclua o assistente de configuração na página de confirmação da instalação para adicionar a si mesmo como administrador do site.

**Site EDS existente:** mantenha sua instalação da Sincronização de Código do AEM e confirme se ela abrange o repositório de widgets selecionado. Peça a um administrador de site existente para abrir o Administrador de Usuários do AEM em `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>` e adicionar sua conta do Adobe com a função `admin`. Não é necessário reinstalar a Sincronização de código.

Substitua `<org>` e `<site>` por sua organização da AEM e nomes de site. O administrador do site pode confirmar esses valores.

##### Conceder acesso de gravação do DA {#da-write-access}

Para sites novos e existentes, peça a um administrador de organização de DAs para:

1. Abra a configuração do DA em `https://da.live/config#/<org>/`, substituindo `<org>` pela organização do DA que armazena o conteúdo do site.
2. Abra a planilha **permissões**. Se não existir, selecione **[!UICONTROL Adicionar planilha]**, nomeie-a como `permissions` e adicione os cabeçalhos de coluna **caminho**, **grupos** e **ações**. Você também pode adicionar uma coluna **comentários** para descrever cada regra.
3. Adicione uma linha que conceda à sua conta da Adobe acesso de gravação a todo o conteúdo do site: use o caminho de conteúdo do site em **caminho**, o email da sua conta do Adobe em **grupos** e `write` em **ações**. Salve a configuração.

   ![Folha de permissões do DA mostrando exemplos de contas na coluna de grupos e acesso de gravação na coluna de ações](/help/assets/guide-infrastructure/da-write-permissions.png)

   A captura de tela usa contas fictícias. Substitua `widget-author@example.com` pelo email da sua conta da Adobe e use o caminho do conteúdo do seu site em vez do exemplo de `/ + **` em toda a organização. A linha `CONFIG` é para administradores de configuração; você não precisa alterá-la para conceder acesso ao conteúdo.

As funções de site do AEM não concedem acesso de gravação do DA. Você não precisa de acesso de gravação em toda a organização.

Para obter detalhes sobre como configurar permissões do DA, consulte [Permissões e segurança](https://www.aem.live/docs/ew/administering/permissions).

##### Validar a configuração do AEM {#validate-aem-setup}

1. Retorne a [!DNL LLM Apps] e selecione **[!UICONTROL Validar configuração do AEM]**.
2. Quando a **[!UICONTROL instalação do AEM verificada]** for exibida, selecione **[!UICONTROL Próxima etapa]**.

Se a validação falhar, siga a mensagem para verificar o [acesso ao site do AEM](#aem-site-access) ou o [acesso de gravação do DA](#da-write-access) e valide novamente.

>[!NOTE]
>
>O assistente marca **[!UICONTROL Usar Cloud Manager Edge Delivery Services]** como **[!UICONTROL Em breve]** e não permite seleção. Use a opção manual de repositório de widgets.

## Inserir detalhes do aplicativo {#app-details}

A última etapa do assistente é **[!UICONTROL Detalhes do aplicativo]**.

1. Insira o **[!UICONTROL Nome do Aplicativo LLM]**. Use um nome que identifique a marca ou experiência, como *Frescopa Coffee*.
2. Em **[!UICONTROL Quem pode gerenciar este aplicativo?]**, o **[!UICONTROL programa AEM]** é o programa do seu repositório de ações. Ela não pode ser alterada aqui.
3. Em **[!UICONTROL Ambiente AEM]**, selecione o ambiente ao qual o aplicativo pertence. O aplicativo herda suas permissões deste ambiente: as pessoas podem gerenciar o aplicativo se estiverem listadas em **[!UICONTROL Usuários]** no perfil de **Administradores do AEM** para Autor ou Publicação deste ambiente, e também tiverem a função de **Desenvolvedor** e o acesso de [!DNL App Builder] na sua organização. Somente os ambientes que atendem a esses requisitos são listados. Consulte [Permissões para criar e gerenciar aplicativos](/help/guides/permissions.md).
4. Em **[!UICONTROL região de dados do Application Insights]**, escolha **[!UICONTROL Estados Unidos (EUA)]** ou **[!UICONTROL Europa (UE)]**.
5. Selecione **[!UICONTROL Criar aplicativo]**.

>[!IMPORTANT]
>
>O programa AEM, o ambiente AEM e a região de dados do Application Insights não podem ser alterados após a criação do aplicativo. A região determina onde os dados do Application Insights do aplicativo são armazenados.

Vincular o aplicativo não altera nada em seu programa ou ambiente do AEM.

Se nenhum programa do AEM estiver disponível, peça acesso ao administrador. Se o carregamento dos programas falhar, selecione **[!UICONTROL Repetir o carregamento dos programas]**. Se nenhum ambiente estiver qualificado, peça aos administradores o acesso ausente descrito em [Permissões para criar e gerenciar aplicativos](/help/guides/permissions.md#own-repositories).

O assistente abre a página do aplicativo após a criação. A criação do aplicativo **não** inicia a geração da ação; inicie-a a partir da página do aplicativo.

Para verificar os repositórios mais tarde, abra as **[!UICONTROL Configurações]** do aplicativo. A seção **[!UICONTROL Repositório]** mostra o programa e o nome de cada repositório e, para um repositório de widgets que use o Bring Your Own Git, o site e a origem de EDS. Os repositórios não podem ser alterados após a criação do aplicativo.

![Configurações do aplicativo — Seção Repositório com os repositórios padrão e Edge Delivery Services, incluindo o site e a origem vinculados](/help/assets/guide-infrastructure/settings-repositories.png)

Os aplicativos criados anteriormente com o aplicativo [!DNL GitHub] do Adobe LLM continuam trabalhando com os repositórios existentes.

## Próximas etapas

- **Aplicativo de playground:** [teste-o](#use-the-playground) com o link de teste e [personalize os manipuladores](/help/guides/customize-handler.md) e [widgets](/help/guides/widgets.md).
- **Aplicativo com seus próprios repositórios:** continue com [Crie ações](/help/guides/creating-actions.md) para analisar um site ou criar ações você mesmo.

Para obter a relação entre metadados de ação, manipuladores, widgets e o servidor MCP implantado, consulte [Como um aplicativo é conectado](/help/guides/app-architecture.md).
