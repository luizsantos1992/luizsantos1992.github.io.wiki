# Documentação ionic 2

## Iniciando o projeto

Pré-requisitos:
Node.JS, de preferência a ultima versão

Instalando a última versão do Ionic:
> npm install -g cordova@latest ionic@latest

Criando o primeiro projeto no Ionic:
> ionic start myApp blank

Podemos criar projetos, com templates:
> Menu : ionic start myApp sidemenu
> Menu footer : ionic start myApp tabs

Executando ionic no browser:
> ionic serve

Caso queira simular o ionic como aplicativo, digite:
> ionic serve --lab

## Buildando o projeto

Pré-requisitos:
* Java JDK
* Android Studio
* Atualizar/Instalar ferramentas do SDK do Android, dependências de plataforma e componentes. Disponíveis através do SDK Manager no Android Studio

Executando o aplicativo
> ionic run android --device

Se testar em um aparelho android, não esqueça dos seguintes procedimentos:
* Habilitar USB debugging
* Modo desenvolvedor

Para rodar ou gerar seu aplicativo para produção, execute:
> ionic run android --prod --release
> ou
> ionic build android --prod --release