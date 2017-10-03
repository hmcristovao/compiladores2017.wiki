**Comando condicional:**

**- teste**

Estrutura básica:

```
teste
{
    (condição 1) {...}//
    (condição 2) {...} saída //
    (condição 3) {...}//
    outrocaso {...}//
}
```



**teste**: nome do comando, indica que os comandos englobados nas chaves a seguir representam estruturas condicionais;

**(condição x)**: representa o teste lógico a ser realizado com alguma variável, deve obrigatoriamente estar entre parênteses;

**{...}**: bloco de instrução a ser executado caso a condição anterior seja verdadeira;

**saida**: opção a ser utilizado para encerrar o comando teste antes da execução de todas as condições, sua utilização é opcional. Esta função é similar à função break da linguagem C.

**outro caso**: opção executada independentemente das outras condições, salvo no caso da opção saída ter sido utilizada anteriormente para encerrar o comando teste. Esta função é similar à função default da linguagem C.

**Descrição**: O comando teste funciona como uma mistura do comando switch case com o comando if do C, a estrutura teste engloba várias comparações que podem ser realizadas com uma variável. As condições são avaliadas sequencialmente e as instruções {...} correspondentes são executadas em caso verdadeiro da avaliação. Todas as condições são avaliadas, salvo no caso do uso da opção saída, neste caso o comando teste é encerrado.

É permitido o uso da opção outrocaso, um código que deve ser executado independente da avaliação das outras condições e se, somente se, a opção saída, não foi atingida em algum momento anterior no comando.







**Exemplo**:



```
teste
{
	(nome == "Gustavo")
	{
		// Faz o que tem que fazer
	}
	(idade >= 18 EE idade<=21)
	{
		// Faz o que tem que fazer
	}
	(tipoSanguineo == 'A')
	{
		// Faz o que tem que fazer
		saida//
	}
	(peso < 73,5)
	{
		// Faz o que tem que fazer
	}
	outro caso
	{
		printa("...")//
	}
}
```