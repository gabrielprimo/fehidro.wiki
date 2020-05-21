## Requisitos Funcionais
* RF01 Assim que os critérios forem validados e pontuados (itens 5a e 5b do apêndice V - Relevância da deliberação) pela Secretaria Executiva, o sistema deve enviar as propostas para liberação para a CT-PG.
* RF02 O sistema deve conter uma função de finalizar o processo.
* RF03 A Secretaria Executiva deve emitir todos os relatórios das propostas classificadas.
* RF04 A CT-PG deverá receber um comunicado que há propostas pendentes a serem avaliadas.
* RF05 A CT-PG deve emitir os relatórios que analisou *.
* RF06 A Secretaria Executiva deverá receber um comunicado informando o fim da análise de todos os avaliadores.
* RF07 Implementar um algoritmo para tomada de decisão em caso de empate de acordo com os critérios da deliberação.
* RF08 Os membros da CT-PG não poderão pontuar propostas da sua própria entidade.
* RF09 Propostas serão classificadas em ordem decrescente de pontuação.
* RF10 As propostas serão desclassificadas se tiver: 
       * pontuação zero em três ou mais itens (critérios de 1 a a 1 j do apêndice V da deliberação);
       * pontuação inferior a 60 pontos no item 5 do apêndice V - Relevância da deliberação;
       * pontuação inferior a 120 pontos;
       * itens 2 e 3 do apêndice V - Relevância da deliberação forem ausentes.
* RF11 Pontuação máxima da proposta: 200 pontos.
* RF12 O sistema deve permitir a geração de 3 tipos de relatórios: 
       * por subPDC;
       * parcial;
       * geral por ranking de classificação e desclassificação.
* RF13 No cadastro de notas do sistema, todos os campos deverão ser obrigatórios.
* RF14 O sistema deve apresentar apenas os critérios relacionados ao tema da proposta (itens 1e, 1f, 1h e 1i do apêndice V da deliberação).

### Critérios de Desempate:
1. Proposta de continuidade de projeto, estudo, serviço ou obras concluída já financiada pelo Fehidro;
2. Número de projetos, estudos, serviços e obras concluídas com o financiamento do Fehidro;
3. Maior nota no item 5 do Apêndice V, Relevância da deliberação.

## Requisitos Não Funcionais
* RNF01 O sistema deve rodar nos navegadores Google Chrome e Internet Explorer
* RNF02 O sistema deve ser desenvolvido em plataforma Java.
* RFN03 O sistema deve usar protocolos de criptografia projetados para internet.
* RFN04 O sistema deve obedecer os critérios de usabilidade.

Regras de Negócio
* RN01 O sistema deverá enviar o processo para a CT-PG, apenas se estiver finalizado pela Secretaria Executiva.
* RN02 O sistema deverá retornar para a Secretaria Executiva, somente no caso de todos os avaliadores terem finalizado as pontuações.