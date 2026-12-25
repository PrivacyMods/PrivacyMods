# Arquitetura do PrivacyBOT

## Visão geral

Uma única aplicação atende várias comunidades. A interface é o próprio Discord; o estado fica no banco.

| Camada | Responsabilidade |
|---|---|
| Interface | Comando `/painel`, botões, listas e formulários |
| Aplicação | Eventos do Discord, permissões e contexto do servidor |
| Domínios | Loja, atendimento, recrutamento, segurança, automação, mercado e comunidades de jogo |
| Regras de negócio | Cálculos e transições de estado, separados da interface nos domínios críticos |
| Dados | MongoDB |
| Integrações | Mercado Pago e provedores de IA |

## Caminho de uma interação

```mermaid
sequenceDiagram
    participant M as Membro
    participant D as Discord
    participant B as PrivacyBOT
    participant R as Regras
    participant DB as MongoDB
    M->>D: toca em um botão
    D->>B: interação
    Note over B: define o servidor atual
    B-->>D: confirma dentro do prazo
    B->>DB: lê o estado da comunidade
    B->>R: aplica a regra
    R->>DB: grava o novo estado
    B-->>D: atualiza a mesma mensagem
```

## Isolamento entre comunidades

O identificador do servidor é guardado no contexto **na entrada de cada evento**, antes de qualquer tarefa ser criada. Todo comando, botão ou formulário lê e grava os dados do servidor de onde veio. Rotinas em segundo plano não têm evento de origem, por isso percorrem os servidores declarando o contexto de cada um.

## Operação

- Serviço Linux gerenciado pelo `systemd`
- Atualização automática a partir de um ramo de produção
- Trava de instância única, com sinal de vida no banco
- Backup diário criptografado
- Diagnóstico por servidor e vigia de funcionamento
