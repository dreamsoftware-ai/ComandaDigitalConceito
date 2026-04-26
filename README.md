# Comanda Eletronica

Aplicacao simples de comanda eletronica com arquitetura cliente-servidor, backend em Node.js/Express/SQLite/Socket.IO e frontend em HTML/CSS/JavaScript puro.

## Recursos

- Login simples com usuario e senha persistidos no SQLite
- Gestao de mesas com criacao, listagem e status `livre` ou `ocupada`
- Abertura e fechamento de comandas por mesa
- CRUD completo de produtos do cardapio
- Inclusao de itens na comanda com observacoes
- Tela da cozinha atualizada em tempo real via Socket.IO
- Atualizacao automatica dos status dos itens em todas as telas conectadas

## Estrutura

```text
backend/
  controllers/
  database/
  models/
  routes/
frontend/
  pages/
  scripts/
  styles/
server.js
package.json
```

## Credenciais iniciais

- Usuario: `admin`
- Senha: `1234`

Tambem existe um segundo usuario de apoio:

- Usuario: `atendente`
- Senha: `1234`

## Como rodar

1. Instale as dependencias:

```bash
npm install
```

2. Inicie o backend:

```bash
node server.js
```

3. Abra o frontend no navegador:

- Abra o arquivo `frontend/pages/login.html`
- Para acompanhar a cozinha em paralelo, abra tambem `frontend/pages/kitchen.html` em outra aba ou dispositivo

4. Backend padrao:

- API REST: `http://localhost:3000`
- Socket.IO: `http://localhost:3000`

## Fluxo principal

1. Faca login na tela inicial.
2. Cadastre ou selecione uma mesa.
3. Ao entrar no cardapio de uma mesa, a comanda e aberta automaticamente caso ainda nao exista.
4. Adicione produtos com quantidade e observacoes.
5. A cozinha recebe os itens em tempo real.
6. Atualize os status na tela da cozinha:
   - `pending` -> `preparing`
   - `preparing` -> `done`
7. A tela da comanda reflete as mudancas automaticamente.
8. Feche a comanda quando terminar o atendimento.

## Endpoints principais

### Auth

- `POST /login`

### Mesas

- `GET /tables`
- `POST /tables`
- `PUT /tables/:id`

### Comandas

- `POST /orders`
- `GET /orders/:table_id`
- `PUT /orders/:id/close`

### Cardapio

- `GET /products`
- `POST /products`
- `PUT /products/:id`
- `DELETE /products/:id`

### Pedidos

- `POST /orders/:id/items`
- `GET /orders/:id/items`
- `PUT /items/:id/status`

### Apoio para cozinha

- `GET /kitchen/items`

## Eventos Socket.IO

- `new_order_item`
- `update_item_status`

Eventos auxiliares usados pela interface:

- `table_updated`
- `order_closed`

## Banco SQLite

O arquivo do banco e criado automaticamente em:

```text
backend/database/comanda.sqlite
```

Ao iniciar o servidor pela primeira vez, o sistema cria:

- tabelas `users`, `tables`, `orders`, `products` e `order_items`
- usuarios iniciais
- mesas de exemplo
- produtos de exemplo

## Observacoes

- O frontend foi mantido separado do backend e pode ser aberto diretamente no navegador.
- As paginas usam o arquivo local `node_modules/socket.io-client/dist/socket.io.min.js`, entao execute `npm install` antes de abrir o frontend.
- O sistema foi pensado para rodar localmente, sem depender de servicos externos.
