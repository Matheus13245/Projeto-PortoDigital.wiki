# O que vamos usar

Node.js

Visual Studio Code

Android Studio

Configurar as Váriaveis de Ambiente

Emulador ou Telefone
Para Testar a Aplicação

Para rodar o código:

`npx expo run`

`android`

# Instalando o Node.js

O Primeiro passo para configurar o ambiente de desenvolvimento é instalar o Node.js no link a seguir;

https://nodejs.org/pt/download

<img width="493" height="383" alt="image" src="https://github.com/user-attachments/assets/9802b076-0a36-4723-92d3-b36bc2f76adf" />

Essa parte é só seguir e instalar o Noje.js na máquina

Na tela “Tools for Native Modules”, deixe a opção **desmarcada**.

<img width="493" height="383" alt="image" src="https://github.com/user-attachments/assets/c8423144-ec99-452e-9471-8fe3d54a6b0b" />

A gente provavelmente não vai usar esses módulos

Caso a gente precise ou ocorra algum erro do tipo `node-gyp` da pra instalar manualmente depois


# Instalando o Android Studio

Pro próximo passo vamos instalar o Android Studio

Mesmo não utilizando o emulador do Android Studio ele é necessário pois ele que vai instalar o SDK

https://developer.android.com/studio?hl=pt-br

O arquivo é um pouco grande então pode demorar um pouco

<img width="497" height="384" alt="image" src="https://github.com/user-attachments/assets/da3a8a18-b1b7-414a-aff2-7440735c5675" />

Da mesma forma que o Node.js, no Android Studio é só seguir até a instalação do arquivo no computador

A instalação também pode demorar um pouco



# Instalando o JDK

O proximo passo vai ser instalar o JDK

https://www.oracle.com/br/java/technologies/downloads/

A versão que estou usando do JDK é a 21.0.9 

Tentei usar a versão mais recente mas está dando erro então recomendo usar o JDK 21

<img width="1370" height="522" alt="image" src="https://github.com/user-attachments/assets/3de9a1b2-d5bc-421d-a536-bd12e4a4fae9" />

Aqui da mesma forma que os outros é só seguir, única coisa necessária é memorizar o caminho de instalação

<img width="475" height="61" alt="image" src="https://github.com/user-attachments/assets/e851755b-3bef-4787-a475-ec854744a9b1" />


<img width="494" height="374" alt="image" src="https://github.com/user-attachments/assets/74e54167-8f60-48d2-8f34-0d4b91b72fc0" />


#  Criar as Variáveis de Ambiente

Esse próximo passo pode alterar de acordo com o sistema operacional, mas não deve fazer tanta diferença.

Vá em Sistema -> Configurações avançadas do sistema

<img width="861" height="183" alt="image" src="https://github.com/user-attachments/assets/3dc589a7-d4ea-4da4-847d-6aa6f9ad34ed" />

O próximo passo vai ser ir em Variáveis de Ambiente

<img width="403" height="466" alt="image" src="https://github.com/user-attachments/assets/9c805458-0d89-45ec-88cd-6459da76c6ac" />

Aqui dentro vamos criar 3 novas variáveis

<img width="615" height="575" alt="image" src="https://github.com/user-attachments/assets/06a28889-b968-4c38-a2c2-594cccd88b4a" />

##  Primeira Variável

<img width="651" height="164" alt="image" src="https://github.com/user-attachments/assets/d75beb4f-e1fb-42d2-a30a-0da2cb43cac5" />

Digite o nome da variável exatamente assim

JAVA_HOME

Em valor da variável bote o caminho da pasta do JDK

No meu o caminho é o seguinte: C:\Program Files\Java\jdk-21

##  Segunda Variável

<img width="649" height="162" alt="image" src="https://github.com/user-attachments/assets/1e563cf5-1908-494f-b79d-c5c38fda92fc" />

Da mesma forma que o primeiro digite o nome exatamente igual

ANDROID_HOME

No Valor da variável coloque o caminho para o SDK que o Android Studio vai instalar automaticamente 

