# Busca Sequencial `O(n)`

[Link](https://aprender.ead.unb.br/mod/resource/view.php?id=48501)

* Percorre registro por registro em busca da chave

```C
for(i=0; i<n; i++)
  if(A[i]==x)
    return(i); /*chave encontrada*/
  return(-1); /*chave não encontrada*/
```

## Busca Sequencial com Sentinela

* Adiciona elemento procurado no final da tabela, garantindo que o elemento procurado será encontrado

```C
A[n]=x;
for(i=0; x!=A[i]; i++);

if(i < n) return (i); /*chave encontrada*/
else return(-1); /*chave não encontrada*/
```

## Otimizações para Busca Sequencial

* Reordenar continuamente
* Recuperação recorrente de registros

### Método mover-para-frente

* Sempre que uma pesquisa obtiver êxito, o registro recuperado é colocado no início da lista
* Desvantagens:
  * Uma única recuperação não signifca recorrência
    * Perda de eficiência para outros registros
  * O método é mais "caro" em vetores do que em listas
* Vantagens:
  * Possui resultados melhores para quantidades pequena e média de buscas

### Método de transposição

* Um registro recuperado com sucesso é trocado com o registro imediatamente anterior

### Tabela Ordenada

* A eficiência da operação de busca melhora se as chaves dos registros estiverem ordenadas
  * Se para a busca assim que uma chave maior do que a procurada é encontrada

## Busca Sequencial com Índice Primário

* Tabela de índices contém a chave e o indicador do registro
* Tabela de registros precisa estar ordenada
* Divide-se o número de elementos da tabela pelo tamanho do índice desejado: `n/tamanho-índice`
* Para montar o índice, recuperam-se da tabela os elementos, `0`, `0+(n/tamanho-índice)`, `0+2(n/tamanho-índice)`, etc.

## Busca Sequencial com Índice Secundário

* Se a tabela for muito grande, pode-se ainda usar uma segunda tabela de índices

# Busca Binária `O(log(n))`

* Se os dados tiverem ordenados em um arranjo, pode-se tirar vantagens dessa ordenação
  * `A[i] <= A[i+1]`, se ordem crescente
  * `A[i] >= A[i+1]`, se ordem decrescente
* O elemento buscado é comparado ao elemento do meio do arranjo
  * Se igual, busca bem-sucedida
  * Se menor, busca-se na metade inferior do arranjo
  * Se maior, busca-se na metade superior do arranjo

# Busca por Interpolação `O(log(log(n)))`

* Se as chaves estiverem uniformemente distribuídas, tal método pode ser ainda mais eficiente que a busca binária. Caso contrário, pode ser pior que busca sequencial.
* Pode-se esperar que `x` esteja aproximadamente na posição:
  * `meio = inf + (sup - inf) * ( (x-A[inf])/(A[sup]-A[inf]) )`
