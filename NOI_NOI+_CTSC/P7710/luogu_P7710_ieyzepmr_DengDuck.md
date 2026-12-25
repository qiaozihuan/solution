实现参考的是 $\text{5k\_sync\_closer}$ 的做法，代码是照着写理解的。

我调参调了一小会儿。

首先树上查询肯定是不好弄的，考虑求出 $\text{DFS}$ 序，数组每一项记录其深度。

则问题变成在区间 $[dfn_x,dfn_x+sz_x-1]$ 中 $dep_y\equiv dep_x+a\pmod p$ 的 $y$ 项进行修改（注意这里的 $a,p$ 是将给出的操作转换得出的）。

注意到根号分治处理在线问题都是整体操作，这里却是区间操作，考虑分块处理，块长为 $B$，边界块暴力修改。

那么我们对于每个块操作就相当于整体操作了。

思考 $p\leq k$ 的情况，可以直接打标记，$f_{i,j,k}$ 表示第 $i$ 块模 $j$ 为 $k$ 的值需要加上的值，一共有 $\dfrac n B$ 块。

$p\geq k$ 的情况我们发现深度的种类很少,考虑直接维护 $g_{i,j}$ 表示深度为 $i$ 的点在第 $j$ 块需要加上的值，

注意到直接做区间加要进行 $\dfrac n k$ 次，直接跑肯定寄，而查询是单点查询，所以可以用差分。

时间复杂度为 $\mathcal O((B+\dfrac n B+K+\dfrac n K)q)$，需要调试块长和阈值。

不要开 `long long`，我试了一下开 `long long ` 直接起飞。

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=3e5+5;
const int B=2000;
const int K=200;
const int M=N/B+5;

int n,m,op,rt,x,y,z,a[N],tot,t[N],L[N],R[N],rev[N],dfn[N],sz[N],dep[N],f[M][K+5][K+5],g[N][M];
vector<int>v[N];
void dfs(int x,int fa)
{
	dfn[x]=++tot,rev[tot]=x,sz[x]=1;
	dep[x]=dep[fa]+1;
	for(int i:v[x])
	{
		if(i==fa)continue;
		dfs(i,x);
		sz[x]+=sz[i];
	}
}
void work(int l,int r,int x,int y,int z,int rt)
{
	for(int i=l;i<=r;i++)
	{
		if((dep[rev[i]]-dep[rt])%x==y)a[rev[i]]+=z;
	}
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)t[i]=(i-1)/B+1;
	for(int i=1;i<=t[n];i++)L[i]=(i-1)*B+1,R[i]=min(L[i]+B-1,n);
	for(int i=2;i<=n;i++)
	{
		scanf("%d",&x);
		v[x].push_back(i);
	}
	dfs(1,0);
	while(m--)
	{
		scanf("%d%d",&op,&rt);
		if(op==1)
		{
			scanf("%d%d%d",&x,&y,&z);
			int l=dfn[rt],r=dfn[rt]+sz[rt]-1;
			if(t[l]==t[r])
			{
				work(l,r,x,y,z,rt);
				continue;
			}
			else
			{
				work(l,R[t[l]],x,y,z,rt);
				work(L[t[r]],r,x,y,z,rt);
				if(x<=K)
				{
					for(int i=t[l]+1;i<t[r];i++)f[i][x][(dep[rt]+y)%x]+=z;
				}
				else
				{
					for(int i=dep[rt]+y;i<n;i+=x)g[i][t[l]+1]+=z,g[i][t[r]]-=z;
				}
			}
		}
		else
		{
			int ans=a[rt],k=t[dfn[rt]];
			for(int i=1;i<=K;i++)ans+=f[k][i][dep[rt]%i];
			for(int i=1;i<=k;i++)ans+=g[dep[rt]][i];
			printf("%d\n",ans);
		}
	}
}
```
