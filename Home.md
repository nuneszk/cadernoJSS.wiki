# Caderno JS 

## 1- Tutorial - como exibir um documento HTML

* Passo 1: Primeiro precisamos criar um documento HTML usando os comandos e as metas tags basicas

`    <!DOCTYPE html>`
    `<html lang="pt-br">`
    `<head>`
    `<meta name="author" content="Wendell nunes">`
    `<meta name="description" content="">`
    `<meta name="keywords" content="">`
    `<meta charset="UTF-8">`
    `<meta http-equiv="X-UA-Compatible" content="IE=edge">`
    `<meta name="viewport" content="width=device-width, initial-scale=1.0">`

`</head>`

`<body>`
`<h3>click no botão para exibir data e hora</h3>`



;
* Passo 2: Em seguida criar um documento Java script com o nome desejado;
* Passo 3: Criar uma frase e um botão basicos para exibir na sua pagina html o comando do botão sera ( `"<button type="button" onclick="NOME QUE DESEJAR ()">data e hora</button>"` );
* Passo 4: Vá no google e pesquise "w3schools java script" e pegue o codigo do Botão na parte de baixo da pagína;
* Passo 5: Copie e cole no documento java que você criou anteriormente;
* Passo 6: Agoras iremos fazer a conexão do documento java e do documento html para ser exibida na sua pagína;
* Passo 7: Iremos colocar o seguinte comando ( "`<script src="NOME DESEJADO.JS"></script>`" ) dentro do comando "body";
* Passo 8: Com isso você dara um "CTRL S" para salvar as alteraçoes que você fez;
* Passo 9: partiremos para o Documento java que você criou, dentro desse documento iremos colocar o comando que fara que quando o botão for clicado ele ixibirar a data e hora do seu páís;
* Passo 10: Dentro desse documento você irar colocar o seguinte comando   

   `  function wendell()`
     `{`
     `document.getElementById("nunes").innerHTML=Date()`
     `}`

 Dar um " CTRL S" para salvar as alteraçoes;
* Passo 11: Abrir seu site e teste para ver se tudo esta fucionando e se esta como desejado;
* Passo 12: Agora iremos colocar ele no servidor usando o xampp
* Passo 13: Procurar o xampp em seu computador, se não tiver por favor baixar;
* Passo 14: Abrir ele e ligar todos os servidores;
* Passo 15: Feito isso colocar a sua pasta html dentro da pasta "htdocs" localizada dentro da pasta "xampp" localizada no "disco local (C:)"
* Passo 16: Para testar escrever no se navegador "LOCALHOST/nome da pasta colocada dentro do xamp" lembrando que nao pode conter espaçamento no nome da pasta,pronto está criada o seu site html com java scrpit.
