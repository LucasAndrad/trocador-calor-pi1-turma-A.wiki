## Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 22/09/2018 | 0.1 | Criação do documento | Gabriela Moraes |
| 22/09/2018 | 0.2 | Adição da Introdução (Tópico 1) | Gabriela Moraes |
| 23/09/2018 | 0.3 | Adição do tópico Produto (Tópico 2) | Guilherme Siqueira |
| 23/09/2018 | 0.4 | Adição dos requisitos funcionais 1,2,3,4 e 5 (Tópico 7) | Gabriela Moraes |
| 26/09/2018 | 0.5 | Adição das Restrições (Tópico 5) | Andre Lucas |

## Sumário

1. [Introdução](#1-introdução)  
1.1. [Propósito](#11-propósito)  
1.2. [Escopo](#12-escopo)  
1.3. [Definições, acrônimos e abreviações](#13-definições-acrônimos-e-abreviações)  
1.4. [Referências](#14-referências)  
1.5. [Visão Geral](#15-visão-geral)  
2. [Produto](#2-produto)  
2.1. [Contexto](#21-contexto)  
2.2. [Instrução do problema](#22-instrução-do-problema)  
2.3. [Instrução de Posição do Produto](#23-instrução-de-posição-do-produto)  

Tópico 3 - @marcos e @andre
3. [Descrições da parte interessada e do usuário](#3-descrições-da-parte-interessada-e-do-usuário)      
3.1. [Resumo da Parte Interessada](#31-resumo-da-parte-interessada)  
3.2. [Resumo do Usuário](#32-resumo-do-usuário)  
3.3. [Ambiente de usuário](#33-ambiente-de-usuário)  
3.4. [Perfis das Partes Interessadas e Usuários](#34-perfis-das-partes-interessadas-e-usuários)  
  - Explicar o perfil das partes interessadas, e as necessidades de cada uma
3.5. [Alternativas](#35-alternativas)

Tópico 4 - @Guilherme
4. [Visão geral do produto](#4-visão-geral-do-produto)  
4.1. [Perspectiva do Produto](#41-perspectiva-do-produto)  
  - Explicar sobre o produto (detalhadamente) e também explicar o que ele pode ou não fazer (de forma mais resumida)
4.2. [Dependências](#42-dependências)
  - O que o nosso produto de software vai precisar para funcionar
4.3. [Licenciamento e Instalação](#43-licenciamento-e-instalação)
  - Ver depois

5. [Restrições](#5-restrições)  
5.1. [Restrições de Design](#51-restrições-de-design)  
5.2. [Restrições de Implementação](#52-restrições-de-implementação)  
5.3. [Restrições de Uso](#53-restrições-de-uso)  

6. [Faixas de qualidade](#6-faixas-de-qualidade)
  - Ver depois 

@Lucas Lopes, @Gabriela
7. [Requisitos funcionais](#7-requisitos-funcionais)  

7.1. [Requisitos de desempenho](#71-requisitos-de-desempenho) 
  - Ver depois

@Lucas e @Henrique
8. [Sobre a equipe](#8-sobre-a-equipe)
8.1. [Membros](#81-membros)  
8.2. [Organização](#82-organização)  

# 1. Introdução

## 1.1. Propósito
<p align="justify">Este documento de visão tem como propósito detalhar diversos aspectos envolvidos no desenvolvimento da parte de software do projeto e construção de um trocador de calor para a disciplina de Projeto Integrador(PI). </p>

## 1.2. Escopo
<p align="justify">Este projeto tem como finalidade facilitar a visualização do usuário em relação à aspectos relacionados ao trocador de calor como a temperatura do líquido na entrada e na saída, simulações, históricos de temperatura, entre outros, por meio de uma aplicação desktop. </p>

## 1.3. Definições, acrônimos e abreviações
Algumas definições, acrônimos e abreviações são utilizadas neste projeto, como:
- FGA:  Faculdade do Gama - Campus da Universidade de Brasília localizado no Gama.
- PI:  Projeto Integrador
- UnB:  Universidade de Brasília

## 1.4. Referências
- [Documento de Visão do IBM Knowledge Center](https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_4.0.6/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html)
- [Projeto SIGS - Documento de Visão](https://github.com/fga-eps-mds/2017.1-SIGS/wiki/Documento-de-Vis%C3%A3o)
- [Projeto Merenda Mais - Documento de Visão](https://github.com/fga-eps-mds/2017.2-MerendaMais/wiki/Documento-de-Vis%C3%A3o)

## 1.5. Visão Geral
<p align="justify">Este documento visa descrever os detalhes sobre as características do software a ser implementado e suas técnicas para a execução do mesmo. O documento é divido em tópicos.</p>

# 2. Produto 
<p align="justify"></p>

## 2.1. Contexto
<p align="justify">Este projeto visa a construção de um trocador de calor para a disciplina de Projeto Integrador 1 (PI 1) da Universidade de Brasília - Campus Gama. A disciplina de Projeto Integrador 1 é obrigatória para todos os cursos do Campus Gama da Universidade de Brasília, sendo eles Engenharia Aeroespacial, Engenharia Automotiva, Engenharia de Energia, Engenharia de Software e Engenharia Eletrônica. A disciplina busca a integração entre os estudantes dessas engenharias em torno de um projeto que integre o conhecimento de todos esses futuros profissionais.     </p>
<p align="justify">Os estudantes da turma A da disciplina de PI 1 estão responsáveis pela construção de um Trocador de Calor com sistema de monitoramento de temperatura dele via software com dados capturados por sensores.
</p>

## 2.2. Instrução do problema<table>
  <tr><th> O problema de         </th><td>monitorar a transferência eficiente de calor de um meio pro outro do trocador</td></tr>
  <tr><th> afeta                 </th><td>professores e alunos da Universidade de Brasília</td></tr>
  <tr><th> cujo impacto é        </th><td>pouca informação sobre o processo de troca de calor entre os meios, sendo difícil saber a variação de temperatura alcançada</td></tr>
  <tr><th> uma boa solução seria </th><td>um sistema capaz de monitorar a variação de temperatura alcançada pelo trocador de calor, informando ao usuário se o trocador é eficiente ou não.</td></tr>
</table>


## 2.3. Instrução de Posição do Produto
<p align="justify"></p>

# 3. Descrições da parte interessada e do usuário
<p align="justify"></p>

## 3.1. Resumo da Parte Interessada
<p align="justify"></p>

## 3.2. Resumo do Usuário  
<p align="justify"></p>

## 3.3. Ambiente de usuário  
<p align="justify"></p>

## 3.4. Perfis das Partes Interessadas e Usuários
<p align="justify"></p>

## 3.5. Alternativas
<p align="justify"></p>

# 4. Visão geral do produto 
<p align="justify"></p>

## 4.1. Perspectiva do Produto
<p align="justify"></p>

## 4.2. Dependências
<p align="justify"></p>

## 4.3. Licenciamento e Instalação
<p align="justify"></p>

# 5. Restrições

## 5.1. Restrições de Design
<p align="justify">A aplicação precisa ser atrativa aos usuários e ao mesmo tempo de fácil uso.</p>

## 5.2. Restrições de Implementação
<p align="justify">A aplicação será desenvolvida utilizando o framework Electron, utilizando HTML, CSS e JavaScript. O sistema deverá ser desenvolvido para funcionar junto a um trocador de calor feito pela equipe de PI, recebendo os dados de sensores para uso dentro do software.</p>

## 5.3. Restrições de Uso
<p align="justify">Para o uso do sistema é necessário que o usuário esteja com o computador se comunicando com o trocador de calor via USB.</p>

# 6. Faixas de qualidade 
<p align="justify"></p>

# 7. Requisitos Funcionais 
### 1. Mostrar imagem do trocador de calor 
<p align="justify">A aplicação deve permitir que o usuário visualize a imagem de um trocador de calor.</p>

### 2. Mostrar temperaturas dos 4 sensores na imagem do trocador de calor
<p align="justify">Na imagem do trocador de calor deve ser mostrado a posição dos 4 sensores e suas respectivas temperaturas.</p>

### 3. Possuir um campo para visualização do histórico de temperaturas
<p align="justify">A aplicação deve possuir uma tabela que armazene o histórico de temperaturas do trocador de calor.</p>

### 4. Mostrar status da troca de temperatura
<p align="justify">A aplicação deve permitir que o usuário visualize o status da troca de calor. Nesse status será indicado ao usuário se a troca está ocorrendo normalmente, caso a troca esteja fora do normal o usuário será alertado.</p>

### 5. Realizar simulações
<p align="justify">A aplicação deverá realizar simulações de troca de temperatura.</p>

### 6. Realizar atualizações
<p align="justify">A Aplicação deverá realizar atualizações da temperatura em um curto intervalo de tempo.</p>


## 7.1. Requisitos de desempenho
<p align="justify"></p>

# 8. Sobre a equipe
<p align="justify"></p>

## 8.1. Membros
<p align="justify"></p>

## 8.2. Organização
<p align="justify"></p>
