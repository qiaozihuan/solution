去年学了一遍过了一年忘光了导致需要重学，赶紧写下以确保明年不用再学一遍。

本文的目的是让读者快速理解并熟练运用 Pólya 定理，大部分的定理不加证明，如果错误之处请在评论区或私信作者指出。

# 速通Part

## 一、群的定义

若存在一个集合 $S$ 与一个二元运算 $·$ 满足以下性质

> - 封闭性 (Closure)：$\forall a,b \in S,a·b \in S$

> - 结合律 (Associativity)：$\forall a,b,c \in S, (a·b)·c=a·(b·c
)$

> - 单位元/幺元 (Identity element)：$\exists e \in S ,\forall a \in S ,e·a=a·e=a$

> - 逆元 (Inverse element)：$\forall a \in S, \exists b \in S,a·b=b·a=e$ 此处称 $b$ 为 $a$ 的逆元，记作 $b=a^{-1}$

满足这些性质的集合与二元运算的二元组 $(S,·)$ 被称作一个 **群**。

生活中有许多常见的群，如整数加法群 $(\mathbb{Z},+)$ 与正实数乘法群 $(\mathbb{+R},\times)$,可以尝试自己证明这些群的性质。

群 $G$ 的大小即为集合 $S$ 的大小，也可以用 $x \in G$ 表示 $x$ 是群中的元素。和集合有子集一样，群也有子群，不过这个之后再提。

下面开始的定理都只能作用于有限群。事实上，在同构意义下，所有有限群都同构于一个置换群（可以简单的理解成有限群就是置换群）。

## 二、置换

**定义**

有限集合到自身的双射称为置换，例如对于一个集合 $S={a_1,a_2,a_3,...,a_n}$，那么它的一个置换可以表示为

$$
\sigma=\begin{pmatrix}a_{p_1},a_{p_2},\dots,a_{p_{n-1}},a_{p_n}\\
a_{q_1},a_{q_2},\dots,a_{q_{n-1}},a_{q_n}\end{pmatrix}
$$

该置换意为将 $a_{p_i}$ 置换为 $a_{q_i}$，其中 $p_1,p_2,\dots,p_n$ 与 $q_1,q_2,\dots,q_n$ 均为 $1,2,\dots,n$ 的排列。

由于在交换置换中第一行的 $a_{p_i},a_{p_j}$ 的同时交换第二行的 $a_{q_i},a_{q_j}$ 所得到的置换是本质相同的，因此我们默认第一行为 $a_1,a_2,\dots,a_n$，此时置换可以直接写作 

$\sigma=(a_{p_1},a_{p_2},\dots,a_{p_n}) $

大小为 $n$ 的集合 $S$ 的本质不同的置换有 $n!$ 种。

**置换乘法**

置换 

$$
f=\begin{pmatrix}a_1,a_2,\dots,a_{n-1},a_n\\
a_{p_1},a_{p_2},\dots,a_{p_{n-1}},a_{p_n}\end{pmatrix}
$$

与置换

$$
g=\begin{pmatrix}a_{p_1},a_{p_2},\dots,a_{p_{n-1}},a_{p_n}\\
a_{q_1},a_{q_2},\dots,a_{q_{n-1}},a_{q_n}\end{pmatrix}
$$

的乘积

$$
f \circ g = \begin{pmatrix}a_1,a_2,\dots,a_{n-1},a_n\\
a_{q_1},a_{q_2},\dots,a_{q_{n-1}},a_{q_n}\end{pmatrix}
$$

**循环置换**

循环置换是一种特殊的置换，可表示为

$$
(a_1,a_2,\dots,a_{n-1},a_n)=\begin{pmatrix}a_1,a_2,\dots,a_{n-1},a_n\\
a_2,a_3,\dots,a_n,a_1\end{pmatrix}
$$

即将 $a_1,a_2,\dots,a_n$ 向前循环移位一位。

