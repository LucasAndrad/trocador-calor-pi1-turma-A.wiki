## Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 25/10/2018 | 0.1 | Criação do documento | Henrique Martins |
| 25/10/2018 | 0.1.1 | Ajuste do Sumário | Henrique Martins |
| 25/10/2018 | 0.2 | Adição do tópico "Introdução" (Tópico 1) | Henrique Martins |
| 27/10/2018 | 0.3 | Adição do tópico "Tamanho e Desempenho" (Tópico 3) | Henrique Martins |
| 27/10/2018 | 0.4 | Adição do tópico "Qualidade" (Tópico 4) | Henrique Martins |
| 27/10/2018 | 0.5 | Adição do tópico "Metas e Restrições da Arquitetura" (Tópico 2.1) | Henrique Martins |
| 27/10/2018 | 0.5.1 | Ajuste do Sumário | Henrique Martins |
| 28/10/2018 | 0.6 | Refatoração do tópico 2 | Lucas Andrade |
| 28/10/2018 | 0.7 | Refatoração do tópico 3 | Lucas Andrade |
| 28/10/2018 | 1.0 | Revisão geral do documento | Lucas Andrade |

## Sumário
1. [Introdução](#1-introdução)  
1.1. [Finalidade](#11-finalidade)  
1.2. [Escopo](#12-escopo)  
1.3. [Definições, Acrônimos e Abreviações](#13-Definições-Acrônimos-e-Abreviações)  
2. [Representação da Arquitetura](#2-representação-da-arquitetura)  
2.1. [Metas e Restrições da Arquitetura](#21-Metas-e-Restrições-da-Arquitetura)  
2.2. [Visão de Casos de Uso](#22-Visão-de-Casos-de-Uso)  
2.3. [Visão Lógica](#23-Visão-Lógica)  
3. [Tamanho e Desempenho](#3-Tamanho-e-Desempenho)
4. [Qualidade](#4-Qualidade)
5. [Referências](#5-Referências)

# 1. Introdução

## 1.1. Finalidade

Este documento fornece uma visão arquitetural abrangente do sistema, usando diversas visões de arquitetura para representar diferentes aspectos do sistema. Seu objetivo é captar e transmitir as decisões arquiteturais significativas que foram feitas no sistema.

## 1.2. Escopo

Este projeto tem como finalidade facilitar a visualização do usuário em relação à aspectos relacionados ao trocador de calor como a temperatura do líquido na entrada e na saída, simulações, históricos de temperatura, entre outros, por meio de uma aplicação desktop.

## 1.3 Definições, Acrônimos e Abreviações
Algumas definições, acrônimos e abreviações são utilizadas neste projeto, como:
- FGA:  Faculdade do Gama - Campus da Universidade de Brasília localizado no Gama.
- PI:  Projeto Integrador
- UnB:  Universidade de Brasília

# 2. Representação da Arquitetura
## 2.1 Tecnologia escolhida
O framework Electron JS foi escolhido por ser a ferramenta para construção de aplicações desktop que mais atendeu as necessidades da equipe de desenvolvimento de software. Entre as necessidades podemos listar:

 - **Ser fácil de aprender**: como o Electron Js consegue construir aplicações desktop usando apenas HTML, CSS e JavaScript é possível criar funcionalidades com rapidez apenas com o conhecimento básico para web. Assim uma equipe não tem praticamente nenhuma experiência com o desenvolvimento de aplicativos desktop consegue aprender e desenvolver mais rápido com o Electron Js

 -  **Conseguir se conectar com uma porta USB**: co electron consegue rodar pacotes Node Js dentro do Chromium isso posibilita o uso do famoso [package serial-port](https://github.com/node-serialport/node-serialport#readme)
 - **Ter um design simples**: com todo o poder do HTML 5 e do CSS 3 é possível construir layouts muito simples e intuitivos para a aplicação.

## 2.2 Descrição da arquitetura do Electron
A arquitetura do projeto segue as principais recomendações da documentação [oficial do Electron](https://electronjs.org/docs/tutorial/first-app), separando muito bem a aplicação com seus devidos [Main Process e Renderer Process](https://electronjs.org/docs/tutorial/application-architecture). O electron Js é divido em dois processos principais, o Main Process que é responsável por gerar e rodar o browser Chromium, ou seja ele cria a janela para o usuário, mostrando assim a primeira interface para o usuário. Além disso ele também executa o processos Node a medida que os Renderers Process precisam. Já o Renderer process é responsável por carregar o conteúdo que vai ser exibito para o usuário. 

Todo projeto electron tem apenas um Main Process e N Renderer Process, conforme mostra a imagem abaixo:
![Imagem sobre os process do Electron](https://cdn-images-1.medium.com/max/1600/0*M9S7_PeCVzX8L3wh.png)

A principal vantagem do electron como uma aplicação desktop construida usando JS é a possibilidade do Main e dos Renderer process conseguirem executar processos que rodam apenas no Node, pois apesar de rodar em um browser (Chromium) ele não se comporta 100% como um, já que nos outros browsers interações com comadas de mais baixo nível do sistema não são possíveis.

A imagem abaixo retrata como acontece o fluxo de interações entre as camadas do Electron Js
![Fluxo de interações do Electron JS](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/7afc2036-8820-4a4f-8b9a-b9daa58138be/chromiumdiagram-large-opt.png)

Como podemos ver graças ao Main process conseguimos usar o Electron Js para interagir com o próprio sistema operacional. Sendo esse um recurso poderoso, que não é disponível nos browsers web.

O nosso projeto segue a seguinte estrutura arquitetural:

![trocador tree](https://i.imgur.com/C62Yl4S.png)

Components: temos os Renderer process
* css: os estilos da nossa página html
* images: as imagens usadas no sistema
* mocks: os mocks necessários para testar o projeto

# 3. Metas e Restrições da Arquitetura
A escolha dessa arquitetura se deve as necessidades básicas que o software precisa atender, que são: se comunicar com um arduino e exibir os dados na tela. Com o electron foi possível cobrir essas duas exigências. Além disso pelo fato de trabalhar com HTML, CSS e Javascript fica mais simples tanto para implementar as funcionalidades que vão rodar no "backend" da aplicação como preparar o layout para o usuário (frontend).

Outra vantagem do Electron Js é sua portabilidade, uma vez que o software possui uma versão de release é possível gerar pacotes de instação para os principais sistemas operacionais, Windowns, Mac Os e Linux.

# 4. Qualidade

O software suporta os seguintes requisitos de qualidade:
 - Interface fácil de manusear
 - Portável para diferentes arquiteturas
 - Comunicação fácil com um arduino via porta USB 

## 5. Referências

 - [Artefato:  Documento de Arquitetura de Software](http://www.funpar.ufpr.br:8080/rup/process/artifact/ar_sadoc.htm)
 - [Diretriz: Documento de Arquitetura de Software](http://www.cin.ufpe.br/~gta/rup-vc/core.base_rup/guidances/guidelines/software_architecture_document_F4C93435.html)