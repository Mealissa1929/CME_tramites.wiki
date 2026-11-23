# Meu Primeiro Projeto: (Fluxo de pedidos Lanchonete Mesa de Bons Momentos - MBM)

### Nesta etapa você vê o CME Trâmites funcionando de verdade: um pedido de lanchonete que passa de criado a entregue em um script de 20 linhas. Ele usa o fluxo `fluxo/pedidos.json`, que já vem no projeto.



## O código

### Abra o arquivo `examples/pedidos/index.php` e cole:

```php
<?php
require_once __DIR__ . '/../../src/Estados.php';

// 1. Cria o pedido no estado inicial ("criado")
$id = Estados::criarProcesso('pedidos', [
    'cliente' => 'Maria',
    'item'    => 'X-Burger',
    'valor'   => 32.50,
]);

// 2. Pede as ações em sequência; a primeira é proposital (enviar sem pagar)
foreach (['enviar', 'pagar', 'enviar', 'entregar'] as $acao) {
    $r = Estados::transitar($id, $acao);
    echo ($r['sucesso'] ? '[OK]   ' : '[ERRO] ') . $r['mensagem'] . "\n";
}

// 3. Mostra o histórico salvo no banco
foreach (Registros::listar($id) as $h) {
    echo "{$h['acao']}: {$h['estado_anterior']} -> {$h['estado_novo']}\n";
}
```

### No terminal, na pasta principal do projeto, execute:

```bash
php examples/pedidos/index.php
```

### O resultado esperado é:

```text
[ERRO] O pedido precisa ter o pagamento confirmado antes de ser enviado.
[OK]   Ação 'pagar' realizada: criado → pago.
[OK]   Ação 'enviar' realizada: pago → enviado.
[OK]   Ação 'entregar' realizada: enviado → entregue.
criar:  -> criado
pagar: criado -> pago
enviar: pago -> enviado
entregar: enviado -> entregue
```

### Na primeira execução o framework cria sozinho o banco SQLite (`database/cme_tramites.sqlite`), sem nenhuma configuração.


## O que cada linha faz

### `require_once ... Estados.php`: carrega o motor do framework. Ele já carrega por conta própria a validação, os eventos, o histórico e a conexão com o banco.

### `Estados::criarProcesso('pedidos', [...])`: cria o pedido no estado inicial (`criado`). `'pedidos'` é o nome do arquivo `fluxo/pedidos.json`, e a lista traz os dados do pedido. Devolve o número do pedido, guardado em `$id`.

### `foreach ([...] as $acao)`: repete o passo seguinte para cada ação da lista. A primeira, `enviar`, é proposital: o pedido ainda não foi pago.

### `Estados::transitar($id, $acao)`: pede a ação. O framework confere o mapa de transições e as regras e, se tudo estiver certo, muda o estado. Devolve um array com `sucesso` e `mensagem`.

### `$r['sucesso']` e `$r['mensagem']`: dizem se a ação foi feita e por quê. Quando é recusada, a mensagem vem do fluxo e o pedido continua no estado em que estava.

### `Registros::listar($id)`: lê do banco uma linha de histórico para cada mudança. A primeira (`criar`) não tem estado anterior, por isso aparece vazia.



## Erros comuns

| Se aparecer | Causa | O que fazer |
|---|---|---|
| `php` não é reconhecido | O PHP não está no PATH do sistema | Reinstale ou adicione o PHP ao PATH e confira com `php -v` |
| `could not find driver` | A extensão `pdo_sqlite` está desligada | Confira com `php -m` e ative `extension=pdo_sqlite` no `php.ini` |
| `unable to open database file` | O PHP não consegue escrever na pasta `database/` | Dê permissão de escrita à pasta e rode de novo |
| `Failed to open stream` em `Estados.php` | O script não está em `examples/pedidos/` | Salve o arquivo nessa pasta, ou ajuste o caminho do `require_once` |
| `Fluxo 'pedidos' não encontrado` | O arquivo `fluxo/pedidos.json` não existe ou tem outro nome | Confira se ele está na pasta `fluxo/`, com o nome exato |
| `O valor do pedido está abaixo do mínimo` | O fluxo só deixa pagar pedidos de R$ 10 ou mais | Aumente o valor no `criarProcesso` |

[[voltar | CME Trâmites]]