# Estudos de caso

Três problemas reais do projeto, a decisão tomada e o que ela custa.

## 1. Publicar sem derrubar o serviço

**Problema.** O bot atende o tempo todo e é mantido sem uma equipe de operação disponível.

**Decisão.** O servidor verifica o ramo de produção a cada 10 minutos. A versão nova é extraída em uma pasta separada e só substitui a atual se passar pelos testes e pelo teste de carga dos módulos. Depois do reinício, o serviço precisa continuar ativo, sem reinícios e sinalizar que está pronto. Caso contrário, a versão anterior volta.

**Custo.** A publicação leva dezenas de minutos, porque a máquina é pequena e testa tudo antes. Trocamos velocidade por previsibilidade.

## 2. Um servidor não pode enxergar o outro

**Problema.** O código nasceu para uma comunidade. Passar o identificador do servidor por todas as funções seria uma mudança grande e fácil de esquecer em algum ponto.

**Decisão.** O identificador é definido no contexto de execução na entrada de cada evento. As tarefas criadas a partir dele herdam uma cópia.

**Custo.** O isolamento fica implícito: rotinas em segundo plano precisam declarar o contexto, e isso tem de ser lembrado e testado.

## 3. Uma cobrança por vez

**Problema.** No celular, um toque repetido é comum. Duas cobranças ou dois envios de dinheiro não são aceitáveis.

**Decisão.** O pedido é marcado como em processamento antes de chamar o serviço de pagamento, as chamadas financeiras levam chave de idempotência e uma trava impede duas hospedagens de atender ao mesmo tempo.

**Custo.** Quando a resposta de um envio é duvidosa, o sistema não tenta de novo às cegas: ele consulta a situação antes, e o caso pode exigir a conferência da equipe.
