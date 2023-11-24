# Caso de Uso

| Especificação | Fluxo | Esperado | Obtido |
| ------- | -------- | -------- | -------- |
| UC#1 | Principal | Usuário faz o cadastro sem erros | Usuário fez o cadastro sem erros |
| UC#1 | Exceção | Usuário utiliza número ao invés de letras e o sistema retorna erro | Usuário utilizou número ao invés de letras e o sistema retornou erro |
| UC#2 | Principal | Adicionar o playground corretamente | Adicionado o playground corretamente |
| UC#2 | Exceção | Ao não utilizar corretamente os campos, deve mostrar um erro | Não mostrou erro ao utilizar os campos incorretamente |
| UC#3 | Principal | O usuário cancela o booking do playground| O usuário não consegue acessar o playground para fazer o booking, muito menos cancelar |
| UC#3 | Exceção | O usuário cancela o booking do playground e o sistema diz que não pode cancelar no momento | O usuário não consegue acessar o playground para fazer o booking, muito menos cancelar |
| UC#4 | Principal | O usuário tenta fazer um booking do playground criado | O usuário não consegue acessar o booking criado |
| UC#4 | Exceção | Ao indicar um playground não cadastrado, retornar um erro | Ao indicar um playgroung não cadastrado o sistema retornou erro |
| UC#5 | Principal | O usuário tem que depositar para o booking | O usuário depositou para o booking |
| UC#5 | Exceção | O usuário tem que depositar uma quantia não equivalente e diz que não é possível | O usuário deposita mesmo com o valor sendo menos do que o permitido |
| UC#6 | Principal | O usuário deve buscar o playgorund | O usuário não conseguiu buscar o playground |
| UC#6 | Exceção | O usuario tenta buscar algum playground que não está perto | O usuário não consegue buscar nenhum playground |
| UC#7 | Principal | Ao enviar um report deve enviar um email para o usuário que foi solicitado o report | Não foi enviado o email para o usuário e o sistema permitiu que foi adicionado o report para o usuário logado |
| UC#7 | Exceção | Ao enviar um report, deve ser enviado para um adm, e o adm deve conseguir visualizar essa mensagem e tenta apagar o playground | Não foi enviado o email para o usuário adm, logo não tem como ser apagado o playground |
| UC#8 | Principal | Cria um time e envia um email para o membro | Criou o time, mas não enviou o email |
| UC#8 | Exceção | Cria um time e envia não envia o email para o lider | Criou o time, mas não enviou o email para o lider |

## UC#1 ‐ Registration for the users

### Fluxo principal
![image](https://github.com/Pedraum789/GOFO/assets/35739467/81302e05-4b35-4953-ae37-bd25f17bfe15)

### Fluxo de exceção
![image](https://github.com/Pedraum789/GOFO/assets/35739467/00a87208-6985-428c-9cdc-adb962c819ff)

## UC#2 ‐ Registration for the playground

### Fluxo principal
![image](https://github.com/Pedraum789/GOFO/assets/35739467/cec77e19-dc5b-4629-ac23-c44f75d59cb1)

### Fluxo de exceção
![image](https://github.com/Pedraum789/GOFO/assets/35739467/33a7d333-4dfa-4cbd-9861-ccb9dbe83420)


## UC#3 ‐ Cancel booking

### Fluxo principal/Fluxo exceção
![image](https://github.com/Pedraum789/GOFO/assets/35739467/5eddc5ad-28b3-441c-89f6-c6af2d8c6865)
![image](https://github.com/Pedraum789/GOFO/assets/35739467/d2461c4a-7f9d-4fe0-b2eb-c166e31ccd69)

## UC#4 ‐ Booking

### Fluxo principal
![image](https://github.com/Pedraum789/GOFO/assets/35739467/5abeccec-4c2c-4088-ae39-a28efb1ff018)
![image](https://github.com/Pedraum789/GOFO/assets/35739467/3849720c-7c31-46db-b836-022904c48fc2)

### Fluxo de exceção
![image](https://github.com/Pedraum789/GOFO/assets/35739467/948159e5-1739-4753-a8d9-e9865699bcb5)

## UC#5 ‐ E‐Wallet

### Fluxo principal

![image](https://github.com/Pedraum789/GOFO/assets/101369072/2ec17c10-ad30-469a-998d-e4abfe1e6141)

### Fluxo de exceção
![image](https://github.com/Pedraum789/GOFO/assets/35739467/c94824b9-3ffa-4c0e-b6dc-4c19887e0110)


## UC#6 ‐ Search For Playground

### Fluxo principal
![image](https://github.com/Pedraum789/GOFO/assets/101369072/06affb74-94e6-4ffd-a142-5a9844b1cb85)

![image](https://github.com/Pedraum789/GOFO/assets/101369072/60ce9407-928d-452a-93ac-d94fc4cb44ac)

## UC#7 ‐ Reporting

### Fluxo principal/Fluxo exceção

![image](https://github.com/Pedraum789/GOFO/assets/101369072/2c2ae490-9ecb-47c1-94a2-27f6d33b1d6c)

## UC#8 ‐ Create Team

### Fluxo principal
![image](https://github.com/Pedraum789/GOFO/assets/35739467/be9686fe-3bff-451f-8f48-0ea9a86e984d)

### Fluxo exceção
![image](https://github.com/Pedraum789/GOFO/assets/35739467/c3fdf971-2b9f-400b-92d3-dcb70b7cb06f)

