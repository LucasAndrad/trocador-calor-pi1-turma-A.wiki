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

## Sumário
1. [Introdução](#1-introdução)  
1.1. [Finalidade](#11-finalidade)  
1.2. [Escopo](#12-escopo)  
1.3. [Definições, Acrônimos e Abreviações](#13-Definições-Acrônimos-e-Abreviações)  
1.4. [Referências](#14-referências)
2. [Representação da Arquitetura](#2-representação-da-arquitetura)  
2.1. [Metas e Restrições da Arquitetura](#21-Metas-e-Restrições-da-Arquitetura)  
2.2. [Visão de Casos de Uso](#22-Visão-de-Casos-de-Uso)  
2.3. [Visão Lógica](#23-Visão-Lógica)  
3. [Tamanho e Desempenho](#3-Tamanho-e-Desempenho)
4. [Qualidade](#4-Qualidade)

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
 - [Diretriz: Documento de Arquitetura de Software](http://www.cin.ufpe.br/~gta/rup-vc/core.base_rup/guidances/guidelines/software_architecture_document_F4C93435.html)
# 2. Representação da Arquitetura

 Este documento apresenta a arquitetura como duas visões: visão de casos de uso e visão lógica. Outras visões não existem neste documento.

# 2.1. Metas e Restrições da Arquitetura

 Existem alguns requisitos chave e restrições do sistema que têm um relacionamento significativo com a arquitetura. São eles:
 - A tela inicial mostra as opções que o usuário tem.
 - Os cálculos envolvendo os valores das temperaturas devem ser feitos de maneira certa
 - O sistema não pode travar/encerrar caso algum dos sensores pare de funcionar

# 2.2. Visão de Casos de Uso

Esta visão é obrigatória. Esta fase, será responsável por apresentar os casos de uso ou cenários escolhidos para a validação da arquitetura apresentada. Casos de uso, backlog, requisitos de usuários ou qualquer outro nome que represente os itens relevantes para o funcionamento do sistema final, o intuito é exercitar e testar os principais aspectos de risco da arquitetura. Exemplo:

| Caso de Uso | Motivo da Escolha |
|:--:|:--:|
| Caso de Uso 1 | Descrever o motivo e os itens que serão testados.|
| Caso de Uso 2 | Descrever o motivo e os itens que serão testados.|
| Caso de Uso 3 | Descrever o motivo e os itens que serão testados.|

# 2.3. Visão Lógica

Esta visão é obrigatória. A descrição da visão lógica da arquitetura. Descreve as classes mais importantes, sua organização em pacotes e subsistemas de serviço, e a organização desses subsistemas em camadas. Descreve também as realizações de caso de uso mais importantes como, por exemplo, os aspectos dinâmicos da arquitetura. Os diagramas de classe podem ser incluídos para ilustrar os relacionamentos entre as classes, os subsistemas, os pacotes e as camadas arquiteturalmente significativas.

# 3. Tamanho e Desempenho

O software conforme projetado suportará:
 - 1 usuário, que será especificamente o usuário do trocador de calor.
 - Atualização de todas as temperaturas em menos de 1 segundo.
 - Atualização de gráficos no mesmo momento em que as temperaturas forem atualizadas.

# 4. Qualidade

O software suporta os seguintes requisitos de qualidade:
 - Interface fácil de manusear
 - Portável para diferentes arquiteturas