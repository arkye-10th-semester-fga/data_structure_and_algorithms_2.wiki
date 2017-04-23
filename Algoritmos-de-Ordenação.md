[Link 1](https://aprender.ead.unb.br/mod/resource/view.php?id=48502)
[Link 2](https://aprender.ead.unb.br/mod/resource/view.php?id=48504)

# Selection Sort `O(n²)`

* Passa o menor valor do vetor para a primeira posição
* Passa o segundo menor valor para a segunda posição
* ...

```Java
public static void selectionSort(int[] v) {
  int index_min;
  int aux;

  for(int i = 0; i < v.length; i++) {
    index_min = i;
    for(int j = i + 1; j < v.length; j++) {
      if(v[j] < v[index_min]) {
        index_min = j;
      }
    }
    if(index_min != i) {
      aux = v[index_min];
      v[index_min] = v[i];
      v[i] = aux;
    }
  }
}
```

# Insertion Sort `O(n²)`

* Percorre o vetor, verificando se o valor atual é menor que o anterior
* Se for menor, efetua-se a troca de posição
  * Repete-se até encontrar um valor maior ou o ínicio do vetor

```C
void insertion_sort(int V[], int tam)
{
  int i, j, aux;
  for(i = 1; i < tam; i++)
  {
    j = i;
    while((j!= 0) && (V[j] < V[j-1]))
    {
      aux = V[j];
      V[j] = V[j-1];
      V[j-1] = aux;
      j--;
    }
  }
}
```

# Shell Sort `O(n²)`

* Divide-se a lista em segmentos, realizando o _insertion sort_ em cada um deles.
* Divide-se a lista em segmentos maiores, realizando o _insertion sort_ em cada um deles.
* Repete-se até o segmento ser a própria lista.
* O número de segmentos é chamado de _gap_

```Java
public static void shellSort(Integer[] nums) {
  int n = nums.length;
  int h = n / 2;
  int c, j;
  while(h > 0) {
    for(int i = h; i < n; i++) {
      c = nums[i];
      j = i;
      while(j >= h && nums[j-h] > c) {
        nums[j] = nums[j-h];
        j = j - h;
      }
      nums[j] = c;
    }
    h = h / 2;
  }
}
```

# Bubble Sort `O(n²)`

* Percorre o vetor, verificando se o valor atual é maior que o seguinte
* Se for maior, efetua-se a troca de posição
* No fim, é certo que o maior valor estará na última posição
* Percorre o vetor, desconsiderando a última posição
* Repete-se até não realizar mais trocas

```C
do
{
  troca = 0;
  for(i = 0; i <= n-2; i++)
  {
    if(v[i]>v[i+1])
    {
      troca=1;
      int aux = v[i];
      v[i] = v[i+1];
      v[i+1] = aux;
    }
  }
}while(troca == 1)
```

# Bucket Sort `O(n²)`

* Particiona um vetor em um número finito de "baldes"
* Cada balde é ordenado individualmente, por diferentes algoritmos ou usando o _bucket sort_ recursivamente
* Eficiente em dados cujos valores são limitados

## Como Método Para Dividir

* Percorre o vetor original, colocando cada elemento em seu respectivo "balde"
* Ordena cada balde não-vazio
* Visita cada balde na ordem e insere os elementos no vetor original

## Recursivo

* Divide-se o vetor original em `n/2` baldes, sendo `n` o tamanho do vetor
* Ordena cada balde
* Agrupa-se cada balde menor em um balde imediatamente maior
* Sucessivamente até existir um único balde de tamanho `n`

# Merge Sort

## Iterativo

## Recursivo

# Quicksort `O(n²) / O(nlog(n))`

* **INSTÁVEL**
* Particiona um vetor em dois, de acordo com um pivô
* Para cada valor menor que o pivô, move-se para a esquerda
* Para cada valor maior que o pivô, move-se para a direita
* Ordena-se recursivamente os valores menores e os valores maiores
* Encontrar um bom pivô é um problema
* Encontrar o mediano é `O(n)`, tornando o algoritmo `O(nlog(n))`

```
Sub QuickSort(ByRef vetor() As Long, ByVal inicio As Long, ByVal final AsLong, ByRef iteracoes As Long)
  Dim pivo As Long
  Dim i As Long
  Dim j As Long
  iteracoes = iteracoes + 1
  If final > inicio Then
    i = inicio
    j = final
    pivo = vetor(Fix((inicio + final) / 2))
    While i <= j
      While vetor(i) < pivo
        i = i + i
      Wend
      While pivo < vetor(j)
        j = j - 1
      Wend
      If i <= j Then
        Call Troca(vetor(i), vetor(j))
        i = i + 1
        j = j - 1
      End If
    Wend
    Call QuickSort(vetor, inicio, j, iteracoes)
    Call QuickSort(vetor), i, final, iteracoes)
  End if
End Sub

Sub Troca(ByRef val1 AsLong, ByRef val2 AsLong)
  Dim aux As Long
  aux = val1
  val1 = val2
  val2 = aux
End Sub
```

# Heap Sort `O(nlog(n))`

```
Heapsort(A)
  BuildHeap(A)
  for i <- length (A) down to 2 do
    exchange A[1] <-> A[i]
    heap-size[A] <- heap-size [A]-1
    Heapify(A, 1)
```

```C
void heapSort(int numbers[], int array_size)
{
  int i, temp;

  for(i = (array_size / 2) - 1; i >= 0; i--)
  {
    siftDown(numbers, i, array_size);

  for(i = array_size-1; i >= 1; i--)
  {
    temp = numbers[0];
    numbers[0] = numbers[i];
  }
    numbers[i] = temp;
    siftDown(numbers, 0, i-1);
  }
}

void siftDown(int numbers[], int root, int bottom)
{
  int done, maxChild, temp;

  done = 0;
  while((root*2 == bottom) && (!done))
  {
    if(root*2 == bottom)
    {
      maxChild = root * 2;
    }
    else if(numbers[root*2] > numbers[root*2+1])
    {
      maxChild = root * 2;
    }
    else
    {
      maxChild = root * 2 + 1;
    }

    if(numbers[root] < numbers[maxChild])
    {
      temp = numbers[root];
      numbers[root] = numbers[maxChild];
      numbers[maxChild] = temp;
      root = maxChild;
    }
    else
    {
      done = 1;
    }
  }
}
```

## Heaps

* Uma árvore binária em que todos os níveis estão completamente preenchidos, exceto o menor nível
* Representa-se o heap em ordem de nível, da esquerda para a direita
* Índice da raíz é 1
* Pode ser descoberto o índice do pai e filhos da seguinte forma:

```
PARENT (i)
  return floor(i/2)
LEFT (i)
  return 2i
RIGHT (i)
  return 2i+1
```

* Propriedade: `A[PARENT (i)] >= A[i]`
* Assim, o maior elemento do _heap_ é armazenado na raíz, e os menores, nas folhas.

## Insere/Remove

* _heapify-up_:
  * Comece inserindo o valor no nó disponível
  * Compare com o pai, se pai for menor, troque
  * Faça isso até encontrar um pai maior, ou chegar na raíz
* _heapify-down_:
  * Troque o nó com a última folha
  * Exclua a folha
  * Realize o _heapify_

## Build-Heap/Heapify

* _heapify_ `O(log(n))`:
  * Serve para corrigir falhas da propriedade _heap_
  * Encontre a posição da maior chave filha e compare com o pai
  * Se o pai for menor, troque o pai com a maior chave filha
  * A troca pode quebrar a propriedade de _heap_. Assim, _heapify_ deve ser chamado utilizando o maior nó filho como a nova raíz

```
Heapify(A, i)
  l <- left [i]
  r <- right [i]
  if l <= heap-size [A] and A[l] > A[i]
    then largest <- l
    else largest <- i
  if r <= heap-size [A] and A[i] > A[largest]
    then largest <- r
  if largest != i
    then exchange A[i] <-> A[largest]
      Heapify(A, largest)
```

* _build-heap_ `O(n)`:
  * Serve para transformar um vetor em _heap_
  * Aplica _heapify_ na metade dos elementos, assim excluindo as folhas

```
BuildHeap(A)
  heap-size(A) <- length [A]
  For i <- floor(length[A]/2) down to 1 do
    Heapify(A, i)
```

# Counting Sort `O(n)`

* Assume que cada nó está em uma fronteira entre `1` e um valor máximo `k`
* Consiste em determinar, para cada elemento `x`, a quantidade de elementos menores que `x`
* Necessita de 3 vetores:
  * `A[1..n]`: Vetor original
  * `B[1..n]`: Mantém a saída ordenada
  * `c[1..k]`: Armazenamento temporário

```
CountingSort(A, B, k)
  for i <- 1 to k do
    c[i] <- 0
  for j <- 1 to n do
    c[A[j]] <- c[A[j]] + 1
  // c[i] now contains the number of elements equal to i
  for i <- 2 to k do
    c[i] <- c[i] + c[i-1]
  // c[i] now contains the number of elements <= i
  for j <- n downto 1 do
    B[c[A[j]]] <- A[j]
    c[A[j]] <- c[A[j]] - 1
```

# Radix Sort `O(n)`

* Ordena, a partir do menor dígito significativo até o maior dígito significativo, o vetor utilizando algum algoritmo de ordenação

```
RadixSort(A, d)
  for i <- 1 to d do
  use a stable sort to sort A on digit i
  // counting sort will do the job
```

## MSD

* Ordena em ordem crescente, de forma inversa

## LSD

* Ordena em ordem crescente, de forma normal
