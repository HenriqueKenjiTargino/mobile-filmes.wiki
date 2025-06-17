## Descrição do Desenvolvimento do Aplicativo

O aplicativo foi desenvolvido em Dart com o framework Flutter, utilizando Visual Studio Code como ambiente de desenvolvimento.
O objetivo foi criar um aplicativo mobile leve que exibe um catálogo de filmes: pôsteres, sinopse, ficha técnica e galeria de imagens, tudo navegável de forma simples e com uma identidade visual escura realçada pelo vermelho.

## Estrutura e planejamento

1. Home: Grade de pôsteres + cabeçalho “Filmes” (decorativo)

2. Detalhes: Informações completas do filme selecionado

3. Galeria: Mini‑grade de imagens do filme + botão flutuante “Início”


Foi escolhido um Tema escuro (preto) com detalhes vermelhos para contraste e imagem de fundo levemente sombreada para valorizar os pôsteres.

## Criação do projeto

O projeto foi criado usando Ctrl + Shift + P → Flutter: New Project → projeto vazio.

A estruturação das pastas foi assim:

lib/
 ├─ main.dart

 ├─ screens/

 │   ├─ home_screen.dart

 │   ├─ movie_screen.dart

 └─ models.dart

assets/

 └─ images/

Para registrar as imagens foi necessário usar o pubspec.yaml e o código ficou assim:
flutter:
  uses-material-design: true
  assets:
    - assets/images/
E para carregar as imagens corretamente foi usado flutter pub get.

## Como foi feito as telas

As telas foram feitas usando esses widgets;
Stack, Column, GridView.builder, InkWell esse foram usados principalmente na tela principal
Stack, SingleChildScrollView, GestureDetector, swipe‑up esse foram usados principalmente nas telas de filmes.
Stack, GridView.builder, Positioned e esses foram usados na galeria de imagens
Navegação feita com Navigator.push(); retorno global com Navigator.popUntil.

## Ligação entre as telas 

Ao clicar em qualquer pôster na tela inicial o usuário é levado para um tela com informações relacionadas ao filme em questão e quando o usuário arrastar para cima ele será levado a galeria de imagens e ao clicar no botão de inicio em qualquer uma das duas telas que seriam a tela de informações e a galeria de imagens ele será levado a tela inicial para poder escolher outro filme.

## Parte visual 

E para finalizar o projeto foi necessário mexer nas cores e na fonte dos texto para ficar mais agradável ao usuário. As cores do projetos são principalmente vermelho e preto para passar um clima de cinema para o usuário.
