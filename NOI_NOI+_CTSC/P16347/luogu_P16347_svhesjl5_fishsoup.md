# 从夯到拉锐评 Sub1~Sub9

神秘愚人节题目，不过还挺有意思的。

## Sub1

理解题目档，直接用 $P$ 指向 $O$ 即可。

评价：请输入文本，拉完了。

### code

```
if(test==1)
{
	printf("3 1\n");
	printf("P 114514 2\n");
	printf("O\n");
	printf("I 1 1");
}
```


## Sub2

先保证你看懂了 $P$，$D$，和 $T$。

引入：

**模型 1：$P$ 向 $D$ 连一个值 $1$ 的边，然后 $D$ 判断如果 $E=0$ 则向 $T$ 加 $x$（$x$ 是常量）。**

这个模型是什么意思呢？这个关键在于 $T$，我们使用 $D$ 向 $T$，使 $T$ 可以一开始就获得一个值，进入工作状态，而 $P$ 就避免了 $D$ 一直传给 $T$。

那么，一开始直接让 $D$ 传给 $T$ 一个 $2$，拿一个 $P$ 空传，延长时间。

评价：使用模型 $1$，还是有点难想的，可以给到人上人。

精细实现可以做到 $n=5$，留给读者思考。

### code

```
if(test==2)
{
	printf("6 1\n");
	printf("I 1 2\n");
	printf("P 0 3\n");
	printf("T 6\n");
	printf("D 0 1 2 3 0 1\n");
	printf("P 1 4\n");
	printf("O\n");
}
```

## Sub3

**模型 2：$C$ 向自己连边。**

这个比较简单，可以保证一个值一直存在。

那么，直接用 $T$，$I_2$ 传给 $T$ 当初始的运行时间，$I_1$ 用 $C$ 存下来。

评价：模型 $2$ 比较简单，可以给到 NPC。

### code

```
if(test==3)
{
	printf("5 1\n");
	printf("I 1 4\n");
	printf("I 2 3\n");
	printf("T 5\n");
	printf("C 3 4\n");
	printf("O\n");
}
```

## Sub4

**模型 3：$P$ 向 $R$ 连 $\inf$ 的边，$R$ 向另外的点连 $-\inf$ 的边。**

可以手推，发现相当于 $\max(0,x)$，注意这里 $\inf$ 不要取满。

那么，把 $\min(x,y)$ 变成 $x-\max(x-y,0)$，就行了。

评价：模型 $3$ 不太好想，需要深度思考 $P$ 和 $R$，可以给到顶级。

### code

```
if(test==4)
{
	printf("10 1\n");
	printf("I 1 3\n");
	printf("I 2 4\n");
	printf("C 5 8\n");
	printf("N 5\n");
	printf("P 10000 6\n");
	printf("R 10000 7\n");
	printf("N 10\n");
	printf("P 0 9\n");
	printf("N 7\n");
	printf("O\n");
}
```

## Sub5

easy，直接构造一条空传的 $P$ 链即可。

评价：NPC。

### code

```
if(test==5)
{
	printf("49 1\n");
	printf("I 1 3\n");
	printf("O\n");
	printf("T 2\n");
	for(int i=4;i<=23;i++) printf("P 0 %d\n",i-1);
	int ct=23;
	printf("D 0 1 1 %d 0 1\n",3+1),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+3),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+4),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+5),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+7),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+8),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+10),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+12),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+13),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+15),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+16),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+18),ct++;
	printf("P 1 %d\n",ct),ct++;
	printf("D 0 1 1 %d 0 1\n",3+20),ct++;
	printf("P 1 %d\n",ct),ct++;
}
```

## Sub6

比较简单，发现难点在于 $\times 2$，可以直接使用 $C$ 连两条边，在实时将值 $+a_i$。

但是怎么输出呢？可以用模型 $1$，向 $T$ 传 $-20$。

评价：没有什么突出特点，但使用了负数传 $T$，可以给到人上人。

### code

```
if(test==6)
{
	printf("7 2\n");
	printf("I 1 2\n");
	printf("C 3 4\n");
	printf("C 2 2\n");
	printf("T 7\n");
	printf("P 1 6\n");
	printf("D 0 1 -39 4 0 1\n");
	printf("O\n");
}
```

## Sub7

最难的来了，也是点数限制 $O(1)$ 中最多的。

发现 $t=2n_{\max}+O(1)$，将 $I_f$ 设为 $2$。

问题在怎么用 $T$，使得每 $2k-1$ 轮都能传出去东西，并且每次 $2k$ 的空隙时，还可以在传一个 $-(2k-1)$ 出来。

发现定时传太难，于是考虑使用模型 $2$ 一直传，这样就解决了问题。

新的问题：怎么将算重的去掉？

答案：同上，在拿一个 $T$ 做一样的操作，最后将 $T$ 传出来的东西取反即可。

评价：夯。

### code

```
if(test==7)
{
	printf("20 2\n");
	printf("I 1 1\n");
	printf("I 3 3\n");
	printf("P 0 4\n");
	printf("P 0 5\n");
	printf("P 0 6\n");
	printf("P 0 7\n");
	printf("T 17\n");
	printf("I 2 9\n");
	printf("C 10 10\n");
	printf("R 1 11\n");
	printf("N 12\n");
	printf("C 12 13\n");
	printf("C 7 14\n");
	printf("T 15\n");
	printf("N 16\n");
	printf("T 20\n");
	printf("P 0 16\n");
	printf("D 0 1 206 16 0 1\n");
	printf("P 1 18\n");
	printf("O\n");
}
```

爆标了一个点。

## Sub8

$\max a_i$？

上文求过 $\max(x,0)$ 了，所以，$\max(x,y)$ 直接写成 $x+\max(y-x,0)$ 就行了，可以搞个环一直做。

评价：顶级。

### code

```
if(test==8)
{
	printf("15 4\n");
	printf("I 1 2\n");
	printf("N 3\n");
	printf("C 4 4\n");
	printf("C 5 5\n");
	printf("P 0 6\n");
	printf("T 15\n");
	printf("I 2 8\n");
	printf("P 10000 9\n");
	printf("R 10000 10\n");
	printf("C 11 12\n");
	printf("N 8\n");
	printf("C 13 6\n");
	printf("P 0 14\n");
	printf("P 0 10\n");
	printf("O\n");
}
```

## Sub9

发现可以用 $D$ 判断 $a_i-k$ 等不等于 $0$，但是不知道怎么一直累加。用模型 $3$ 来一直加，但 $T$ 也不知道什么时候结束。

再相信一次模型 $2$，将累加的结果引向 $R$，$R$ 出一条 $-\inf$ 的边，然后发现可以就直接 $D$ 传 $\inf$。

评价：顶级。

### code

```
if(test==9)
{
	printf("10 1\n");
	printf("I 2 2\n"); 
	printf("C 2 5\n"); 
	printf("I 3 4\n"); 
	printf("N 5\n"); 
	printf("D 0 1 10000 6 0 1\n"); 
	printf("R 10002 10\n"); 
	printf("P 1 8\n"); 
	printf("C 8 6\n");
	printf("I 1 5\n");
	printf("O\n"); 
}
```

## 参考文献

[出题人题解](https://www.luogu.com/article/orxomhb8)
