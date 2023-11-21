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



  | UC #3
-- | --
Nome | Cancelar   Reserva
Ator | Jogador
Descrição | Como   jogador, gostaria de poder cancelar a reserva do campo de jogo. Dessa forma,   poderei solicitar o cancelamento da reserva do campo de jogo, mas deve ser   dentro do período de cancelamento.
Condição   Prévia | O   jogador reservou o campo no sistema
Condição   Pós | O   aplicativo deve cancelar a reserva e atualizar esse horário para ficar   disponível no sistema.
Critérios de Aceitação | Dado que o jogador pode acessar a   página de cancelamento de reserva e destruí-la ou cancelar seu time favorito,   Quando ele pressionar o botão de cancelamento da reserva, Então o sistema   removerá a reserva e tornará esse horário disponível novamente.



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
1 | O   jogador solicita o cancelamento da reserva | 2- O   sistema permite que o jogador ou dono do parque edite seu perfil
3 | O   jogador ou dono do parque edita suas informações | 4- O   sistema atualiza o perfil com os novos dados
4 | Após   o jogador ter feito alterações em seu perfil e o sistema aprovar | 4- O sistema altera o status do parque   para disponível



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
1 | O   jogador solicita o cancelamento da reserva | 2- O sistema verifica se o período de   cancelamento foi concluído. O sistema não pode cancelar ou atualizar.



</body>

</html>
