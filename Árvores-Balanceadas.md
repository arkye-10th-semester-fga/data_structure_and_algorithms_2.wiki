# AVL

* Fator de balanceamento:
  * `h da subárvore direita` - `h da subárvore esquerda`
  * Se FB negativo: rotação direita
  * Se FB positivo: rotação esquerda
* Casos de balanceamento:
  * Caso 1: Nó raiz com FB 2 ou -2, filho com FB 1 ou -1 com o mesmo sinal. Rotação Simples
  * Caso 2: Nó raiz com FB 2 ou -2, filho com FB -1 ou 1 com sinais trocados. Rotação Dupla
    * Rotaciona na direção apropriada do 1, depois rotaciona nó 2 na direção oposta

```C
void rot_dir(NODEPTR p)
{
  NODEPTR q, temp;
  q = p->esq;
  temp = q->dir;
  q->dir = p;
  p->esq = temp;
  p = q;
}
```

```C
void rot_dir(NODEPTR p)
{
  NODEPTR q, temp;
  q = p->dir;
  temp = q->esq;
  q->esq = p;
  p->dir = temp;
  p = q;
}
```

```C
void rot_esq_dir(NODEPTR p)
{
  rot_esq(p->esq);
  rot_dir(p);
}
```

```C
void rot_esq_dir(NODEPTR p)
{
  rot_dir(p->dir);
  rot_esq(p);
}
```

# R&B

* Propriedades:
  1. Um nó é vermelho ou preto
  2. A raiz é preta
  3. Todas as folhas (nil) são pretas
  4. Ambos os filhos de todos os nós vermelhos são pretos
  5. Todo caminho de um dado nó para qualquer de seus nós folhas descendentes contém o mesmo número de nós pretos

* Caso 1: Novo nó `N` está na raíz

```C
void insercao_caso1(struct node *n)
{
  if(n->pai == NULL)
    n->cor = PRETA;
  else
    insercao_caso2(n);
}
```

* Caso 2: Novo nó `N` tem pai `P` preto

```C
void insercao_caso2(struct node *n)
{
  if(n->pai->cor == PRETA)
    return;
  else
    insercao_caso3(n);
}
```

* Caso 3: Novo nó `N` tem pai `P` e tio `U` vermelhos. Troca-se os sinais do pai, tio e avô `G`, e reverifica os casos à partir do avô

```C
void insercao_caso3(struct node *n)
{
  struct node *u = tio(n), *g;

  if((u != NULL) && (u->cor == VERMELHA))
  {
    n->pai->cor = PRETA;
    u->cor = PRETA;
    g = avo(n);
    g->cor = VERMELHA;
    insercao_caso1(g);
  }
  else
  {
    insercao_caso4(n);
  }
}
```

* Caso 4: Novo nó `N` tem pai `P` vermelho e tio `U` preto. `N` é filho a direita de `P`, e `P` o filho a esquerda do avô `G`. Se faz necessário uma rotação a esquerda: Troca os papéis de `N` e `P`

```C
void insercao_caso3(struct node *n)
{
  struct node *g = avo(n);

  if((n == n->pai->direita) && (n->pai == g->esquerda))
  {
    rotacionar_esquerda(n->pai);
    n = n->esquerda;
  }
  else if((n == n->pai->esquerda) && (n->pai == g->direita))
  {
    rotacionar_direita(n->pai);
    n = n->direita;
  }
  insercao_caso5(n);
}
```

* Caso 5: Novo nó `N` tem pai `P` vermelho e tio `U` preto. `N` é filho a esquerda de `P`, e `P` o filho a esquerda do avô `G`. Se faz necessário uma rotação a direita: `P` se torna pai de `N` e `G`, e `U` filho de `G`. As cores de `P` e `G` são trocadas.


```C
void insercao_caso3(struct node *n)
{
  struct node *g = avo(n);

  n->pai->cor = PRETA;
  g->cor = VERMELHA;
  if((n == n->pai->esquerda) && (n->pai == g->esquerda))
  {
    rotacionar_direita(g);
  }
  else
  {
    rotacionar_esquerda(g);
  }
}
```