O caminho desse segundo é um pouco mais complicado

O meu é o seguinte: C:\Users\M\AppData\Local\Android\Sdk

WIN + R

<img width="393" height="207" alt="image" src="https://github.com/user-attachments/assets/b82fbcea-ab4f-4b78-a762-ba102a073290" />

AppData -> Local -> Android -> Sdk

Copie o caminho e adicione no valor da variável

## Terceira Variável

A próxima variável vai ser em Variáveis de sistema, na parte de baixo

<img width="614" height="580" alt="image" src="https://github.com/user-attachments/assets/1ae55dde-7d81-4f3c-92ee-5ac13f4170ae" />

Essa é mais fácil

<img width="657" height="158" alt="image" src="https://github.com/user-attachments/assets/a44ccc3c-9f05-4e24-8bfa-7246502d4183" />

Em Nome da variável coloque

JAVA_HOME

Em Valor da variável coloque

%JAVA_HOME%/bin

# Emulador Android Studio

Para testar o projeto temos 2 caminhos

Usar um telefone conectado por USB no computador (Vi que tem como fazer por wi-fi mas não sei como)

Criar um Emulador no Android Studio

OBS. O Emulador no Android Studio é **Bem Pesado** então se sua máquina não for tão boa recomendo usar o telefone

## Criando o Emulador

Com o Android Studio aberto clique em More Actions

<img width="673" height="546" alt="image" src="https://github.com/user-attachments/assets/02306a6c-2f82-4665-903d-2d94c1120972" />

Vá em Virtual Device Manager

Talvez por padrão já tenha um emulador pre-criado ( não sei se ele funciona tudo certo mas caso funcione sem estresse)

Caso não tenha nenhum emulador clique em `Create virtual device...`

Selecione um dispositivo 

(não sei as limitações em relação a qual selecionar ou não mas pelo que vi não pode ser tão antigo)

<img width="887" height="682" alt="image" src="https://github.com/user-attachments/assets/8eb1aff4-b6c1-4e68-ad7b-a0cba217fddf" />

Na próxima tela apenas aperte em finish

<img width="884" height="646" alt="image" src="https://github.com/user-attachments/assets/68464d3f-594d-411c-aa4b-557f15636c80" />

Com o emulador criado execute ele pela primeira vez

<img width="777" height="141" alt="image" src="https://github.com/user-attachments/assets/4e5878bd-57f2-4ee7-a2ee-6c78735fd44f" />

Depois de iniciar o emulador pela primeira vez já está pronto para usar

#  Configurar o Telefone

Caso não vá usar o emulador pelo Android Studio, Também da pra usar o Telefone para testar o aplicativo

Para fazer isso tem alguns passos antes de rodar o código

### No Telefone

Abra as configurações do seu telefone

Vá na opção Sobre o dispositivo

<img width="1080" height="228" alt="image" src="https://github.com/user-attachments/assets/b9f4e5cc-55b6-42f0-93a4-de0eb96859f6" />

Com a opção aberta fique clicando na opção Numero da versão

<img width="1080" height="228" alt="image" src="https://github.com/user-attachments/assets/72d09e89-63f1-4046-9ac7-55dc86dcf2c3" />

Após alguns cliques deve abrir um pop-up perguntando se deseja ativar as opções de desenvolvedor

Diga que Sim

Após ativar as opções de desenvolvedor, Retorne até a pagina inicial de configurações e abra as Opções de desenvolvedor

No meu telefone está dentro da opção de Sistema

<img width="369" height="800" alt="image" src="https://github.com/user-attachments/assets/2e9152bc-0f34-4752-a699-be29f6b6c629" />

Dentro das opções de desenvolvedor procure pela opção "Depuração USB"

O nome da opção pode estar um pouco diferente dependendo do Telefone

Ative a opção

Em seguida, conecte o Telefone no Computador com um cabo USB,

O computador precisa reconhecer o telefone, não apenas carregar

(Pra mim tive esse problema, caso aconteça com alguém)

Depois disso é só rodar o código normalmente

`npx expo run`

`android`




