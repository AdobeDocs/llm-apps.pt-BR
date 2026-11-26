---
source-git-commit: 2dcff804a95a6efba55312810e0b5744df882a00
workflow-type: tm+mt
source-wordcount: '805'
ht-degree: 0%
---
# Modelo de conteúdo e terminologia

## Tipos de conteúdo

### Tutorial

Ensina um novo usuário por meio de uma jornada completa e bem-sucedida.

- Indique o resultado e os pré-requisitos.
- Use um aplicativo de amostra e uma sequência.
- Explique apenas os conceitos necessários em cada etapa.
- Termine com um resultado funcional e limpe as próximas etapas.

Jornada de primeira execução: `help/guides/create-app.md` (configuração de infraestrutura), depois `help/guides/creating-actions.md` (geração e revisão da ação).

### Conceito

Explica como as partes se relacionam sem se tornar um procedimento ou catálogo de campo.

- Concentre-se em modelos mentais e limites de propriedade.
- Explique o que cada parte faz, como o usuário a experimenta e onde fazer alterações.
- Mantenha as ferramentas de criação, caminhos de arquivo, chamadas de protocolo e contratos de código nos guias técnicos ou referências vinculados, não na visão geral geral.
- Use um pequeno diagrama quando ele melhorar a compreensão.
- Preservar os diagramas úteis existentes ao simplificar uma página; simplificar os rótulos em vez de remover a explicação visual.
- Link para tutoriais, guias passo a passo e referência.

### Guia de instruções

Ajuda um usuário informado a concluir uma tarefa.

- Comece com o resultado desejado.
- Incluir somente os pré-requisitos específicos da tarefa.
- Prefira um caminho recomendado.
- Link para referência para campos exaustivos.

Exemplos: criar uma ação do zero, personalizar um widget, trazer um projeto EDS, implantar e testar.

### Referência

Fornece informações fatuais que os usuários consultam enquanto trabalham.

- Organize pelo produto ou pela superfície de código.
- Defina cada campo, contrato, comando, limite e status com precisão.
- Evite a narração tutorial e exemplos repetidos.

### Resolução de problemas

Começa com um sintoma observável.

- Descreva as causas prováveis.
- Dê etapas de diagnóstico seguras.
- Evite solicitar que os usuários revelem credenciais ou registros confidenciais.

## Terminologia canônica

- **Aplicativos Adobe LLM** — nome completo do produto na primeira menção.
- **Aplicativo LLM** — um aplicativo gerenciado pelo produto.
- **Playground** — a opção hospedada pela Adobe: **Tente no Playground** na página de boas-vindas ou **Crie um aplicativo do Playground** no menu do aplicativo. O Adobe cria e hospeda os repositórios GitHub, gera ações do site, as revisa e implanta no preparo. Antigamente &quot;Infraestrutura gerenciada de aplicativos LLM&quot; (**Deixe-nos lidar com isso**); não use os termos antigos. Use a descrição da própria interface do usuário (ambiente de sandbox; migração ainda não disponível) e não faça outras solicitações de qualificação de produção.
- **Criar aplicativo LLM** — entrada de página de boas-vindas para um aplicativo com seus próprios repositórios adicionados ao Cloud Manager (assistente: Configuração da infraestrutura da ação → Configuração da infraestrutura do widget → Detalhes do aplicativo). Não é um requisito para gravar ações manualmente; o caminho padrão começa com dois repositórios vazios que a plataforma inicializa, e projetos existentes compatíveis são opcionais.
- **Acesso ao repositório** — Configurações > Seção geral onde os aplicativos do Playground convidam colaboradores do GitHub (Pode editar/Pode visualizar até 10).
- **Criar ações automaticamente** — escolha de criação de ação recomendada na página de aplicativo de um aplicativo com seus próprios repositórios.
- **Criar minhas ações** — botão que inicia a geração de ação baseada no site.
- **Ação** — recurso exposto à plataforma LLM.
- **Metadados de ação** — nome, descrição, esquema, anotações, visibilidade e configuração de widget armazenados por aplicativos LLM.
- **Visibilidade** — a chave liga/desliga da ação da página do aplicativo. Ela controla se a próxima implantação inclui a ação. O editor de ação não tem um switch Enabled separado; suas configurações de exposição do modelo e do widget atendem a um propósito diferente.
- **Manipulador de ação** — função do lado do servidor no repositório do manipulador.
- **Identificador de código** — identificador de ação imutável usado em chamadas MCP, distinto do nome de exibição. Os nomes de manipuladores e pastas de blocos gerados usam um formulário hifenizado; o tempo de execução também resolve sublinhados no identificador para hifens em caminhos de manipuladores.
- **Repositório de manipulador** — repositório contendo manipuladores e testes, selecionado durante a **Configuração da infraestrutura da ação** ao conectar seus próprios repositórios.
- **Repositório EDS** — repositório que contém blocos de widget e conteúdo.
- **Widget** — resposta visual renderizada na plataforma do LLM.
- **`structuredContent`** — dados estruturados de resultado de ação usados pelo dispositivo. Não o descreva como privado, invisível ao modelo ou livre de token; ele faz parte do resultado do MCP entregue ao host.
- **URL do servidor MCP** — ponto de extremidade implantado registrado com uma plataforma LLM.
- **Plug-in ChatGPT** — a integração ChatGPT criada a partir de uma URL de servidor MCP.
- **Preparo** e **Produção** — ambientes de implantação.

Evite alternar entre &quot;ferramenta&quot; e &quot;ação&quot; no prose voltado para o usuário, a menos que explique um detalhe de protocolo MCP.

O produto é independente de plataforma: seu servidor MCP funciona com qualquer plataforma LLM compatível, não apenas com o ChatGPT. Use &quot;uma plataforma LLM compatível, como ChatGPT&quot; (ou semelhante) para declarações gerais ou ilustrativas. Nomeie o ChatGPT sozinho apenas no conteúdo que é genuinamente específico do ChatGPT hoje — o guia Test in ChatGPT, seus links cruzados diretos e o conteúdo de referência ou solução de problemas específico do ChatGPT.

## Sequência de leitura recomendada

1. Visão geral.
2. Crie um aplicativo: um aplicativo Playground (ações geradas e implantadas automaticamente no Stage) ou um aplicativo com seus próprios repositórios.
3. Para um aplicativo com seus próprios repositórios, inicie a geração de ação baseada no site a partir da página do aplicativo. Revise as ações geradas.
4. Implante para preparar e testar em uma plataforma LLM compatível.
5. Personalize manipuladores e widgets gerados.
6. Implante o aplicativo personalizado para produção.

Criar uma ação do zero e trazer um projeto EDS são ramificações avançadas, não a jornada padrão de primeira execução.

O guia EDS BYO está oculto no momento do índice com `hidefromtoc: true`.
Preserve esse status, a menos que o usuário solicite a restauração da entrada de navegação.
