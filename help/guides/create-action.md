---
title: Criar uma ação do zero
description: Defina uma ação nos aplicativos Adobe LLM e, em seguida, crie seu manipulador e widget EDS com um assistente de codificação de IA ou manualmente, teste-a e implante-a.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '2453'
ht-degree: 0%
---

# Criar uma ação do zero {#create-action-from-scratch}

>[!IMPORTANT]
>
>Aplicativos LLM está disponível para todos os clientes do AEM Sites Cloud Service para desenvolver e gerenciar seus próprios aplicativos. Depois que a medição for iniciada, cada chamada de aplicativo será contabilizada nas Solicitações de conteúdo do AEM Sites do cliente. A Adobe anunciará a taxa de medição e a data de início antes de a medição entrar em vigor.

>[!NOTE]
>
>Este guia pressupõe uma familiaridade básica com os Serviços de entrega de borda (EDS) da Adobe. Se você é novo no EDS, primeiro leia o [Tutorial do desenvolvedor do EDS](https://www.aem.live/developer/tutorial) e o [Explorar blocos](https://www.aem.live/docs/exploring-blocks) para aprender o básico — blocos, a função `decorate` e a estrutura do projeto do EDS — antes de conectar um widget.

Adicione um recurso que a plataforma não criou. Defina a ação em [!DNL LLM Apps], em seguida crie seu manipulador e, se a ação mostrar um resultado visual, seu widget.

**Neste guia:** saiba como criar uma nova ação com um assistente de codificação de IA, que grava e verifica o manipulador e o widget para você. As seções posteriores explicam cada parte em detalhes, para revisão ou para criação manual da ação.

Para seu primeiro aplicativo, comece com [Crie seu aplicativo](/help/guides/create-app.md) e depois [Crie ações](/help/guides/creating-actions.md). O guia de ações Criar explica a geração automática de um site e a criação manual.

## Antes de começar

Você precisa:

- Um aplicativo LLM.
- Acesso ao manipulador do aplicativo e aos repositórios EDS. Para um aplicativo Playground, [convide-se como colaborador](/help/guides/create-app.md#playground-repository-access).
- Para um aplicativo com seus próprios repositórios, [permissão para alterar o aplicativo](/help/guides/permissions.md#own-repositories). Se o aplicativo mostrar **[!UICONTROL Somente leitura]**, consulte [Aplicativos somente leitura](/help/guides/permissions.md#read-only).

## Como uma ação se encaixa

Uma ação tem até quatro partes, cada uma em um local diferente:

| Parte | Onde ele mora | O que faz |
|---|---|---|
| Metadados de ação | IU [!DNL LLM Apps] | Nome, identificador de código, descrição, parâmetros de entrada e configurações do widget. A plataforma LLM usa a descrição para decidir quando chamar a ação. |
| Manipulador | Repositório de manipulador, `actions/<code-identifier>/index.js` | É executado quando a plataforma LLM chama a ação. Retorna texto em `content` e dados para o widget em `structuredContent`. |
| Bloco de widget | Repositório EDS, `blocks/<code-identifier>/` | Renderiza o `structuredContent` do manipulador dentro da plataforma LLM. |
| Página do widget | Seu conteúdo de EDS, publicado | Uma página que contém o bloco. A URL é a **[!UICONTROL URL do Widget]** da ação. |

Quando o prompt de um usuário corresponde à ação, a plataforma LLM chama o manipulador. Em seguida, carrega a página do widget e passa o resultado do manipulador para o bloco. Uma ação somente texto precisa apenas dos metadados e do manipulador.

## Criar a ação com um assistente de codificação de IA {#build-with-ai}

Cada repositório de manipulador inclui uma habilidade de agente, `llm-apps-action-author`, em `.claude/skills/`. Uma habilidade do agente é um conjunto de instruções e scripts que um assistente de codificação de IA carrega para uma tarefa correspondente. Considerando o identificador de código da ação e os parâmetros de entrada, a habilidade direciona o assistente para:

- Grave o manipulador, seus testes e um exemplo de entrada.
- Grave o bloco de widget EDS para que ele leia exatamente os dados retornados pelo manipulador.
- Execute as verificações: tests, lint e uma verificação de contrato entre o manipulador e o bloco.
- Informe as etapas restantes no [!DNL LLM Apps] e seu conteúdo de EDS, com as URLs preenchidas.

Para criar uma ação com um assistente:

1. Crie a ação em [!DNL LLM Apps] conforme descrito em [Criar os metadados da ação](#create-the-action-metadata). Anote seu **[!UICONTROL Identificador de código]** e parâmetros de entrada. Se não tiver certeza de como descrever a ação, peça ajuda ao assistente com a descrição antes de salvar.
1. Clonar o repositório do manipulador e o repositório EDS na mesma pasta pai:

   ```text
   my-app/        ← handler repository
   my-app-eds/    ← EDS repository
   ```

   A habilidade encontra um repositório EDS chamado como o repositório do manipulador com um sufixo `-eds`. Caso contrário, inclua o caminho do repositório EDS no prompt.

1. Abra o repositório do manipulador no assistente de codificação de IA. Se o assistente não carregar habilidades do `.claude/skills/` automaticamente, inicie seu prompt com &quot;Leia `.claude/skills/llm-apps-action-author/SKILL.md` e siga-o.&quot;
1. Digite um prompt que nomeie o identificador do código, os parâmetros de entrada, se a ação tem um widget e o que ele deve fazer. Veja os exemplos abaixo.
1. Revise as alterações e o resumo. Em seguida, conclua as etapas das listas de assistentes: envie os dois repositórios por push, [publique a página do widget](#publish-the-widget-page), defina as URLs do widget e [implante e teste](#deploy-and-test).

### Exemplo de prompts

Ação com um widget que chama uma API:

```text
I created the action search-products in LLM Apps. Its parameters are category
(string, optional) and query (string, optional). Implement the handler: call the
product API whose origin is in the PRODUCT_API_ORIGIN app variable and return the
matching products. Create its EDS widget block in ../my-app-eds that shows the
products as cards.
```

Ação de espaço reservado, para tentar o fluxo de ponta a ponta primeiro:

```text
I created the action savings-calculator with no parameters. Write a placeholder
handler and a static EDS widget block for it.
```

Ação somente texto:

```text
Implement the text-only action order-status. It takes order_id (string, required)
and returns the order status as text. It has no widget.
```

Ação que ainda não existe:

```text
I want an action that compares two products side by side. Walk me through creating
it in LLM Apps, help me write its description, then implement it.
```

Alterar para uma ação existente:

```text
I added the parameter max_results (integer, optional) to search-products in
LLM Apps. Update the handler, tests, and widget block.
```

>[!IMPORTANT]
>
>Revise o código gerado antes de mesclá-lo, como você revisaria qualquer contribuição. O assistente cria um ponto de partida de trabalho e testado; o comportamento de produção, como o tratamento de erros para sua API e o design final do widget, é sua responsabilidade.

O restante deste guia explica cada etapa em detalhes. Use-o para analisar o trabalho do assistente ou criar a ação manualmente.

## Planejar a ação

Projete cada ação em torno de uma tarefa de usuário limpa. Antes de abrir a interface do usuário, defina:

- **Intenção** — o que o usuário está tentando fazer.
- **Descrição** — quando selecionar a ação.
- **Entradas** — as informações mínimas necessárias do usuário.
- **Resultado** — o texto e os dados estruturados retornados pelo manipulador.
- **Comportamento** — se a ação lê dados, altera dados ou chama sistemas externos.
- **Widget** — se o resultado precisa de uma interface visual.

Por exemplo, use este plano para uma ação **Pesquisar Produtos**:

```text
Intent: Find products matching a category or search phrase
Inputs:
  category: optional string
  query: optional string
Result:
  content: text summary
  structuredContent: products and total count
Behavior: read-only, idempotent, open-world
Widget: product cards
```

Mantenha as tarefas relacionadas, mas diferentes, separadas. Use ações separadas para pesquisa de produto e compra de produto porque as tarefas têm diferentes requisitos de entrada, riscos e confirmação.

## Criar os metadados da ação {#create-the-action-metadata}

Abra o aplicativo e selecione **[!UICONTROL Ações]** e, em seguida, **[!UICONTROL Criar Ação]**.

A caixa de diálogo **[!UICONTROL Criar nova ação]** tem quatro guias: **[!UICONTROL Detalhes da ação]**, **[!UICONTROL Detalhes do widget LLM]**, **[!UICONTROL Insights do aplicativo]** e **[!UICONTROL Extensões de ChatGPT]**. A caixa de diálogo é aberta em **[!UICONTROL Detalhes da ação]**. O editor de ação salva usa as mesmas guias.

As configurações opcionais de **[!UICONTROL extensões ChatGPT]** permitem que as pessoas abram o aplicativo diretamente, usem um visualizador de arquivo personalizado ou encontrem recursos no compositor em clientes compatíveis. Configure-os depois que o comportamento correspondente do widget e da ação estiver pronto. Consulte [Configurar extensões ChatGPT](/help/guides/chatgpt-extensions.md).

### Inserir as informações da ação e os parâmetros de entrada

![Criar nova ação — Detalhes da ação com o nome da ação, identificador de código, descrição e dois parâmetros de entrada](/help/assets/guide-create-action/action-basic-info.png)

Em **[!UICONTROL Informações de ação]**, digite:

- **[!UICONTROL Nome da ação]** — um nome de tarefa curto, como *Pesquisar Produtos*.
- **[!UICONTROL Descrição]** — explique quando usar a ação e o que ela retorna.

A caixa de diálogo deriva um **[!UICONTROL Identificador de código]** do nome, como `search-products`. O identificador é corrigido após a criação e deve ser exclusivo no aplicativo. Use o identificador exato para a pasta do manipulador.

Uma descrição útil é específica:

```text
Search the product catalog by category or keyword. Returns matching
products with their names, prices, categories, and image URLs.
```

Evite descrições vagas como *Obtém informações sobre o produto*. A plataforma LLM usa a descrição para escolher entre as ações.

Em **[!UICONTROL Parâmetros de entrada]**, selecione **[!UICONTROL Adicionar parâmetro]** uma vez para cada valor aceito pelo manipulador. Para cada parâmetro, insira:

- **[!UICONTROL Nome do parâmetro]** — a chave que o manipulador recebe.
- **[!UICONTROL Tipo]** — String, Número, Inteiro, Booleano, Objeto ou Arquivo.
- **[!UICONTROL Obrigatório]** — se a ação requer o valor.
- **[!UICONTROL Descrição]** — como extrair o valor.

Para **Pesquisar Produtos**:

```text
category
  Type: String
  Required: No
  Description: Product category used to narrow the catalog.

query
  Type: String
  Required: No
  Description: Product name or search phrase.
```

Use nomes de parâmetros estáveis. Alterar um nome também requer alterar o manipulador e seus testes.

### Definir as configurações do LLM

Expandir **[!UICONTROL configurações LLM]**. A seção é recolhida por padrão.

![Criar nova ação — Configurações LLM com anotações, textos de status de metadados OpenAI e visibilidade](/help/assets/guide-create-action/action-llm-settings.png)

Em **[!UICONTROL Anotações]**, selecione somente as dicas que são verdadeiras para a ação:

- **[!UICONTROL Dica destrutiva]** — a ação pode excluir ou alterar dados permanentemente.
- **[!UICONTROL Idempotente (mesmos argumentos = sem efeito extra)]** — repetir a mesma solicitação tem o mesmo efeito.
- **[!UICONTROL Abrir dica do mundo]** — a ação se comunica com sistemas externos.
- **[!UICONTROL Dica somente leitura]** — a ação não altera os dados.

Por exemplo, a pesquisa de produtos normalmente é somente leitura, idempotente e de mundo aberto.

Em **[!UICONTROL Metadados de OpenAI]**, insira mensagens curtas exibidas enquanto a ação é executada e, após sua conclusão, até 64 caracteres cada:

```text
Invoking status text: Searching products...
Invoked status text: Products found
```

Em **[!UICONTROL Visibilidade]**:

- **[!UICONTROL Expor ao modelo de IA]** permite que o modelo selecione a ação.
- **[!UICONTROL Mostrar como widget na superfície do aplicativo]** exibe o widget configurado.

A Visibilidade não escolhe o tipo de widget. Para uma ação somente texto, selecione **[!UICONTROL Nenhuma interface do usuário interativa]** em **[!UICONTROL Detalhes do widget LLM]** > **[!UICONTROL Tipo de widget]**.

### Configurar Application Insights {#configure-analytics}

Abra o **[!UICONTROL Application Insights]**. Por padrão, a opção **[!UICONTROL Coletar intenção de usuário]** está selecionada: a plataforma LLM cria um resumo curto e anônimo do que o usuário estava tentando realizar quando a ação foi executada.

Se você configurar seu próprio [!DNL Adobe Analytics] ou [!DNL Customer Journey Analytics], a intenção do usuário também será enviada para lá. Consulte [Configurar Adobe Analytics e Customer Journey Analytics](/help/guides/analytics-setup.md).

Revise as instruções abaixo da caixa de seleção, que orientam o resumo. Limite-as a intenções não confidenciais e anônimas e descreva sua coleta de dados na política de privacidade. As instruções aceitam até 2.000 caracteres Limpe **[!UICONTROL Coletar intenção de usuário]** para não coletar resumo.

![Criar nova ação — Application Insights com a intenção de usuário Coletar e as instruções padrão](/help/assets/guide-create-action/action-analytics-user-intent.png)

Para obter definições completas de campo, consulte [Campos de ação e widget](/help/reference/reference-docs.md).

## Configurar o widget

Abra **[!UICONTROL Detalhes do Widget do LLM]**. Para uma ação somente texto, selecione **[!UICONTROL Nenhuma interface do usuário interativa]** em **[!UICONTROL Tipo de widget]** e ignore as configurações restantes do widget.

![Criar nova ação — Detalhes do Widget do LLM com bloco do Edge Delivery Services selecionado e URLs de modelo de exemplo](/help/assets/guide-create-action/widget-metadata.png)

Em **[!UICONTROL Informações do widget]**, configure:

- **[!UICONTROL Tipo de widget]** — selecione **[!UICONTROL Bloco Edge Delivery Services]** para um widget interativo.
- **[!UICONTROL Domínio do widget]** — a origem da sandbox do widget. A interface o identifica conforme necessário para o envio do aplicativo e exclusivo por aplicativo; não é o mesmo que o URL da página de EDS.
- **[!UICONTROL Descrição do widget]** — o que o modelo diz depois que o widget é renderizado, até 512 caracteres.

A descrição do widget é diferente da descrição da ação:

- **A descrição da ação** ajuda o modelo a decidir quando invocar a ação.
- A **Descrição do widget** mapeia para `_meta["openai/widgetDescription"]` e resume o que o componente renderizado mostra, reduzindo a narração repetida.

[!DNL LLM Apps] aplica a descrição do widget como metadados do componente. Não retorne a descrição do manipulador.

Expanda **[!UICONTROL URLs de modelo]** e insira:

- **[!UICONTROL URL do Script]** — o ponto de entrada do widget EDS.
- **[!UICONTROL URL do Widget]** — a página de EDS publicada para esta ação.

Os URLs típicos são:

```text
Script URL:
https://main--<repo>--<owner>.aem.live/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.live/<widget-page>
```

Em **[!UICONTROL Configuração da CSP]**, adicione apenas as origens que o dispositivo precisa para ativos e solicitações de rede. Um widget que carrega recursos externos pode não ser renderizado se o CSP estiver incompleto.

![Criar nova ação — Configuração da CSP com listas de recursos, conexões, quadros, redirecionamentos e base do domínio URI](/help/assets/guide-create-action/widget-csp.png)

Se a página do widget ainda não existir, deixe os URLs de modelo vazios por enquanto. Conclua-os depois de [publicar a página do widget](#publish-the-widget-page).

## Salvar a ação

Select **[!UICONTROL Criar nova ação]**. A ação aparece na página Ações com um selo **Não implantado**.

Salvar cria os metadados, mas a ação ainda precisa de um manipulador.

Quando você reabre a ação salva, o editor mostra as mesmas guias. Para salvar edições posteriores, selecione **[!UICONTROL Salvar alterações]**.

## Implementar o manipulador

Clonar o repositório do manipulador vinculado e instalar suas dependências:

```bash
npm install
```

Criar:

```text
actions/
└── search-products/
    └── index.js
```

O nome da pasta deve corresponder ao identificador de código da ação mostrado no editor de ações.

Para obter o contrato de resultado completo e a relação manipulador-widget, consulte [Personalizar um manipulador gerado](/help/guides/customize-handler.md).

### Contrato do manipulador

Exportar uma função assíncrona:

```javascript
module.exports = async (args) => {
  return {
    content: [
      { type: 'text', text: 'Response for the LLM platform.' }
    ],
    structuredContent: {
      // Data for the widget.
    }
  };
};
```

O manipulador recebe os parâmetros definidos na interface do usuário do.

### Retornar `content`

A plataforma LLM lê `content` como fallback de texto:

```javascript
content: [
  { type: 'text', text: 'Found 3 matching products.' }
]
```

Sempre retornar `content` úteis, mesmo quando a ação tiver um widget.

### Retornar `structuredContent`

O widget consome `structuredContent` como um objeto simples:

```javascript
structuredContent: {
  products: [
    { id: 'P-100', name: 'Product A', price: '$20' }
  ],
  total: 1
}
```

A forma deve corresponder ao que o bloco EDS lê de `bridge.toolResult`.

### Conectar uma API

Manter chamadas de API no manipulador do lado do servidor. Este exemplo chama uma API de produto pública. Configure a origem HTTPS da API em uma [variável de aplicativo](/help/guides/app-variables.md) chamada `PRODUCT_API_ORIGIN`. O exemplo aceita os parâmetros `query` e `category` definidos acima, requer pelo menos um parâmetro e não requer credenciais.

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ query = '', category = '' } = {}, extra) => {
  const normalizedQuery = typeof query === 'string' ? query.trim() : '';
  const normalizedCategory = typeof category === 'string' ? category.trim() : '';
  if (typeof query !== 'string' || typeof category !== 'string'
      || (!normalizedQuery && !normalizedCategory)
      || normalizedQuery.length > 200 || normalizedCategory.length > 100) {
    return {
      isError: true,
      content: [{ type: 'text', text: 'Enter a valid product search.' }],
      structuredContent: { products: [], total: 0 }
    };
  }

  const apiOrigin = getVariable(extra, 'PRODUCT_API_ORIGIN');
  if (!apiOrigin) {
    throw new Error('Product API configuration is unavailable.');
  }

  const origin = new URL(apiOrigin);
  if (origin.protocol !== 'https:') {
    throw new Error('Product API configuration must use HTTPS.');
  }

  const url = new URL('/v1/products', origin);
  if (normalizedQuery) {
    url.searchParams.set('query', normalizedQuery);
  }
  if (normalizedCategory) {
    url.searchParams.set('category', normalizedCategory);
  }

  const response = await fetch(url, {
    signal: AbortSignal.timeout(8000)
  });

  if (!response.ok) {
    throw new Error('Product service request failed.');
  }

  const payload = await response.json();
  if (!payload || !Array.isArray(payload.products)
      || !payload.products.every((product) =>
        product
        && typeof product.id === 'string'
        && typeof product.name === 'string'
        && typeof product.price === 'string')) {
    throw new Error('Product service returned an unexpected response.');
  }

  const products = payload.products.map((product) => ({
    id: product.id,
    name: product.name,
    price: product.price
  }));

  return {
    content: [
      { type: 'text', text: `Found ${products.length} matching products.` }
    ],
    structuredContent: {
      products,
      total: products.length
    }
  };
};
```

Não coloque credenciais de API no código-fonte, nos metadados de ação, no JavaScript widget, nos logs ou em erros voltados para o usuário. Atualmente, a interface do usuário **[!UICONTROL Variáveis e segredos]** aceita somente variáveis não confidenciais, não segredos. Não armazene um token de API em uma variável. Se sua API upstream exigir credenciais, organize um mecanismo de credenciais do lado do servidor aprovado antes de conectá-lo.

Para código de produção, valide a resposta upstream completa antes de mapear campos aprovados para `structuredContent`.

## Adicionar testes de manipulador

Criar o teste correspondente:

```text
test/
└── actions/
    └── search-products.test.js
```

Testar pelo menos:

- Entrada válida.
- Entrada ausente ou inválida.
- Resultados vazios.
- Tempo limite ou falha da API.
- Dados de API malformados.
- A forma `structuredContent` esperada pelo widget.

Executar:

```bash
npm test
```

Para layout de projeto e teste de MCP local, consulte [Desenvolvimento e teste de manipulador local](/help/reference/development.md).

## Testar a ação localmente

Executar:

```bash
npm run dev:local
```

Sem um `actions.json` local, o servidor descobre o manipulador com o mínimo de metadados e sem validação do esquema de entrada.

Use o Inspetor de MCP ou `curl` para:

1. Listar as ações registradas.
2. Chame a nova ação com argumentos representativos.
3. Verificar `content` e `structuredContent`.
4. Teste solicitações inválidas e vazias.

## Criar o bloco de widget {#build-the-widget-block}

Ignorar esta seção para uma ação somente texto.

O widget é um bloco Edge Delivery Services no repositório EDS. Nomeie a pasta de blocos após o identificador de código da ação:

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

A página do widget carrega o bloco com esse nome, portanto, os nomes devem corresponder exatamente.

O bloco exporta a função `decorate` do EDS padrão. Na plataforma LLM, o script de widget `aem-embed.js` passa uma ponte como segundo argumento, e o bloco lê o resultado do manipulador de `bridge.toolResult`:

```javascript
// Sample data with the same shape as the handler's structuredContent.
const PREVIEW_RESULT = {
  products: [{ id: 'P-100', name: 'Product A', price: '$20' }],
  total: 1
};

function render(block, data, isError) {
  const products = Array.isArray(data?.products) ? data.products : [];
  if (isError || products.length === 0) {
    const message = document.createElement('p');
    message.textContent = isError ? 'Product search is unavailable.' : 'No matching products were found.';
    block.replaceChildren(message);
    return;
  }
  const list = document.createElement('ul');
  products.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = `${product.name} – ${product.price}`;
    list.append(item);
  });
  block.replaceChildren(list);
}

export default async function decorate(block, bridge) {
  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  if (!live) {
    render(block, PREVIEW_RESULT, false);
    return;
  }
  const result = await bridge.toolResult;
  render(block, result?.structuredContent, result?.isError);
  bridge.autoResize(block);
}
```

Siga estas regras:

- Leia os mesmos nomes de propriedade que o manipulador retorna em `structuredContent`. Aqui o manipulador retorna `products` e `total`.
- Manter `PREVIEW_RESULT` na mesma forma que o resultado real do manipulador. A visualização o mostra quando nenhuma plataforma LLM está conectada.
- Verifique `bridge?.isConnected` antes de usar a ponte. Uma exibição de página EDS direta não tem ponte conectada, e `toolResult` nunca resolve sem uma.
- Mostrar estados vazios e de erro, não um widget em branco.
- Renderize valores externos com APIs DOM seguras, como `textContent`. Não concatene dados externos no HTML.
- Escopo do CSS do bloco para a classe do bloco, por exemplo `.search-products`.

Para visualizar o bloco com seus dados de exemplo, inicie o servidor EDS local no repositório EDS:

```bash
npx -y @adobe/aem-cli up
```

Em seguida, abra `http://localhost:3000/tools/widget-preview.html?block=search-products`. Os projetos de EDS gerados incluem esta página de visualização, que não precisa de uma página de conteúdo.

Para obter a API de ponte completa, como estilos de host, mensagens de acompanhamento e chamar outra ação, consulte [Personalizar um widget gerado](/help/guides/widgets.md).

## Publicar a página do widget {#publish-the-widget-page}

Ignorar esta seção para uma ação somente texto.

1. Confirme e envie o bloco para o repositório EDS. A mesclagem para a ramificação `main` publica o código de bloqueio.
1. Na fonte de conteúdo do EDS, crie uma página para o widget. As ações geradas usam o caminho `/eds-widgets/<code-identifier>-demo`, por exemplo `/eds-widgets/search-products-demo`.
1. Adicione uma tabela à página. Sua célula de cabeçalho único é o nome do bloco, que é o identificador de código:

   | search-products |
   |---|
   |   |

1. Visualize e publique a página.
1. Verifique se o anexo `.plain.html` à URL da página retorna a página e se ela contém o bloco `search-products`.

Em seguida, abra a ação em [!DNL LLM Apps] e selecione **[!UICONTROL Detalhes do Widget do LLM]**. Em **[!UICONTROL URLs de modelo]**, digite:

```text
Script URL:
https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

Use a origem em que seu site de EDS fornece a página. O nome do site do EDS pode diferir dos nomes do repositório e do proprietário do GitHub. Adicione essa origem aos domínios de conexão e de recursos da **[!UICONTROL Configuração da CSP]**, além de qualquer outra origem da qual o widget seja carregado. Select **[!UICONTROL Salvar alterações]**.

As configurações do widget salvas entrarão em vigor na próxima implantação.

## Implantar e testar {#deploy-and-test}

1. Confirme e envie as alterações do manipulador por push. Para uma ação de widget, confirme se o bloco foi mesclado e se a página do widget foi publicada.
2. [Implante o aplicativo](/help/guides/deploy-your-app.md) para o Preparo.
3. Teste o aplicativo em [ChatGPT](/help/guides/test-in-chatgpt.md) ou [Claude](/help/guides/test-in-claude.md).
4. Verifique a seleção da ação com prompts que correspondam à ação e prompts não relacionados que não a chamem.
5. Após o Êxito do preparo, implante para produção.

Se os metadados existirem sem um manipulador correspondente, a implantação registrará a ação com um stub padrão. Adicione o manipulador antes de disponibilizar a ação aos usuários.
