这几天跟大佬 gala\_xk 炫耀我会做平衡树模板题了——用 01-trie，于是 gala\_xk 说是不是也能做可持久化？于是我就花了 3 个小时，调出来了。

## 算法介绍：可持久化平衡树

可持久化平衡树维护了一个可重集合，支持在任意历史版本上进行插入、删除、通过排名查元素、通过元素查排名等操作。

但本篇题解不使用可持久化平衡树，而是使用可持久化 01-trie 来完成，可持久化 01-trie 也可以完成可持久化平衡树的部分操作。

:::info[用 01-trie 实现平衡树的优缺点]
优点：虽然说单次操作复杂度是 $\Theta(\log V)$，$V$ 为值域大小，通常比起一些正常的实现 $\Theta(\log n)$ 要高一点点，但由于常数很小，所以经常能跑得比很多实现方法快。而常数与同样复杂度的可持久化权值线段树比起来差不多。而且码量不大。

缺点：与可持久化权值线段树一样，空间复杂度是 $\Theta(n \log V)$，在题目十分毒瘤时会被卡空间（所以一般是先 MLE，而不会 TLE，这也是 01-trie 过不了平衡树加强版的原因）。可以看做有一个 $32$ 的空间大常数，因为在普通实现中只需要一个 bit 来存的信息，在 01-trie 中却需要一个 int 或一个指针来存儿子节点的位置。而且很多平衡树打标记维护序列的题目用 01-trie 和权值线段树都没法做。

**但是空间大这个缺点在可持久化平衡树中便不存在了**，因为传统的平衡树实现因为也要复制路径，所以空间都是 $\Theta(n \log n)$ 的，而且因为递归栈空间还是一些玄学原因，01-trie 所用的空间甚至还比很多方法少。
:::

我们不妨假设读者已掌握 01-trie。

### 修改操作

与可持久化权值线段树一样，在单点修改操作中，可以看做只对 01-trie 中一个叶子节点和其所有祖先进行修改。所以我们新建这些节点，并沿用原历史版本的其他节点——新建的节点两个儿子中的一个也是新建节点，而另一个可以直接指定为原历史版本中该节点的儿子。

