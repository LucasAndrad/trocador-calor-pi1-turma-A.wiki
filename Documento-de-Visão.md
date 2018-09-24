## Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 22/09/2018 | 0.1 | Criação do documento | Gabriela Moraes |
| 22/09/2018 | 0.2 | Adição da Introdução (Tópico 1) | Gabriela Moraes |
| 23/09/2018 | 0.3 | Adição do tópico Produto (Tópico 2) | Guilherme Siqueira |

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
3.1. [Resumo da Parte Interessada](#32-resumo-da-parte-interessada)  
3.2. [Resumo do Usuário](#33-resumo-do-usuário)  
3.3. [Ambiente de usuário](#34-ambiente-de-usuário)  
3.6. [Perfis das Partes Interessadas e Usuários](#35-perfis-das-partes-interessadas)  
  - Explicar o perfil das partes interessadas, e as necessidades de cada uma
3.8. [Alternativas](#38-alternativas)

Tópico 4 - @Guilherme
4. [Visão geral do produto](#4-visão-geral-do-produto)  
4.1. [Perspectiva do Produto](#41-perspectiva-do-produto)  
  - Explicar sobre o produto (detalhadamente) e também explicar o que ele pode ou não fazer (de forma mais resumida)
4.3. [Dependências](#43-suposições-e-dependências)
  - O que o nosso produto de software vai precisar para funcionar
4.5. [Licenciamento e Instalação](#45-licenciamento-e-instalação)
  - Ver depois

@Andre
6. [Restrições](#6-restrições)
  - As limitações do software

7. [Faixas de qualidade](#7-faixas-de-qualidade)
  - Ver depois 

@Lucas Lopes, @Gabriela
9. [Requisitos funcionais](#9-requisitos-funcionais)  

9.2. [Requisitos de desempenho](#92-requisitos-de-desempenho) 
  - Ver depois

@Lucas e @Henrique
10. [Sobre a equipe](#10-sobre-a-equipe)
10.1. [Membros](#101-membros)  
10.2. [Organização](#101-organização)  
11. [Referências](#11-referências)  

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

## 3.1. Demográficos de Mercado
<p align="justify"></p>

## 3.2. Resumo da Parte Interessada
<p align="justify"></p>

## 3.3. Resumo do Usuário  
<p align="justify"></p>

## 3.4. Ambiente de usuário  
<p align="justify"></p>

## 3.5. Perfis das Partes Interessadas
<p align="justify"></p>

## 3.6. Perfis dos usuários    
<p align="justify"></p>

## 3.7. Principais Necessidades da Parte Interessada ou do Usuário  
<p align="justify"></p>

## 3.8. Alternativas e Concorrência
<p align="justify"></p>

# 4. Visão geral do produto 
<p align="justify"></p>

## 4.1. Perspectiva do Produto
<p align="justify"></p>

## 4.2. Resumo das Capacidades
<p align="justify"></p>

## 4.3. Suposições e Dependências
<p align="justify"></p>

## 4.4. Custo e Precificação 
<p align="justify"></p>

## 4.5. Licenciamento e Instalação
<p align="justify"></p>

# 5. Recursos do produto
<p align="justify"></p>

## 5.1. Recurso 1
<p align="justify"></p>

## 5.2. Recurso 2 
<p align="justify"></p>

# 6. Restrições
<p align="justify"></p>

# 7. Faixas de qualidade 
<p align="justify"></p>

# 8. Procedência e Prioridade
<p align="justify"></p>

# 9. Outros requisitos do produto
<p align="justify"></p>

## 9.1. Padrões Aplicáveis
<p align="justify"></p>

## 9.2. Requisitos do sistema
<p align="justify"></p>

## 9.3. Requisitos de desempenho
<p align="justify"></p>

## 9.4. Requisitos Ambientais
<p align="justify"></p>

# 10. Requisitos de Documentação
<p align="justify"></p>

## 10.1. Notas sobre a liberação, arquivo Leia-me
<p align="justify"></p>

## 10.2. Ajuda Online
<p align="justify"></p>

## 10.3. Guias de Instalação
<p align="justify"></p>

## 10.4. Rótulo e Embalagem
<p align="justify"></p>

# 11. Apêndice 1 - Atributos do Recurso 
<p align="justify"></p>

## 11.1. Status 
<p align="justify"></p>

## 11.2. Benefício
<p align="justify"></p>

## 11.3. Esforço
<p align="justify"></p>

## 11.4. Risco
<p align="justify"></p>

## 11.5. Estabilidade
<p align="justify"></p>

## 11.6. Liberação de destino
<p align="justify"></p>

## 11.7. Designado Para
<p align="justify"></p>

## 11.8. Motivo
<p align="justify"></p>
