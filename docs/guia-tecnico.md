# Guia técnico do Conecta Support

[Início](../README.md) · [JSON do fluxo](../flows/flow-init-conecta-support.json)

## Entrada e identificação

O fluxo de entrada `flow-init-conecta-support` começa habilitando os logs e consultando o horário `Basic Hours`. Fora do expediente, o chat informa que o atendimento funciona de segunda a sexta, das 8h às 18h, e encerra a conversa. A agenda e o fuso ficam na instância. Confira se correspondem à mensagem. Uma falha na consulta de horário leva diretamente à desconexão.

Dentro do horário, o fluxo configura o Contact Lens para chat em português, define o idioma do contato como `pt-BR`, exibe as boas-vindas e solicita o nome. A saudação exportada ainda usa “Conecta Company”. Para alinhar a marca ao site, edite o bloco `Mensagem de boas vindas` no console.

| Etapa | Origem | Resultado |
| --- | --- | --- |
| Nome reconhecido | Intenção `NomeCliente` e slot `$.Lex.Slots.nome` | O bloco `Gravar nome` atribui o valor a `$.Attributes.nome` |
| Timeout, intenção sem correspondência ou erro na captura | Bloco `Nome do Cliente` | `Gravar nome Padrão` define `nome` como `Cliente` |
| Escolha do serviço | Opção do menu ou submenu | O fluxo salva o motivo em `$.Attributes.assunto` |
| Transferência | Nome e assunto | O chat informa com quem está falando e o motivo do encaminhamento |

Há uma diferença entre falha de captura e falha de gravação. A saída de erro de `Gravar nome` ainda segue para o agradecimento personalizado. Para evitar uma mensagem com nome ausente, ligue essa saída a `Gravar nome Padrão`. Os blocos que gravam o assunto também avançam para a fila em caso de erro.

## Integração com o Amazon Lex V2

Os cinco blocos de interação têm timeout de 180 segundos. O export referencia dois bots com `TestBotAlias`. O arquivo contém as intenções esperadas pelo Connect. As frases de treinamento e os tipos de slot precisam ser configurados no Lex.

| Bot | Configuração esperada |
| --- | --- |
| `NomeCliente-ConectaSupport` | Intenção `NomeCliente` com slot `nome` |
| `opcoesmenu-connectasupport` | Intenções `opcao1` a `opcao6`, `voltarmenu` e `sair` |

Use o idioma português do Brasil nos dois bots. Para testar o menu, associe os números de 1 a 6 às respectivas intenções, 0 a `voltarmenu` e a palavra “sair” a `sair`. A interpretação de cada número depende do bloco que chamou o bot.

## Mapa de roteamento

| Menu principal | Próxima escolha | Fila inicial | Verificação antes da transferência |
| --- | --- | --- | --- |
| 1. Matrícula | 1. Realização, 2. Andamento, 3. Cancelamento | `MatriculaFila` | Available em `MatriculaFila` |
| 2. Cursos e treinamentos | 1. Cursos disponíveis, 2. Certificados e conclusões | `CursosFila` | Available em `CursosFila` |
| 3. Suporte técnico | Direta | `SuporteGeral` | Staffed em `CursosFila` |
| 4. Financeiro | 1. Boletos, 2. Negociação | `FinanceiroFila` | Sem Check staffing |
| 5. Notas e frequência | Direta | `SuporteGeral` | Staffed em `CursosFila` |
| 6. Outros assuntos | Direta | `SuporteGeral` | Staffed em `CursosFila` |

Os quatro menus usam blocos Loop independentes. Timeout e opção sem correspondência permitem até duas repetições após a tentativa inicial. Ao atingir o limite, o fluxo envia uma mensagem e desconecta. A intenção `sair` encerra com agradecimento. A intenção `voltarmenu` retorna ao menu principal nos três submenus.

<a id="verificacao-do-suporte-geral"></a>
### Verificação do suporte geral

Matrícula e Cursos consultam `NumberOfAgentsAvailable > 0` na própria fila. Sem agente disponível, ambos selecionam `SuporteGeral` e preservam o assunto original.

O bloco Check staffing logo após a seleção de `SuporteGeral` consulta `NumberOfAgentsStaffed > 0` em **CursosFila**. A consulta usa a equipe de Cursos para decidir se a transferência para o suporte geral pode prosseguir. Ela não muda a fila de destino.

* Se Cursos estiver sem equipe, o chat poderá encerrar mesmo com agentes disponíveis no suporte geral.
* Se houver equipe em Cursos, o fluxo poderá encaminhar para o suporte geral mesmo sem um agente livre nessa fila.

**Ajuste sugerido:** abra o Check staffing ligado à saída de sucesso do Set working queue de `SuporteGeral`. Selecione a fila de trabalho atual ou escolha `SuporteGeral` explicitamente. Mantenha **Staffed** para permitir espera quando a equipe estiver ocupada ou escolha **Available** para exigir um agente livre no momento da consulta. Teste novamente as opções 3, 5 e 6 e os dois caminhos de contingência.

O JSON público mantém a configuração recebida. Alterar globalmente o marcador de Cursos também afetaria o encaminhamento legítimo de Cursos.

