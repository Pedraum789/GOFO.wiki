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


  | US #6
-- | --
Nome: | Buscar Parque   de Diversões
Ator: | Jogador
Descrição: | Descrição:   Como jogador, gostaria de poder buscar um parque de diversões para reservar   ou obter informações sobre ele. Portanto, eu uso o ícone de pesquisa para   fazer a busca.
Condição   Prévia: | O   jogador deve estar registrado no sistema para buscar parques de diversões.
Condição   Pós: | O   aplicativo deve permitir que o jogador veja os parques de diversões   disponíveis e seus horários, seja perto dele, em uma área específica ou   todos.
Critérios de Aceitação: | Dado que o jogador pode buscar parques   de diversões mais próximos para reservar, Quando o jogador clica no ícone de   pesquisa. Então ele pode encontrar os parques de diversões e filtrá-los pelas   horas e data que selecionar.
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


  | Ação | Resposta do Sistema
-- | -- | --
1 | O   jogador solicita ao sistema para buscar parques de diversões | 2- O aplicativo deve permitir que o   jogador veja os parques de diversões disponíveis e seus horários, seja perto   dele, em uma área específica ou todos.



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


  | Ação | Resposta do Sistema
-- | -- | --
1 | O   jogador solicita ao sistema para buscar parques de diversões | 2- O sistema responde que não há   parques de diversões mais próximos.
  |   | 3- O sistema mostra todos os parques de diversões no banco de dados.



</body>

</html>
