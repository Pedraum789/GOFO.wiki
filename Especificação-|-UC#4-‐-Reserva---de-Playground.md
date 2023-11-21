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


  | UC #4
-- | --
Nome | Reserva   de Playground
Ator | Jogador
Descrição | Como   jogador, gostaria de poder fazer uma reserva de campo de jogo. Dessa forma,   poderei escolher o campo disponível e o horário livre no sistema, cujo status   seja disponível, e convidar minha equipe por e-mail.
Condição   Prévia | Após   o jogador ter se registrado
Condição   Pós | O   sistema confirma a reserva e o jogador pagará ao proprietário do campo usando   a carteira digital.
Critérios de Aceitação | Dado que o jogador faz a reserva do   campo de jogo, Quando o jogador escolhe o campo disponível encontrado no   sistema e os horários livres, e escolhe quantas horas deseja, além de enviar   um convite para sua equipe que jogará com ele, Então o aplicativo fará a   reserva do campo.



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
1 | O   jogador escolhe o parque disponível | 2- O   sistema verifica se o parque está disponível
3 | O   jogador escolhe o horário livre | 4- O   sistema verifica se o parque está disponível neste horário
4 | O   jogador convida sua equipe por e-mails | 4- O sistema enviará e-mails para eles   com detalhes sobre o parque e o horário disponível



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
1 | O   jogador escolhe um parque não disponível | 2- O   sistema recusa a reserva do parque e oferece outra opção
3 | O   jogador convida sua equipe por e-mails incorretos | 4- O sistema recusa o convite devido   aos e-mails incorretos



</body>

</html>
