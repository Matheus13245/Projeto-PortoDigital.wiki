Primeiramente, escolha uma forma de baixar os arquivos do projeto

Em "Code" tem o link para clonar, download do zip e abrir o projeto com GitHub Desktop

<img width="402" height="308" alt="image" src="https://github.com/user-attachments/assets/9da2507b-f774-41a4-adf6-f83899eb7742" />

Quando clonar o projeto pela primeira vez, vai vir faltando algumas dependências que o .gitignore apaga

A pasta do projeto deve vir assim

<img width="191" height="347" alt="image" src="https://github.com/user-attachments/assets/7f6d25bf-bd50-4fc7-990e-1742249109cf" />

Em seguida abra um terminal

<img width="639" height="419" alt="image" src="https://github.com/user-attachments/assets/65c999e5-8421-4f71-a8a0-009c32aa0931" />

E use o comando

npm install expo

Esse comando vai instalar o expo no projeto

Caso você nunca tenha usado o expo, pode aparecer uma solicitação para permitir a instalação, é só apertar y

Depois de finalizar a instalação vamos precisar criar a build que vai rodar no emulador/celular

Use o comando `npx expo run`

Esse é o comando padrão para abrir o aplicativo no telefone

Na primeira vez que rodar esse comando o processo vai demorar bastante

Cerca de 10 a 20 minutos 

Mas das próximas vezes vai ser bem mais rapido

esse comando vai primeiramente vai criar a build, que seria como se fosse o aplicativo

e nas vezes seguintes só vai ser iniciado a build

Abrindo direto pelo telefone não funciona é preciso rodar o comando toda vez que for abrir o projeto

mas não precisa rodar abrir novamente, se você só salvar as alterações no visual studio o aplicativo altera as modificações na hora

sem precisar abrir e fechar o aplicativo a cada modificação

**Vou deixar todos os comandos utilizados aqui**

npm install expo

npx expo run

crtl + s (Salva as alterações do projeto)







