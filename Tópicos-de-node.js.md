1.
  Node não é uma linguagem de programação e sim um ambiente que permite executar javascript fora do browser
  utilizando o motor v8 da google.

2. 
 É assincrono por default, ou seja a thread cria uma event queue para enfileirar todos os processos, logo
 a thread não fica parada esperando pelo banco de dados, ela atende outra requesição e quando tem o retorno do 
 banco devolve para o cliente.

3.
 Como ele usa uma unica thread, não crie aplicações que utilizam muita CPU como video, porque ele deixa de 
 responder a outras requisições.

4. 
 Para saber a versão do node digite: node --version