若两个循环置换没有相同元素，则称其 **不相交** 。

任意一个置换都可以分解为若干不相交的循环置换的乘积，例如

$$
\begin{pmatrix}a_1,a_2,a_3,a_4,a_5\\
a_3,a_1,a_2,a_5,a_4\end{pmatrix}=(a_1,a_3,a_2)\circ(a_4,a_5)
$$

证明可以看做是从 $a_{q_i}$ 向 $a_{p_i}$ 连一条边，那么置换构成的图必定是由若干个环组成的，每个环都是一个循环置换。  

 
**置换群**

大小为 $n$ 的集合 $S$ 上的所有 $n!$ 个置换与置换乘法 $\circ$ 构成的群称为 **$n$级对称群** ，记作 $S_n$，显而易见其满足群的性质。

对称群的子群称作 **置换群**  。

所有的循环置换也可以构成一类特殊的置换群，我们称其为 **循环群** 。

## 三、轨道-稳定子定理

**群作用** 

设定一个群 $G=(S,·)$ 与一个集合 $T$，定义运算

$$
\phi(g,a),g\in S,a\in T
$$ 

表示群中的元素 $g$ 作用集合中的元素 $a$，也可以写作 $g(a)$ （此处可以将群中的元素看做一种 **运算/操作**）。这里可能比较难懂，具体可以看后面的例题。 

如果满足

$$
\forall a\in T,\phi(e,a)=a
$$
$$
\forall a\in T,f\in S,g\in S,\phi(f,\phi(g,a))=\phi(f·g,a)
$$

则称群 $G$ 作用于集合 $T$。

特别一提，群作用是可逆的（群中元素存在逆元），即对于 $g\in S,x \neq y \Leftrightarrow g(x) \neq g(y)$

下面开始的定理中群作用的集合都为有限集。

**轨道** 

设群 $G$ 作用于集合 $U$ ，则对于元素 $x\in U$，$x$ 的轨道 $G(x)$ 可以表示为集合 $\{g(x)|g\in S\}$。即群 $G$ 中的元素作用于 $x$ 能达到的集合。

**稳定子** 

对于元素 $x\in U$，$x$ 的稳定子 $G^x$ 表示为 $\{g|g\in S,g(x)=x\}$,即群中满足 $g(x)=x$ 的 $g$ 构成的集合。

**轨道-稳定子定理**

$$
|G^x|\times |G(x)|=|G|
$$

即元素 $x$ 的稳定子个数乘以轨道个数等于群的大小。

## 四、Burnside引理

**等价类**

设群 $G$ 作用于集合 $X$，若对于 $x,y\in X$，存在 $g \in G$ 使得 $g(x)=y$，则称 $x,y$ 属于同一等价类。

对于一类等价类计数问题，我们可以使用Burnside引理

$$
|X/G|=\frac{1}{|G|}\sum_{g\in G} X^g
$$

其中 $|X/G|$ 表示集合 $X$ 在群 $G$ 作用下的等价类的数量，而 $X^g$ 表示 $X$ 在群中元素 $g$ 的作用下的不动点的数量，即集合中满足 $g(x)=x$ 的 $x$ 的数量。

## 五、Pólya定理

Burnside引理中群 $G$ 作用的集合 $X$ 是任意的，而Pólya定理中集合 $X$ 必须是一个集合 $A$ 到一个集合 $B$ 的所有映射构成的集合。

一般情况下，Pólya定理使用于经典的染色问题，即将 $n$ 个元素染成 $m$ 种颜色，那么群 $G$ 为 $n$ 个元素的所有置换构成的集合，集合 $A$ 为 $n$ 个元素，集合 $B$ 为 $m$ 种颜色，集合 $X$ 为集合 $A$ 到一个集合 $B$ 的所有映射构成的集合，即将 $n$ 个元素染成 $m$ 种颜色的所有方案构成的集合。

Pólya定理为 

