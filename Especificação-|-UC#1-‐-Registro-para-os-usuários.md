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


  | UC #1
-- | --
Nome | Registro para os usuários
Atores | Jogador, proprietário do playground
Descrição | Como jogador, proprietário do playground,   gostaria de poder inserir minhas informações para criar meu perfil. Eu   adicionarei meu nome, ID, senha, e-mail, número de telefone e localização   padrão como minhas informações para ter um perfil.
Condição Prévia | Informações dos usuários para se registrar   no sistema
Condição Pósvia | Página de Perfil do Usuário
Critérios de   Aceitação | Dado que estou   na página de cadastro, quando preencho o "Nome de Usuário" e   "Senha" e "e-mail" e outros campos com minhas credenciais   de autenticação e clico no botão de Cadastro, então o sistema criará um   perfil para mim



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
1 | Usuário   insere o nome | Sistema   salva os dados até a verificação
3 | Usuário   insere o e-mail | Sistema   salva os dados até a verificação
5 | Usuário   insere a senha | Sistema   salva os dados até a verificação
7 | Usuário   insere o número | Sistema   salva os dados até a verificação
9 | Usuário   insere a localização padrão | Sistema   salva os dados até a verificação
11 | Usuário   clica em enviar | Sistema salva os dados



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
1 | Usuário   insere números no nome ou um domínio de email incorreto | O sistema se recusa a aceitar os dados   incorretos



</body>

</html>
