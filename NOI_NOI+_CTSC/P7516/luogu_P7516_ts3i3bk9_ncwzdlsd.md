DP。

函数 $f(u,G)$ 也可表示为对于 $[1,u]$ 范围内的点，满足与 $u$ 双联通的点对数。

一个点对 $(u,v)$ 对答案有贡献，当且仅当路径 $u\rightarrow v$ 和 $v\rightarrow u$ 不经过区间 $[1,v)$ 范围内的点。

> 证明：如果存在 $[1,v)$ 范围内的点 $p$，那么 $p$ 一定与 $u$ 双联通，那么一定会被删去，矛盾。

删边操作不易进行，考虑倒序枚举。加边操作之后，有贡献的点对数不减。

设计状态 $f(i,j)$ 表示 $i$ 能不经过 $[1,i)$ 内的点到达 $j$ 的最早时刻。

按照编号从大到小加入边，一定可以找到一个分界点使得 $(u,v)$ 恰好变为有贡献的点对，分界点即为 $u,v$ 中所有互联边中编号最小的边的最大值。

状态转移：
$$
f(i,j)=\max(f(i,j),\min(f(i,k),f(k,j)))
$$
答案差分维护即可。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const int maxn=1005,maxm=2e5+5;
ll f[maxn][maxn],g[maxm],ans[maxm];

inline int read()
{
	int x=0,f=1;
	char ch=getchar();
	while(ch>'9'||ch<'0'){if(ch=='-') f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return x*f;
}


signed main()
{
	int n=read(),m=read();
	for(int i=1,u,v;i<=m;++i) u=read(),v=read(),f[u][v]=i;
	for(int k=n;k>=1;--k)
	{
		for(int i=k+1;i<=n;++i) g[min(f[i][k],f[k][i])]++;
		for(int i=1;i<=k;++i)
			for(int j=i;j<=n;++j)
				f[i][j]=max(f[i][j],min(f[i][k],f[k][j])),f[j][i]=max(f[j][i],min(f[j][k],f[k][i]));
	}
	ans[m+1]=n;
	for(int i=m;i>=1;i--) ans[i]=ans[i+1]+g[i];
	for(int i=1;i<=m+1;i++) cout<<ans[i]<<' ';
	return 0;
}
```
