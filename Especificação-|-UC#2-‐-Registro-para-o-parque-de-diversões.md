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


  | UC #2
-- | --
Nome | Registro   para o parque de diversões
Ator | Dono   do parque de diversões
Descrição | Como   proprietário de um parque de diversões, gostaria de poder inserir as   informações do meu parque de diversões para adicioná-lo à aplicação. Assim,   poderei adicionar as informações do meu parque, como nome, localização,   tamanho, horas disponíveis, preço por hora e período de cancelamento.
Condição   Prévia | Informações   do Parque de Diversões
Condição   Pós | Página   de Informações do Parque de Diversões
Critérios de Aceitação | Dado que o proprietário do parque de   diversões está na página de criação do parque, Quando ele preenche os campos   "localização", "horas disponíveis" e "preço por   hora", entre outros, e clica no botão "Enviar solicitação para o   administrador", Então o sistema enviará uma solicitação para o   administrador e criará o parque de diversões.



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
1 | Inserir   a localização | O   sistema salva os dados até a verificação
3 | Inserir   o tamanho | O   sistema salva os dados até a verificação
5 | Inserir   as horas disponíveis | O   sistema salva os dados até a verificação
7 | Inserir   o preço por hora | O   sistema salva os dados até a verificação
9 | Inserir   o período de cancelamento | O   sistema salva os dados até a verificação
11 | Clicar   em enviar solicitação para o admin | O sistema salva os dados e cria o   parque de diversões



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
1 | Usuário   não preenche um campo dos campos de entrada | O sistema envia a mensagem "Por   favor, preencha este campo".



</body>

</html>
