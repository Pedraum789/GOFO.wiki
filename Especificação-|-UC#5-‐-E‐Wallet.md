<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Ufal/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Ufal/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


  | UC #5
-- | --
Nome | E-Wallet
Ator | Jogador,   Proprietário do Parque
Descrição | Como   jogador ou proprietário do parque, gostaria de poder transferir dinheiro para   o proprietário do parque. Dessa forma, poderei pagar o valor da reserva   usando a carteira digital.
Condição   Prévia | O   jogador está registrado na aplicação e tem uma reserva no parque.
Condição   Pós | O   jogador paga o valor da reserva ao proprietário do parque usando a carteira   digital.
Critérios de Aceitação | Dado que o jogador transfere dinheiro   para o proprietário do parque usando a carteira digital, Quando o jogador   insere seu ID ou número da conta e escreve a senha, Então o jogador paga o   valor da reserva ao proprietário do parque.



</body>

</html>

***

Fluxo Principal

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Ufal/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Ufal/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


  | Ação | Resposta do   Sistema
-- | -- | --
1 | O   jogador insere o ID e a senha | 2- O   sistema verifica o ID e a senha
3 | O   jogador envia o dinheiro da reserva | 4- O sistema verifica a quantia de   dinheiro e o envia para a conta do proprietário do parque



</body>

</html>

***
Fluxo de Exceção

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Ufal/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Ufal/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


  | Ação | Resposta do   Sistema
-- | -- | --
1 | O   jogador insere uma senha ou ID incorreto | 2- O   sistema solicita que o jogador insira novamente o ID e a senha
3 | O   jogador envia dinheiro, mas não é suficiente | 4- O sistema recusa a reserva e   solicita que o jogador tenha dinheiro suficiente para a reserva do parque



</body>

</html>

