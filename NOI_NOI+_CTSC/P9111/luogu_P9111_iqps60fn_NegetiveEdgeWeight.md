都快在做题计划里待两个月了，为什么这么颓。

---

设一个点 $u$ 在第 $t_u$ 个时刻被选中。那么对于一个 $t_u<t_v$ 的点对 $(u,v)$ 就可以连一条 $u\to v$ 的边表示 $u$ 会传递至 $v$。设点 $u$ 可以访问到 $k_u$ 个点（包括自己），可以将题目转化为将树上的边定向，求 $\sum_{i=1}^{n} k_id_i$ 的最大值。

考虑树形 dp。由于一个点 $u$ 能到达的总节点数 $i$ 受到整棵树定向的影响，而在 $u$ 的子树内部，能到达的节点数 $j$ 仅与子树内的定向有关，可以设计状态 $f_{u,i,j}$ 表示：以 $u$ 为根的子树内已经全部定向，且点 $u$ 在整棵树中能到达 $i$ 个点，在其子树内能到达 $j$ 个点时，子树内部所能产生的最大贡献。

直接 $O(n^2)$ 算无法考虑 $u$ 到底能到达所有点，所以直接枚举点 $u$ 能额外到达多少个点即可，记为 $k$。

合并 $u$ 和子树 $v$ 时分讨方向：

若 $u\to v$，那么 $u$ 就可以到达 $v$ 可以到达的所有点，而 $v$ 能到达的所有点都在 $v$ 的子树内，所以 $i_v=j_v=k$。这时候会额外增加 $kd_u$ 的贡献，转移方程为：

$$f_{u,i,j+k}\leftarrow\max\big(f_{u,i,j}+f_{v,k,k}+kd_u\big)$$

若 $v\to u$，那么点 $v$ 的子树内部就有 $k$ 个点，而且可以通过 $u$ 额外走向 $i$ 个点。转移方程为：

$$f_{u,i,j}\leftarrow\max\big(f_{u,i,j}+f_{v,i+k,k}\big)$$

合并完后还可以从 $u$ 额外到达子树外面的 $(i-j)$ 个点，加上 $d_u(i-j)$ 的贡献即可。最后答案就是 $f_{1,i,i}$。

:::info[note]
注意转移不能有后效性，所以上文中所有的转移都是额外开一个 $tmp_{i,j}$ 算的。
:::

按题解模拟即可。（什

---
:::success[Code]
代码细节还是比较少的。
```cpp
#include<bits/stdc++.h>
#define For(a,b,c) for(int a=(int)b;a<=(int)(c);a++)
#define inf 0x3f3f3f3f3f3f3f3f
#define int long long
using namespace std;
constexpr int N=405,MOD=998244353;
int n,sz[N],head[N],to[N<<1],nxt[N<<1],ecnt,d[N],f[N][N][N],tmp[N][N];
void add(int u,int v){
	to[++ecnt]=v;
	nxt[ecnt]=head[u];
	head[u]=ecnt;
}
void dfs(int u,int p){
	sz[u]=1;
	For(i,1,n)
		For(j,1,n)
			f[u][i][j]=-inf;
	For(i,1,n)
		f[u][i][1]=d[u];
	for(int e=head[u];e;e=nxt[e]){
		int v=to[e];
		if(v==p)
			continue;
		dfs(v,u);
		For(i,1,n)
			For(j,1,sz[u]+sz[v])
				tmp[i][j]=-inf;
		For(i,1,n)
			For(j,1,sz[u])
				For(k,1,sz[v]){
					if(f[v][k][k]!=-inf&&j+k<=i)
						tmp[i][j+k]=max(tmp[i][j+k],f[u][i][j]+f[v][k][k]+k*d[u]);
					if(i+k<=n&&f[v][i+k][k]!=-inf)
						tmp[i][j]=max(tmp[i][j],f[u][i][j]+f[v][i+k][k]);
				}
		sz[u]+=sz[v];
		memcpy(f[u],tmp,sizeof f[u]);
	}
	For(i,1,n)
		For(j,1,sz[u])
			if(f[u][i][j]!=-inf)
				if(i>=j)
					f[u][i][j]+=(i-j)*d[u];
				else
					f[u][i][j]=-inf;
}
signed main(){
	cin>>n;
	For(i,1,n)
		cin>>d[i];
	For(i,2,n){
		int c;
		cin>>c;
		add(i,c);
		add(c,i);
	}
	dfs(1,0);
	int ans=-inf;
	For(i,1,n)
		ans=max(ans,f[1][i][i]);
	cout<<ans<<'\n';
	return 0;
}
```
:::
