## Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 25/10/2018 | 0.1 | Criação do documento | Henrique Martins |
| 25/10/2018 | 0.1.1 | Ajuste do Sumário | Henrique Martins |
| 25/10/2018 | 0.2 | Adição do tópico "Introdução" (Tópico 1) | Henrique Martins |

## Sumário
1. [Introdução](#1-introdução)  
1.1. [Finalidade](#11-finalidade)  
1.2. [Escopo](#12-escopo)  
1.3. [Definições, Acrônimos e Abreviações](#13-Definições-Acrônimos-e-Abreviações)  
1.4. [Referências](#14-referências)
2. [Representação da Arquitetura](#2-representação-da-arquitetura)
3. [Metas e Restrições da Arquitetura](#3-Metas-e-Restrições-da-Arquitetura)
4. [Visão de Casos de Uso](#4-Visão-de-Casos-de-Uso)
5. [Visão Lógica](#5-Visão-Lógica)
6. [Visão de Processos](#6-Visão-de-Processos)
7. [Visão de Implantação](#7-Visão-de-Implantação)
8. [Visão da Implementação](#8-Visão-da-Implementação)
9. [Tamanho e Desempenho](#9-Tamanho-e-Desempenho)
10. [Qualidade](#10-Qualidade)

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


## 1.4. Referências

 - [Artefato:  Documento de Arquitetura de Software](http://www.funpar.ufpr.br:8080/rup/process/artifact/ar_sadoc.htm)
# 2. Representação da Arquitetura

 Inserir Representação da Arquitetura

# 3. Metas e Restrições da Arquitetura

 Inserir Metas e Restrições da Arquitetura

# 4. Visão de Casos de Uso

Esta visão é obrigatória. Esta fase, será responsável por apresentar os casos de uso ou cenários escolhidos para a validação da arquitetura apresentada. Casos de uso, backlog, requisitos de usuários ou qualquer outro nome que represente os itens relevantes para o funcionamento do sistema final, o intuito é exercitar e testar os principais aspectos de risco da arquitetura. Exemplo:

| Caso de Uso | Motivo da Escolha |
|:--:|:--:|
| Caso de Uso 1 | Descrever o motivo e os itens que serão testados.|
| Caso de Uso 2 | Descrever o motivo e os itens que serão testados.|
| Caso de Uso 3 | Descrever o motivo e os itens que serão testados.|

# 5. Visão Lógica

Esta visão é obrigatória. A descrição da visão lógica da arquitetura. Descreve as classes mais importantes, sua organização em pacotes e subsistemas de serviço, e a organização desses subsistemas em camadas. Descreve também as realizações de caso de uso mais importantes como, por exemplo, os aspectos dinâmicos da arquitetura. Os diagramas de classe podem ser incluídos para ilustrar os relacionamentos entre as classes, os subsistemas, os pacotes e as camadas arquiteturalmente significativas.

# 6. Visão de Processos

Esta visão é opcional. Utilize-a somente se o sistema tiver mais de um thread de controle e se os threads separados interagirem ou forem dependentes entre si.

# 7. Visão de Implantação

Esta visão é opcional. Utilize-a somente se o sistema for distribuído por mais de um nó. Até mesmo nesses casos, somente use esta visão no local em que a distribuição acarretar implicações na arquitetura. Por exemplo, nos casos em que há um único servidor e vários clientes, a visão de implantação apenas precisaria definir as responsabilidades do servidor e dos clientes como uma classe de nós; não haveria necessidade de mostrar cada nó de cliente se todos tivessem as mesmas capacidades.

# 8. Visão da Implementação

Esta visão é opcional. Utilize-a somente nos casos em que a implementação não for rigorosamente baseada no design, isto é, no local em que houver uma distribuição diferente de responsabilidades entre os pacotes correspondentes nos Modelos de Design e Implementação. Se os empacotamentos dos modelos de design e implementação forem idênticos, esta visão poderá ser omitida.

# 9. Tamanho e Desempenho

Inserir tamanho e desempenho suportados pelo software.

# 10. Qualidade

Inserir qualidade do software.