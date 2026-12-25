首先我们可以发现当 $k^2\ge n$ 时 Daniel 必胜，构造一种最坏的情况是根节点下面挂 $k$ 条长度为 $k$ 的链，此时你只需在第 $i$ 条链上标记第 $i$ 个节点即可，此时 $k$ 的范围变成了 $k \le 19$。

看到这个范围我们考虑状压，

我们称一个点被覆盖了当且仅当它有至少一个祖先被标记了，

问题转化为选 $\le k$ 个点可不可以覆盖所有深度为  $k$ 的叶子节点。

首先可以证明同一个深度的点选多于一个肯定不优，当棋子在第 $i$ 层时 ， 我们标记第 $i+1$ 层的节点一定最优，因为可以覆盖更多深度为 $k$ 的叶子节点。

我们定义 $f_{i,j}$ 表示覆盖了前 $i$ 个深度为 $k$ 的叶子节点，选择深度的状态为 $j$ 是否可行。

用 dfs 求出一个点覆盖的叶子节点区间 $[L_i,R_i)$（注意是左闭右开），可以列出转移，复杂度  $\mathcal{O(n2^k)}$。

tips：用 bitset 可以优化到 $\mathcal{O(n2^{k-5})}$ 的复杂度。


```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
//每一层选择一个节点，覆盖所有的叶子（第k层的节点）
//dp[i][j]表示覆盖了i个叶子，选了点的层状态是j
const int MAXN = 8e2 + 10; 
const int MR = (1<<20) + 10;
int n,m,k;
int dep[MAXN],L[MAXN],R[MAXN],tot=0;
vector<int>G[MAXN],E[MAXN];
bool f[MAXN][MR];
void dfs(int u,int fth){
	dep[u]=dep[fth]+1;
	if(dep[u]==k-1){
		L[u]=tot++,R[u]=++tot;
		return ;
	}
	L[u]=tot;
	for(int v:G[u]){
		if(v==fth) continue;
		dfs(v,u);
	}
	R[u]=tot;
}

int main(){
	scanf("%d%d",&n,&k);
	if(k*k>=n) puts("DA"),exit(0);
	m=(1<<k)-1;
	FL(i,1,n-1){
		int u,v;
		scanf("%d%d",&u,&v);
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dep[0]=-2;
	dfs(1,0);
	f[0][0]=1;
	FL(i,2,n) E[L[i]].push_back(i);
	FL(i,0,tot){
		FL(j,0,m){
			if(!f[i][j]) continue;
			for(int l:E[i]) if(!(j&1<<dep[l])) f[R[l]][j|1<<dep[l]]|=f[i][j];
		}
	}
	bool t=0;
	FL(i,0,m) t|=f[tot][i];
	puts(t?"DA":"NE");
	return 0;
}
```