### Falhas e capacidade

| Evento | Comportamento do fluxo |
| --- | --- |
| Erro ao definir uma fila ou consultar a equipe | Informa falha técnica e encerra |
| Verificação negativa após selecionar o suporte geral | Informa que os atendentes estão ocupados e encerra |
| `QueueAtCapacity` na transferência | Exibe mensagem de indisponibilidade e encerra |
| Erro genérico no menu ou na transferência | Informa falha técnica e encerra |
| Erro ao configurar a análise do chat | Continua para a definição de idioma |

O limite de capacidade da fila e a disponibilidade dos agentes são condições distintas. Para tornar a mensagem de capacidade mais precisa, uma opção é “Nossa fila está cheia no momento. Por favor, tente novamente mais tarde.”

<a id="importacao"></a>
## Importação

1. Em uma instância de teste do Amazon Connect, configure o horário, as quatro filas e um perfil de roteamento com o canal Chat. No laboratório, as quatro filas usam prioridade 1 e atraso de 0 segundos. Associe o perfil a um agente de teste.
2. Crie ou reutilize os dois bots Lex V2, prepare os modelos de idioma e associe os aliases à instância.
3. Faça uma cópia de `flows/flow-init-conecta-support.json` com o nome `flow-init-conecta-support.local.json`. O arquivo local está excluído do versionamento pelo padrão `*.local.json`.
4. Substitua todas as ocorrências dos marcadores da tabela na cópia local, inclusive em `Metadata`. Use os ARNs completos dos recursos de destino.

| Marcador | Recurso da instância |
| --- | --- |
| `__ARN_HORARIO__` | Horário de atendimento, originalmente Basic Hours |
| `__ARN_NOME__` | Alias do bot de identificação |
| `__ARN_MENU__` | Alias do bot de menus |
| `__ARN_MATRICULA__` | MatriculaFila |
| `__ARN_CURSOS__` | CursosFila |
| `__ARN_FINANCEIRO__` | FinanceiroFila |
| `__ARN_SUPORTE__` | SuporteGeral |

5. Em **Routing > Flows**, crie um fluxo de entrada e selecione **Save > Import flow**. Importe a cópia local, confira as referências e revise a verificação do suporte geral.
6. Salve e publique no ambiente de teste. Para usar o site, associe o widget de chat ao fluxo publicado, autorize o domínio do site e insira o snippet do widget na página.
7. Abra o painel do agente, selecione o estado Available e inicie uma conversa pelo site. Para testar equipes de forma independente, use perfis separados para Cursos e Suporte Geral.

## Observabilidade e privacidade

O fluxo solicita logs e análise de sentimento pelo Contact Lens em `pt-BR`. Na simulação de atendimento, a tela de análise exibiu a transcrição, a tendência de sentimento e os tempos de resposta. Para reproduzir a consulta, confira os recursos habilitados na instância e as permissões do usuário de teste.

A supressão de dados sensíveis está desativada tanto na análise quanto durante o chat. Use dados fictícios no laboratório. Antes de compartilhar capturas, revise nomes, transcrições e identificadores. Mantenha os exports originais fora do Git.

## Testes de aceitação

A simulação compartilhada mostra a transferência do pedido de cancelamento para um agente. Os demais cenários abaixo são um roteiro de verificação. A revisão do JSON não executou conversas na AWS.

| Cenário | Como testar | O que conferir |
| --- | --- | --- |
| Horário | Iniciar um chat fora do expediente | Mensagem com horário e desconexão |
| Nome opcional | Aguardar 180 segundos sem informar o nome | Valor `Cliente` e continuidade no menu |
| Cancelamento | Informar nome e escolher 1, depois 3, com agente livre | Assunto de cancelamento, aviso personalizado e chegada ao agente |
| Cursos | Escolher 2, depois 2, com agente livre | Certificados e conclusões em `CursosFila` |
| Financeiro | Escolher 4 e testar 1 e 2 separadamente | Boletos e negociação seguem para `FinanceiroFila` |
| Contingência | Deixar Matrícula indisponível e suporte disponível | O assunto é preservado ao selecionar `SuporteGeral` |
| Equipes independentes | Deixar Cursos sem equipe, manter suporte disponível e escolher 3 | Antes do ajuste, o fluxo pode encerrar. Depois, deve consultar o suporte |
| Navegação | Digitar 0 em um submenu e depois sair | Retorno ao menu principal e encerramento |
| Tentativas | Provocar três retornos consecutivos sem correspondência no mesmo menu | Duas repetições e encerramento |
| Capacidade | Testar com uma fila de laboratório cheia | Mensagem de indisponibilidade e desconexão |

## Referências da AWS

[Importação de fluxos](https://docs.aws.amazon.com/connect/latest/adminguide/contact-flow-import-export.html) · [Integração com Lex](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-lex.html) · [Check staffing](https://docs.aws.amazon.com/connect/latest/adminguide/check-staffing.html) · [Transfer to queue](https://docs.aws.amazon.com/connect/latest/adminguide/transfer-to-queue.html)
