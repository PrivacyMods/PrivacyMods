<picture>
  <source media="(max-width: 600px)" srcset="assets/cabecalho-m.svg">
  <img src="assets/cabecalho.svg" width="100%" alt="Privacy Applications Group: engenharia de bots para Discord">
</picture>

<p align="center">
  <a href="https://privacymods.github.io"><img src="assets/botao.svg" width="460" alt="Abrir a experiência interativa"></a>
</p>

## Sobre

Desenvolvemos e operamos o **PrivacyBOT**, uma plataforma de administração para comunidades no Discord. Vendas, atendimento, recrutamento, segurança e automação em um só produto, configurado por um painel e isolado por servidor.

<picture>
  <source media="(max-width: 600px)" srcset="assets/metricas-m.svg">
  <img src="assets/metricas.svg" width="100%" alt="68 comandos, 22 módulos, 170 mil linhas de Python e 578 testes">
</picture>

## PrivacyBOT

<picture>
  <source media="(max-width: 600px)" srcset="assets/escopo-m.svg">
  <img src="assets/escopo.svg" width="100%" alt="Áreas do PrivacyBOT">
</picture>

<details>
<summary>Ver em texto</summary>
<br>

| Domínio | Escopo |
|---|---|
| **Comércio** | Catálogo, carrinho, PIX, entrega automática, cupons, cashback, saldo e relatórios |
| **Mercado entre membros** | Curadoria de anúncios, pagamento retido, disputa, reembolso e controle financeiro |
| **Atendimento** | Tickets com responsável, prioridade, sigilo, histórico e avaliação |
| **Recrutamento** | Formulários com vários tipos de pergunta, aprovação e gestão de cargos |
| **Segurança** | Moderação, automoderação, anti-link e anti-fake |
| **Automação** | Boas-vindas, verificação, tarefas agendadas, contadores e sorteios |
| **Comunidades de jogo** | Estrutura de servidor, equipes, salas de voz e gestão de facção |
| **Inteligência artificial** | Assistente no servidor e apoio à moderação |
| **Plataforma** | Planos e extensões por servidor, personalização, diagnóstico e backup |

</details>

<details>
<summary><b>Experiência de uso</b></summary>
<br>

- Um único comando, `/painel`, visível apenas para quem o abriu
- Botões e listas de seleção no lugar de comandos e digitação, pensados para o celular
- A mesma tela é atualizada a cada ação, sem acumular mensagens
- Identidade visual consistente, com as cores e os emojis de cada comunidade
</details>

## Arquitetura

<picture>
  <source media="(max-width: 600px)" srcset="assets/mapa-m.svg">
  <img src="assets/mapa.svg" width="100%" alt="Mapa do sistema completo do PrivacyBOT e como as partes se conectam">
</picture>

## Entrega e operação

<picture>
  <source media="(max-width: 600px)" srcset="assets/entrega-m.svg">
  <img src="assets/entrega.svg" width="100%" alt="Desenvolvimento, publicação, verificação, troca e retorno automático">
</picture>

## Decisões de engenharia

<picture>
  <source media="(max-width: 600px)" srcset="assets/decisoes-m.svg">
  <img src="assets/decisoes.svg" width="100%" alt="Decisões de engenharia">
</picture>

<details>
<summary>Ver em texto</summary>
<br>

| Problema | Decisão |
|---|---|
| A configuração de um servidor não pode afetar outro | Contexto de comunidade em toda leitura e escrita |
| O Discord exige resposta em poucos segundos | Confirmar a interação antes de chamar serviços externos |
| Um toque repetido não pode gerar duas cobranças | Estado intermediário e chaves de idempotência |
| Uma versão com defeito não pode derrubar o serviço | Testes antes da troca e retorno automático |
| Duas máquinas não podem atender ao mesmo tempo | Trava de instância única |
| O banco não pode crescer para sempre | Retenção definida e limpeza de dados encerrados |
| Perda de dados precisa ter volta | Backup diário criptografado |

</details>

## Stack

<picture>
  <source media="(max-width: 600px)" srcset="assets/stack-m.svg">
  <img src="assets/stack.svg" width="100%" alt="Tecnologias usadas">
</picture>

<details>
<summary>Ver em texto</summary>
<br>

| Camada | Tecnologia |
|---|---|
| Linguagem | Python 3.11 |
| Discord | disnake, Components V2 |
| Dados | MongoDB Atlas |
| Pagamentos | API do Mercado Pago |
| Infraestrutura | Linux, systemd, Oracle Cloud, Docker |

</details>

## Documentação

| Documento | Conteúdo |
|---|---|
| [Arquitetura](docs/ARQUITETURA.md) | Camadas, caminho de uma interação e isolamento |
| [Estudos de caso](docs/ESTUDOS-DE-CASO.md) | Problemas reais, decisões e custos |
| [Como começar](docs/COMECAR.md) | Primeiros passos para administrar um servidor |
| [Novidades](docs/NOVIDADES.md) | O que mudou em cada versão |
| [Segurança](SECURITY.md) | Cuidados e como avisar uma falha |

## Atividade

<picture>
  <source media="(max-width: 600px)" srcset="assets/atividade-m.svg">
  <img src="assets/atividade.svg" width="100%" alt="Contribuições nos últimos 12 meses">
</picture>

---

<sub>O código do PrivacyBOT é privado. Nunca pedimos senhas, tokens ou códigos de verificação.<br>© Privacy Applications Group</sub>
