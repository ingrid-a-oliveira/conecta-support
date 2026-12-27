# Conecta Support

Central de atendimento por chat da **Conecta Academy**, uma instituição de ensino fictícia. Desenvolvi este laboratório para acompanhar uma conversa desde a primeira mensagem no site até o atendimento humano e a análise da interação.

No teste de cancelamento de matrícula, por exemplo, a aluna escolhe **1** no menu principal e **3** no submenu. O fluxo registra o assunto, consulta a disponibilidade da equipe de matrícula e usa o nome da aluna ao anunciar a transferência. O agente recebe o histórico da conversa.

[Guia técnico e testes](docs/guia-tecnico.md) · [Fluxo do Amazon Connect](flows/flow-init-conecta-support.json)

## Arquitetura

```mermaid
flowchart TB
    A["Site da Conecta Academy no Amazon S3"] --> B["Widget de chat"]
    B --> C{"Amazon Connect<br/>Dentro do horário?"}
    C -->|Não| D["Informar horário e encerrar"]
    C -->|Sim| E["Identificação e menu"]
    E <-->|Nome e intenções| L["Amazon Lex V2"]
    E --> F["Registrar assunto e definir fila"]
    F --> G["Matrícula e Cursos"]
    F --> H["Financeiro"]
    F --> I["Suporte geral"]
    G -->|Agente disponível| T["Anunciar transferência"]
    G -->|Sem agente disponível| I
    I --> J{"Equipe de Cursos presente?"}
    J -->|Sim| T
    J -->|Não| K["Informar indisponibilidade e encerrar"]
    H --> T
    T --> Q["Transferir para a fila selecionada"]
    Q --> P["Agente com perfil de roteamento"]
    P -.-> X["Contact Lens<br/>Sentimento e tempos de resposta"]
```

O diagrama resume os caminhos principais do fluxo exportado. **Ponto de atenção:** a verificação após `SuporteGeral` consulta `CursosFila`. Isso pode impedir uma transferência mesmo com agentes no suporte. O [guia técnico](docs/guia-tecnico.md#verificacao-do-suporte-geral) explica como reproduzir e corrigir esse comportamento.

## Decisões de atendimento

* O nome é opcional. Se a pessoa não responder em três minutos, o atendimento continua com o tratamento genérico “Cliente”.
* Os quatro menus permitem duas novas tentativas em caso de silêncio ou opção não reconhecida. Nos submenus, a opção **0** volta ao menu principal.
* Matrícula e Cursos usam o suporte geral como alternativa quando não há agentes disponíveis. Financeiro segue diretamente para a transferência.
* O fluxo habilita logs e configura o Contact Lens para analisar o sentimento em português. Na simulação, foi possível consultar a transcrição e comparar os tempos de resposta da cliente e do agente.

## Como reproduzir

O [JSON](flows/flow-init-conecta-support.json) contém os 51 blocos do fluxo de contato. Os identificadores dos recursos AWS foram substituídos por marcadores. Para testar em outra instância, configure os dois bots do Lex, as quatro filas e o horário de atendimento. Depois, siga o [procedimento de importação](docs/guia-tecnico.md#importacao).

O site, o widget e as configurações da instância ficam fora deste pacote. O guia inclui a configuração de referência e os cenários de teste.

**Autora:** Ingrid Oliveira
