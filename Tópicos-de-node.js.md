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


Modulos: Sistema Operacional, File System, Eventos, http
Podemos criar nossos proprios modulos

Em node nós não usamos window ou document como no browser
em vez disso usamod global, exemplo:
global.setTimeout(); global.clearTimeout(); global.setInbterval()
global.clearInterval();

As váriaveis que criamos não são globais
exemplo: var mensagem = "";
global.console(global.mensagem); vai dar undefined.

Cada arquivo é considerado um módulo:
-> As váriaveis de cada modulo são consideradas privadas
-> Em node temos um módulo (arquivo) main.

Criar módulos no node.js
-> Basta criarmos o arquivo (módulo), 
-> Para tornar as variaveis e functions publicas para serem 
   acessadas por outros módulos, temos que exportar os itens
   que queremos, então no arquivo, devemos usar module.exports.nomeQualquer = nomeFunctionOuVariavel.
-> Para carregar um modulo devemos usar:
   var logger = require('./logger.js'), se ele estiver na mesma pasta.

Então no módulo chamante

var logger = require('./logger.js');
logger.log('mensagem');
        ^
	|
  Function que foi exportado

Por boa pratica em exemplos como o acima deveriamos usar const ao inves de var,
para que não ocorra por acidente uma sobrescrita como logger = 1;


Podemos tambem exportar apenas 1 function

como:

function log(message) {
  console.log(message)
}

module.exports = log; 

Ao fazer isso o módulo chamante pode acessar a function diretamente
desta forma: 

const log = require('./logger');
log('mensagem');		// ao invés de usar log.log('mensagem');