![oi.wiki 的图](https://static.cdn.menci.xyz/oi-wiki/ds/images/persistent-seg.png?h=snif2w)

（图片来自 OI wiki 的可持久化线段树一章）

### 查询操作

可以发现，查询操作与用 01-trie 写[【模板】普通平衡树](https://www.luogu.com.cn/problem/P3369)一模一样。

我们需要维护以每个节点为根的子树中的数字数量，称为 $size_x$，设节点 $x$ 的两个儿子分别为 $son_{x,0},son_{x,1}$。

#### 通过排名查元素

对于查询排名为 $x$ 的数（$\operatorname {rank}(x)$），就从根节点往下走，设当前节点为 $y$，看看如果 $size_{son_{y,0}} \ge x$，就走到 $son_{y,0}$，否则走到 $son_{y,1}$，并使 $x \gets x - size_{son_{y,0}}$。

#### 通过元素查排名

对于查询 $x$ 的排名（$\operatorname {find}(x)$），其实是与 01-trie 查找一样的，只不过每次走到 $son_{y,1}$ 时，就让答案加上 $size_{son_{y,0}}$。不过这样得到的答案是比 $x$ 小的数的个数，别忘了加 $1$。

#### 前驱后继

对于前驱后继，我们可以用上面两个操作解决，可以看到 $\operatorname {find}(\operatorname {rank}(x))$ 是可重集合中最小的大于等于 $x$ 的数，我们可以用这个性质来做文章。

1. **前驱**：可以看到可重集合中最大的小于 $x$ 的数就是最小的大于等于 $x$ 的数的前面一个数，所以答案为 $\operatorname {find}(\operatorname {rank}(x) - 1)$。
2. **后继**：可以看到可重集合中最小的大于 $x$ 的数就是最小的大于等于 $x + 1$ 的数，所以答案为 $\operatorname {find}(\operatorname {rank}(x + 1))$。

## 正确性证明以及复杂度分析

正确性是显然的，这里只展开说一下复杂度以及进一步的优化。

### 复杂度

在本题中值域 $V = 2 \times 10^9$。

时间复杂度：在所有情况下均为 $\Theta(n \log V)$。

空间复杂度：在所有情况下均为 $\Theta(n \log V)$。

计算一下空间：

$$
\begin{aligned}
&n \log V \times 3 + n\\
=& 5 \times 10^5 \times \log(2 \times 10^9) \times 3 \times \operatorname{sizeof(int)} + 5 \times 10^5 \times \operatorname{sizeof(int)}\\
=& 5 \times 10^5 \times 31 \times 3 \times 4 \mathrm B + 5 \times 10^5 \times 4 \mathrm B\\
=& 1.88 \times 10^8 \mathrm B\\
\approx& 180 \mathrm {MB}
\end{aligned}
$$

上式中的系数 $3$ 指对于每个节点需要花费 $3$ 个 int 来存储其左右儿子以及子树中的数字数量，又加了一个 $n$ 表示还要开一个数组存储各个历史版本的根节点编号。

实际测试（洛谷提交）中所用空间最大的测试点使用了 169.69MB，远小于题目中的空间限制 1.5GB，轻松通过。

翻翻提交记录会发现，169.69MB 的空间消耗甚至是较少的，比起很多正常做法动辄几百 MB 的空间着实称得上节省空间。

:::info[想进一步提升性能？]
由于本题并不强制在线，所以我们可以把所有询问一次读取，然后把所有有关的值进行离散化（**不要把排名也离散化了**）就可以做到 $\Theta (n \log n)$ 的时空复杂度。此处就不给出代码了。

不过我膜拜了[小粉兔的权值树状数组做法](https://www.luogu.com.cn/article/8xk19w1p)后，发现可以像他一样建出版本树，然后在树上 dfs 以达到 $\Theta(n)$ 的空间复杂度。

所以这题可以把 $n$ 开到 $10^6$，然后把时间限制改到 1s，空间限制改到 40MB，然后就能把所有正经解法都叉掉。~~哈哈哈，我真的太邪恶了。~~
:::

## 代码实现

### 细节

注意要**存每次操作产生的新根节点**，作为后面操作该历史版本的入口。

注意虽然普通的 01-trie 在删除时是不会新建节点的，但可持久化 01-trie 是需要的。

注意如果在插入操作中原历史版本的节点下面没有了，新建后就不用再从原历史版本的节点中复制信息了。

注意数值有可能有负，对于**除了 4 操作**以外的操作 $x_i$ 需要加 $10^9$ 后再使用，对于 4、5、6 操作，结果需要减 $10^9$ 再输出。

对于不存在则忽略删除操作的行为，只需要进行 `find(rank(x)) == x` 的判断即可得知数 $x$ 是否在集合中，正确性显然。

### 代码

经过轻微的压行后不到 100 行。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 500008,MAXLOG = 32,MAXP = MAXN * MAXLOG,V = 1e9;
int nxt[MAXP][2],num[MAXP],ntop = 1,rl[MAXN],n;

inline void insert(int x,int root,int new_root)
{
    int nowad = new_root,yad = root;
    for(int i = 30;~i;i--)
    {
    	const bool nowbit = x & 1 << i;
    	if(i == 30 || yad)
    	{
    		num[nowad] = num[yad];
    	    nxt[nowad][!nowbit] = nxt[yad][!nowbit];
    	    yad = nxt[yad][nowbit];
    	}
    	if(!nxt[nowad][nowbit])
    	    nxt[nowad][nowbit] = ntop++;
    	num[nowad]++;
    	nowad = nxt[nowad][nowbit];
	}
	if(yad) num[nowad] = num[yad];
	num[nowad]++;
}

inline void erase(int x,int root,int new_root)
{
    int nowad = new_root,yad = root;
    for(int i = 30;~i;i--)
    {
    	const bool nowbit = x & 1 << i;
    	num[nowad] = num[yad];
    	nxt[nowad][!nowbit] = nxt[yad][!nowbit];
    	yad = nxt[yad][nowbit];
    	num[nowad]--;
    	if(!nxt[nowad][nowbit])
    	    nxt[nowad][nowbit] = ntop++;
		nowad = nxt[nowad][nowbit];
	}
	num[nowad] = num[yad] - 1;
}

inline int find(int rank,int root)
{
	int nowad = root,ans = 0;
	for(int i = 30;~i;i--)
	{
	    if(num[nowad] < rank) return 2e9 + 1;
		if(nxt[nowad][0] && num[nxt[nowad][0]] >= rank)
		    nowad = nxt[nowad][0];
		else
		{
			rank -= num[nxt[nowad][0]];
		    nowad = nxt[nowad][1];
			ans ^= 1 << i;
		}
	}
	return ans;
}

inline int rnk(int x,int root)
{
	int nowad = root,ans = 0;
	for(int i = 30;~i;i--)
	{
		const bool nowbit = x & 1 << i;
		if(nowbit) ans += num[nxt[nowad][0]];
		nowad = nxt[nowad][nowbit];
		if(!nowad) break;
	}
	return ans + 1;
}

int main()
{
	scanf("%d",&n);
	rl[0] = 0;
	for(int v,opt,x,i = 1;i <= n;i++)
	{
		scanf("%d %d %d",&v,&opt,&x);
		if(opt != 4) x += V;
		rl[i] = opt < 3?ntop++:rl[v];
		if(opt == 1) insert(x,rl[v],rl[i]);
		if(opt == 2)
		{
		    if(find(rnk(x,rl[v]),rl[v]) == x)
			    erase(x,rl[v],rl[i]);
			else rl[i] = rl[v];
		}
		if(opt == 3) printf("%d\n",rnk(x,rl[i]));
		if(opt == 4) printf("%d\n",find(x,rl[i]) - V);
		if(opt == 5) printf("%d\n",find(rnk(x,rl[i]) - 1,rl[i]) - V);
		if(opt == 6) printf("%d\n",find(rnk(x + 1,rl[i]),rl[i]) - V);
	}
	return 0;
 } 
```