$$
|X/G|=\frac{1}{G}\sum_{g\in G} |B|^{c(g)} 
$$

在染色问题上，设不同构染色方案数为 $L$，这个公式即为

$$
L=\frac{1}{G}\sum_{g\in G} m^{c(g)} 
$$

解决一般的染色问题直接记下面的公式就好了。

其中 $c(g)$ 表示置换 $g$ 的环数，即设置换 $g$ 为 $(a_1,a_2,...,a_n) $ ,从 $i$ 往 $a_i$ 连一条边，建出来的图中的环的数量，也可以说成是置换 $g$ 能拆分成的不相交的循环置换的数量。

## 例题Part

### [P1446 [HNOI2008] Cards](https://www.luogu.com.cn/problem/P1446)

题目中的 

> 输入数据保证任意多次洗牌都可用这 $m$ 种洗牌法中的一种代替，且对每种洗牌法，都存在一种洗牌法使得能回到原状态。

显然这是在告诉我们所有给出的置换构成了一个群。这启发我们想到 Burnside 引理。根据 Burnside 引理，我们只需求出其在每种置换下的不动点数量即可。考虑每一个循环只能染一种颜色，结合题目对每种颜色数量的限制，我们使用一个背包来统计方案数，设 $f_{i,j}$ 表示第一种颜色染了 $i$ 个点，第二种颜色染了 $j$ 个点的方案数（这里其实可以做一个优化，因为我们可以选择一种颜色不统计，所以我们可以选择最多的颜色数不去统计，这样状态数最多为 $\frac{n^2}{9}$，但本题数据范围较小所以随便 dp 都能过）。

```cpp
#include<bits/stdc++.h>
#define N 65
#define pb push_back
using namespace std;
int n,n1,n2,n3,m,mod,a[N],vis[N],f[25][25],ans;
void add(int& a1,int a2) {a1=a1+a2>=mod?a1+a2-mod:a1+a2;}
int qpow(int a1,int a2) {
	int res=1;
	while(a2) {
		if(a2&1) res=1ll*res*a1%mod;
		a1=1ll*a1*a1%mod;
		a2>>=1;
	} return res;
}
int main() {
	cin.tie(0)->sync_with_stdio(0);
	cin>>n1>>n2>>n3>>m>>mod;
	n=n1+n2+n3;
	for(int i=0; i<=m; i++) {
		vector<int> v;
		if(i) for(int j=1; j<=n; j++) cin>>a[j],vis[j]=0;
		else for(int j=1; j<=n; j++) a[j]=j;
		for(int j=1; j<=n; j++) if(!vis[j]) {
			int tot=1,tmp=a[j];vis[j]=1;
			while(tmp!=j) tot++,vis[tmp]=1,tmp=a[tmp];
			v.pb(tot);
		}
		for(int i=0; i<=n1; i++)
			for(int j=0; j<=n2; j++) f[i][j]=0;
		f[0][0]=1;
		for(int x:v) 
			for(int p=n1; ~p; p--)
				for(int q=n2; ~q; q--) {
					if(p>=x) add(f[p][q],f[p-x][q]);
					if(q>=x) add(f[p][q],f[p][q-x]);
				}
		add(ans,f[n1][n2]);
	} printf("%d\n",1ll*ans*qpow(m+1,mod-2)%mod);
}
```


参考文献：

[群论简介 - OI Wiki](https://oi-wiki.org/math/group-theory/)

[置换群 - OI Wiki](https://oi-wiki.org/math/permutation-group/)

[[整理]Polya定理从入门到入土](https://www.cnblogs.com/juruoajh/p/14649943.html)

[[算法笔记] Polya定理 - maoyiting](https://www.cnblogs.com/maoyiting/p/14171300.html#/cnblog/works/article/14171300)

[题解 P4980 【【模板】Polya定理】](https://www.luogu.com.cn/blog/Soulist/solution-p4980)

感谢U群群友的答疑
