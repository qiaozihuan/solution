有趣的结论题。

先考虑树上问题。此时“紧密”的点集其实就是非平凡菊花图。

手玩一些情况，我们注意到一个事实：

> Lamma 1：对于一棵 $n\ge 2$ 的树，一定存在至少一种划分方式。
>
> 证明：考虑归纳，设我们已经证明了 $2\le n\le k$ 时均存在拆分方式，现在证明 $n=k+1$ 时存在拆分。
>
> 考虑找到一个叶子 $u$ 和连接这个叶子的节点 $v$，则我们删除 $v$ 周围的**所有**叶子节点后，会形成若干（可能为 $0$）个大小大于等于 $2$ 的树，这是一个子问题。

事实上这个结论可以推广到任意连通图，只要关注一个生成树即可。

所以本题的重点在于“拆分方式唯一”的限制。考虑一下什么时候拆分不唯一：

![](https://cdn.luogu.com.cn/upload/image_hosting/o7b16kqd.png)

此时，$1$ 可以被分给 $2,3$ 号点为中心的菊花图里，已经出现了两种拆分方案。

考虑以 $3$ 号节点为根，则两种拆分方案中，$1$ 可以与 $3$ 连，也可以不与 $3$ 连，而我们不管要不要删除 $1$，根据前面的引理都将剩下的子树拆分。

而 $1$ 号节点作为被“争抢”的对象有什么性质呢？我们发现他周围**没有叶子节点**，而 $3$ 号点周围存在叶子节点。所以自然地想到将周围没有叶子节点的点成为“好节点”，其他节点成为“坏节点”。

特别地，我们认为叶子节点既不是好节点，也不是坏节点。

考虑如果一个好节点和一个坏节点挨着会发生什么事：

![](https://cdn.luogu.com.cn/upload/image_hosting/9ggvehyk.png)

考虑先拆除以 $u$ 为中心，包含两个叶子的菊花，此时剩下了一个 $v$ 的子树，是一种方案。

然后还有一种方案，也是先拆除以 $u$ 为中心，包含 $v$ 和两个叶子的菊花。因为 $v$ 是好节点，所以 $w_1,w_2,w_3$ 的大小至少为 $2$，也一定存在一种拆分其他子树的方案。

这样就出现了矛盾。这也就是说，好节点和坏节点不能~~贴贴~~挨在一起，但是一个图里肯定是存在坏节点的，于是我们得到了一个重要结论：

**合法的图中不存在好节点**

那不存在好节点的图一定合法吗？确实是的。考虑删除最外层的一圈叶子，则剩下的每个节点都不能作为菊花图的叶子节点，所以仅存在一种拆分方案：以剩下的每个点为中心，和它周围的儿子一起拆分出来。

这样我们就解决了树的部分。对于图，仿照以上的分析过程，将“好节点”的定义改为周围不存在度数为 $1$ 的节点即可。

当然，单个三元环也是合法的，这是唯一的例外情况，特判一下即可。

我们终于刻画完了条件，剩下的计数就简单了。

我们发现，外面的叶子和中间的“骨架”其实互不干扰，所以可以分开计算。设 $f_n$ 表示 $n$ 个有标号节点组成的“骨架”的方案数，则答案为：

$$\mathrm{ans}_n=\sum_{m=1}^n \binom n m {m\brace n-m} (n-m)!f_{n-m}$$

其中 $n\brace m$ 表示第二类斯特林数。

发现 $f$ 其实就是有标号无根树计数和有标号连通图计数，套公式或者 $O(n^2)$ 递推即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef unsigned long long ull;

const int N=5009;

int mod,typ;
int ksm(int x,int y){int z=1;for(;y;x=1ll*x*x%mod,y>>=1) if(y&1) z=1ll*z*x%mod;return z;}
int S[N][N],C[N][N];
int f[N];
int pw[N*N],fac[N];
int ans[N];

signed main()
{
	int T;
	scanf("%d%d%d",&T,&mod,&typ);
	
	int lim=5000;
	S[0][0]=1;
	for(int i=1;i<=lim;i++)
	for(int j=1;j<=i;j++)
	S[i][j]=(S[i-1][j-1]+1ll*S[i-1][j]*j)%mod;
	for(int i=0;i<=lim;i++)
	{
		C[i][0]=1;
		for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j-1]+C[i-1][j])%mod;
	}
	fac[0]=1;
	for(int i=1;i<=lim;i++) fac[i]=1ll*fac[i-1]*i%mod;
	
	if(typ==0)
	{
		f[1]=1;
		for(int i=2;i<=lim;i++) f[i]=ksm(i,i-2);
		ans[1]=0,ans[2]=1,ans[3]=3;
	}
	else
	{
		f[1]=1;
		pw[0]=1;
		ans[1]=0,ans[2]=1,ans[3]=4;
		for(int i=1;i<=lim*lim;i++) pw[i]=2ll*pw[i-1]%mod;
		for(int i=2;i<=lim;i++)
		{
			f[i]=pw[i*(i-1)/2];
			for(int j=1;j<i;j++) f[i]=(f[i]+mod-1ll*f[i-j]*C[i-1][j]%mod*pw[j*(j-1)/2]%mod)%mod;
		}
	}
	
	for(int i=4;i<=lim;i++)
	{
		for(int j=1;j<i;j++)
		ans[i]=(ans[i]+1ll*C[i][j]*S[j][i-j]%mod*fac[i-j]%mod*f[i-j]%mod)%mod;
	}
	
	while(T--)
	{
		int x;
		scanf("%d",&x);
		printf("%d\n",ans[x]%mod);
	}
}
```
