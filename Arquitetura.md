# Como o framework funciona por dentro?
O framework utiliza o padrão Máquina de Estados. Nesse modelo, todo processo está em um estado por vez e só pode mudar quando alguém solicita uma ação permitida.

O framework trabalha com três elementos principais: estados, ações e regras. Ele verifica se uma mudança pode acontecer e controla todo o processo, impedindo transições que não foram autorizadas.

# Conceitos principais
## 1. Mapa de transições
Define a partir de qual estado e por meio de qual ação o processo pode chegar a um novo estado.

Por exemplo:

Aberto --aprovar--> Aprovado
Aberto --cancelar--> Cancelado
Aprovado --concluir--> Concluído
O que não estiver definido no mapa de transições é considerado proibido pelo framework.

## 2. Requisitos para a mudança de estado
São as condições que precisam ser cumpridas para que uma transição aconteça.

Exemplos:

Um campo obrigatório precisa estar preenchido.
Um valor mínimo precisa ser atingido.
O responsável precisa aprovar.
Um documento precisa estar anexado.
Se alguma condição não for atendida, a mudança é recusada e o framework retorna uma mensagem de erro explicando o motivo.

## 3. Eventos e histórico
Os eventos são ações executadas antes ou depois de uma mudança de estado, como registrar uma mensagem, atualizar um campo ou simular o envio de uma notificação.

O histórico registra cada transição realizada, armazenando informações como:

Estado anterior.
Novo estado.
Data da modificação.
Ação realizada.
Justificativa.
Esses registros permitem acompanhar o caminho percorrido pelo processo e recuperar suas informações posteriormente.

# Como funciona o motor?
O funcionamento segue esta sequência:
1. Estado atual: o motor identifica em qual estado o processo se encontra.
2. Ação solicitada: recebe a ação que o usuário deseja realizar.
3. Consulta ao mapa de transições: verifica se existe uma transição definida para o estado atual e a ação solicitada.
4. Verificação das regras: confere se todas as condições necessárias para a mudança foram cumpridas.
5. Decisão:
   Se permitido: o motor executa os eventos configurados.
   Se recusado: o motor bloqueia a mudança e retorna uma mensagem explicando o motivo.
6. Atualização do estado: se a mudança for permitida, o processo passa para o novo estado.
7. Registro do histórico: registra o estado anterior, o novo estado, a data, a ação e a justificativa.
8. Armazenamento: salva as informações no banco de dados ou em arquivo, permitindo recuperar o processo posteriormente.

# Resumo
A arquitetura do framework é baseada em uma Máquina de Estados, que controla as mudanças de etapa de um processo por meio de um mapa de transições e requisitos de validação. Além disso, permite executar eventos, registrar o histórico e armazenar os dados para que os processos possam ser recuperados posteriormente.

[[voltar | CME Trâmites]]