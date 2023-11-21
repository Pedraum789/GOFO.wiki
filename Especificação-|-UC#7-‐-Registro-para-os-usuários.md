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


  | UC #7
-- | --
Nome | Relatório de Problemas
Ator: | Jogador
Descrição: | Como   jogador, gostaria de poder relatar problemas que enfrentei. Portanto, eu uso   a página de relatórios para enviar um relatório ao parque de diversões.
Condição   Prévia: | O   jogador deve estar registrado no sistema para fazer um relatório.
Condição   Pós: | O   aplicativo deve permitir que o jogador descreva seu problema ao reservar um   parque de diversões ou quando já reservou e enfrentou problemas com o   proprietário do parque.
Critérios de Aceitação: | Dado que o jogador pode fazer um   relatório descrevendo os problemas que enfrentou, Quando ele reserva um   parque de diversões ou já reservou e enfrentou problemas com o proprietário   do parque. Então ele faz um relatório e envia para o administrador do aplicativo   para resolver os problemas. Se o administrador não tiver nenhuma solução, ele   pode excluir o parque de diversões. Se o problema for resolvido, o   administrador pode reativar o parque.
Condição   Pós: | O   aplicativo deve permitir que o jogador veja os parques de diversões   disponíveis e seus horários, seja perto dele, em uma área específica ou   todos.
Critérios de Aceitação: | Dado que o jogador pode buscar parques   de diversões mais próximos para reservar, Quando o jogador clica no ícone de   pesquisa. Então ele pode encontrar os parques de diversões e filtrá-los pelas   horas e data que selecionar.
Condição Pós | O   jogador paga o valor da reserva ao proprietário do parque usando a carteira   digital.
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
1 | O   jogador relata o problema | 2- O administrador resolve o problema e   o sistema envia uma mensagem ao jogador informando que o problema foi   resolvido. O administrador pode reativar o parque de diversões.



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
1 | O   jogador relata o problema | 2- O sistema envia o relatório para o   administrador.
  |   | 3- O administrador não consegue resolver o problema, então o sistema   envia uma mensagem ao jogador informando que o problema não foi resolvido. O   administrador pode excluir o parque de diversões.



</body>

</html>
