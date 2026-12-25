::::error[阅读前请注意]{open}

**我写了一篇新的题解，思路可能更加自然：[传送门](https://www.luogu.com.cn/article/di3enhex)**。

**以下部分是我原来的题解，感觉这个构造集合幂级数有点太刻意了，感觉就是为了故意绕开斯特林反演的，除此之外没有任何意义**。


::::

> 斯特林反演是 useless —— [zhouyuhang](https://www.luogu.com.cn/user/314991)
> 
> 人生的三重境界：不会容斥；会容斥；还是不会容斥。

这里提供一种不需要斯特林反演的做法。

特别致谢：[SmpaelFx](https://www.luogu.com.cn/user/729231)、[Gemini 3.1 Pro](https://aistudio.google.com/app/prompts?state=%7B%22ids%22:%5B%221vrQKxFXyVo1NFp4xw7AoxhlOux2HM1rI%22%5D,%22action%22:%22open%22,%22userId%22:%22112413711429373276380%22,%22resourceKeys%22:%7B%7D%7D&usp=sharing)。

设 $cnt(g)$ 表示有多少个子集的异或是图 $g$。

显然答案为：

$$\sum_{g}cnt(g)\cdot [\text{g 连通}]$$

考虑设一个集合幂级数 $F_g(x)$，如果 $S\subseteq V$ 是图 $g$ 的一个连通块，则 $[x^S]F_g(x)=1$，否则 $[x^S]F_g(x)=0$。

再设一个 $G_g(x)$，如果 $S\subseteq V$ 是图 $g$ 若干个连通块的并，则 $[x^S]G_g(x)=1$，否则 $[x^S]G_g(x)=0$。

注意到对于给定的图 $g$，将一个连通块的并划分为若干个子连通块的方案是唯一的，因此有

$$G_g(x)=\exp F_g(x)$$

反过来就是

$$F_g(x)=\ln G_g(x)$$

由于我们要求图连通，也就是相当于 $[x^V]F_g(x)=1$，即 $[x^V]\ln G_g(x)=1$。代回原式：

$$=\sum_{g}cnt(g)\cdot [\text{g 连通}]=\sum_{g}cnt(g)[x^V]\ln G_g(x)$$

爆展 $\ln$：

$$=\sum_{g}cnt(g)\sum_{i=1}^{\infty}\frac{(-1)^{i-1}}{i}[x^V](G_g(x)-1)^i$$

进行一些变形：

$$=\sum_{i=1}^n(-1)^{i-1}(i-1)!\sum_{g}cnt(g)[x^V]\frac{(G_g(x)-1)^i}{i!}$$

考虑 $[x^V](G_g(x)-1)^i$ 的组合意义：从图 $g$ 的所有连通块并集中，去掉空集（$-1$），然后 **有序** 选择 $i$ 个，使得它们的 **不交并** 是全集 的方案数。也就是说，我们要对非空集合序列 $S_1\dots S_i$ 计数，满足 $\forall p,q,S_p\cap S_q=\emptyset$ 且 $S_1\cup S_2\cup\dots\cup S_i=V$，并且每个 $S_i$ 都是原图若干个连通块的并。

而除以 $i!$ 表示将 **有序** 选择变为 **无序** 选择。

考虑怎么刻画“集合 $S$ 是原图若干个连通块的并”：这相当于 $S$ 内的点与 $S$ 外的点没有任何连边，而集合 $S$ 内部的点之间可以任意连边，我们不用管！

因此我们考虑再次交换求和顺序，先枚举 $S_1\dots S_i$：

$$=\sum_{i=1}^n(-1)^{i-1}(i-1)!\sum\limits_{S_1\dots S_i}\sum_g cnt(g)[\text{对于任意 }p\neq q,\text{集合 }S_p\text{ 与集合 }S_q \text{ 内的点在图 }g\text{ 上没有连边}]$$

这正是许多别的题解的做法：先 $O(Bell(n))$ 枚举原图点集的一个划分 $S_1\dots S_i$，然后钦定不同集合之间没有连边，每个集合内部任意连边，计算出方案数，最后乘上容斥系数即可。而容斥系数正是上式中的 $(-1)^{i-1}(i-1)!$ ——也就是很多题解用斯特林反演推出来的那个东西。

就这样，我们没有使用斯特林反演，仅仅使用了 $\ln$ 的泰勒展开以及集合幂级数 $k$ 次幂的组合意义，直接推出了容斥系数！

现在剩下的问题就是怎么计算符合条件（不同集合之间没有连边）的 $s$ 张图的子集数量。这部分是简单的，考虑设 $s$ 个 01 变量 $x_1\dots x_s$ 表示每张图选不选，然后对于一条跨过两个集合的边 $(u,v)$，设包含它的图分别为 $g_1\dots g_k$，则要求 $x_{g_1}\oplus\dots x_{g_k}=0$。可以列出一堆异或方程组，设该异或方程组的主元个数为 $t$，则方案数为 $2^{s-t}$。而方程组的主元个数就是矩阵非零行的个数（有效方程个数），也就是线性基的大小。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int MAXN = 15;
int n,s;
ll edges[MAXN][MAXN];
char str[MAXN * MAXN];
int id[MAXN];
__int128 ans;
int fac[MAXN];

void getn(int len){
	if (n)return;
	for (n = 1;n <= 10;n ++)
		if (n * (n - 1) == (len << 1))break;
}

struct XXJ{
	ll base[64];

	XXJ(){memset(base,0,sizeof(base));}

	bool insert(ll x){
		for (int i = 63;i >= 0;i --){
			if (!(x >> i & 1))continue;
			if (base[i])x ^= base[i];
			else{
				base[i] = x;
				return true;
			}
		}
		return false;
	}
};

ll calc(){
	XXJ xxj;
	for (int i = 1;i <= n;i ++)
		for (int j = i + 1;j <= n;j ++)
			if (id[i] != id[j])	
				xxj.insert(edges[i][j]);
	int cnt = 0;
	for (int i = 0;i < s;i ++)cnt += !!xxj.base[i];
	return 1ll << (s - cnt);
}

void dfs(int idx,int mx){
	// printf("dfs %d %d\n",idx,mx);
	if (idx > n){
		__int128 val = (__int128)calc() * fac[mx - 1];
		if (!(mx & 1))val = -val;
		// for (int i = 1;i <= n;i ++)printf("%d ",id[i]);
		// printf("val %lld\n",val);

		ans += val;
		return;
	}
	for (int i = 1;i <= mx + 1;i ++){
		id[idx] = i;
		dfs(idx + 1,max(mx,i));
	}
}

int main(){
	fac[0] = 1;
	for (int i = 1;i <= 10;i ++)fac[i] = fac[i - 1] * i;
	scanf("%d",&s);
	for (int i = 0;i < s;i ++){
		scanf("%s",str);
		getn(strlen(str));
		int p = 0;
		for (int x = 1;x <= n;x ++)
			for (int y = x + 1;y <= n;y ++)
				if (str[p ++] == '1')edges[x][y] |= 1ll << i;
	}
	dfs(1,0);
	assert(ans <= (1ll << s));
	printf("%lld\n",(ll)ans);
	return 0;
}
```
