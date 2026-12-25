### Preface 

考场上一眼拆位，想了想好像不太对，直接把拆位毙了，写了个 36 分位运算卷积。。。

### Problem

给你一棵树，点有点权，定义一种断边方案的权值为所有连通块的点权异或和的乘积，求所有断边方案的权值总和。

### Solution

#### 算法 1

直接枚举所有断边方式，共 $2^{n-1}$ 种，暴力计算其权值。复杂度约为 $O(n 2^{n-1})$，可以通过测试点 $1-2$，期望得分 $8pts$。

#### 算法 2

计数题考虑 DP。

设状态 $f_{u,k}$ 表示考虑完节点 $u$ 的子树，节点 $u$ 所在的连通块的当前的异或值为 $k$ 时的总权值。

易得转移方程式

若不断边，

$$f_{u,k} = \sum_{i \oplus j =k} f_{u,i} \times f_{v,j}$$

若断边，

$$f_{u,k} = \sum f_{u,k} + j\times f_{v,j}$$

直接在树上 DP 即可。复杂度为 $O(n V^2)$，其中 $V$ 为值域，可以通过测试点 $3-11$，结合上文算法期望得分 $44pts$。

#### 算法 2.5

注意到算法 2 的 DP 形式是一个位运算卷积的形式，直接用 FWT 进行优化，复杂度为 $O(n V \log V)$，可以继续通过测试点 $12-16$，结合上文算法期望得分 $64pts$。

#### 算法 3

上个算法的状态数已经达到了 $n V$，需要优化状态设计。

注意到，在同一个连通块中，权值的每一位对答案的贡献是独立的，考虑拆位。

设 $f_{u,i,0/1}$ 表示考虑完节点 $u$ 的子树，节点 $u$ 所在的连通块的当前的异或值的第 $i$ 位为 0 或 1 时的总权值。

若不断边，则 

$$f_{u,i,0} = \sum f_{u,i,0} \times f_{v,i,0} + f_{u,i,1} \times f_{v,i,1}$$

$$f_{u,i,1} = \sum f_{u,i,1} \times f_{v,i,0} + f_{u,i,0} \times f_{v,i,1}$$

若要断开边，则

$$f_{u,i,0} = \sum f_{u,i,0} \times f_{v,j,1} \times 2^j$$

$$f_{u,i,1} = \sum f_{u,i,1} \times f_{v,j,1} \times 2^j$$

直接计算的复杂度是 $O(n\log^2 V)$，可以使用前缀和加预处理 2 的幂次对第二种转移进行优化，复杂度为 $O(n\log V)$，可以通过所有测试点，期望得分 $100pts$。

此题空间只有 512MB，注意优化空间。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
const int maxn=5e5+5,logv=63,MOD=998244353;
struct egde{
	int to,nxt;
}e[maxn];
int head[maxn],_;
void adde(int u,int v)
{
	e[++_].to=v;
	e[_].nxt=head[u];
	head[u]=_;
}

int f[maxn][64][2];
int g[maxn][64][2];
int fa[maxn],p[maxn],n;
int sum[maxn];
long long a[maxn];

void dfs(int u)
{
	for(int i=0;i<=logv;i++)
		f[u][i][(a[u]>>i)&1]=1;
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		dfs(v);
		for(int i=0;i<=logv;i++)
		{
			g[u][i][0]=f[u][i][0];
			g[u][i][1]=f[u][i][1];
			f[u][i][0]=f[u][i][1]=0;
		}
		for(int i=0;i<=logv;i++)
		{
			f[u][i][0]=(f[u][i][0]+1ll*g[u][i][0]*f[v][i][0]%MOD)%MOD;
			f[u][i][0]=(f[u][i][0]+1ll*g[u][i][1]*f[v][i][1]%MOD)%MOD;
			f[u][i][1]=(f[u][i][1]+1ll*g[u][i][1]*f[v][i][0]%MOD)%MOD;
			f[u][i][1]=(f[u][i][1]+1ll*g[u][i][0]*f[v][i][1]%MOD)%MOD;
		}
		for(int i=0;i<=logv;i++)
		{
			f[u][i][0]=(f[u][i][0]+1ll*g[u][i][0]*sum[v]%MOD)%MOD;
			f[u][i][1]=(f[u][i][1]+1ll*g[u][i][1]*sum[v]%MOD)%MOD;
		}
	}
	for(int i=0;i<=logv;i++)
		sum[u]=(sum[u]+1ll*f[u][i][1]*p[i]%MOD)%MOD;
}

signed main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		scanf("%lld",&a[i]);
	for(int i=2;i<=n;i++)
		scanf("%d",&fa[i]),adde(fa[i],i);
	p[0]=1;
	for(int i=1;i<=logv;i++)
		p[i]=1ll*p[i-1]*2%MOD;
	dfs(1);
	printf("%d",sum[1]);
	return 0;
}
```
