让我们淀粉质。

### 题意

给定一棵树，每个点有一个属性 $T$，现在你可以从任意一个点出发，记为 $s$，并移动最多 $D$ 步，不能经过重复点。对于一个终点 $t$，若满足 $\mathrm{dis}(s,t) \le D$ 且 $s \to t$ 的路径上有一点 $x$，满足 $\mathrm{dis}(s,x) \ge T_x$，则称终点 $t$ 合法。问对于每个 $s$ 合法终点的数量。

### 思路

直接考虑 $s \to t$ 的路径还要考虑 $\mathrm{lca}(s,t)$，感觉比较麻烦，于是使用点分治来维护路径。

那么现在只需要考虑不同子树中 $s \to rt \to t$ 的路径就可以了。

第一个条件是好维护的，把距离拆开有 $dep_s+dep_t \le D$，移项得到 $dep_s \le D-dep_t$。

第二个条件分两种情况考虑：
- $s \to rt$ 的路径上没有有满足 $\mathrm{dis}(s,x) \ge T_x$ 的点：那么 $rt \to t$ 的路径有满足条件的点，即 $t$ 存在一个祖先 $x$ 满足 $dep_s \ge T_x-dep_x$。
- $s \to rt$ 的路径上已经有满足 $\mathrm{dis}(s,x) \ge T_x$ 的点：即 $s$ 存在一个祖先 $x$ 满足 $dep_s \ge T_x+dep_x$，那么 $t$ 没有额外限制。

第二个条件可以预处理每个点的最小的 $T_x-dep_x$，记为 $L_t$。然后开两个桶，对于一个 $t$，在第一个桶的 $[L_t,D-dep_t]$ 的位置增加 $1$ 的贡献，表示 $s$ 满足第一种情况；在第二个桶的 $[1,D-dep]$ 的位置增加 $1$ 的贡献，表示 $s$ 满足第二种情况。

对于一个子树统计答案时，先去掉子树内的贡献，然后考虑当前搜到一个 $s$ 时，它满足哪一种情况，这个可以在递归时维护最小的 $T_x+dep_x$ 得到，然后根据它满足的情况在对应的桶中取 $dep_s$ 的位置累加贡献即可。

这两个桶可以通过树状数组维护，则总时间复杂度 $O(n \log^2 n)$。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=4e5+5;

namespace BIT{
	int len;
	int sum[2][N];

	inline void init(int _len){len=_len;}

	inline void modify(int x,int v,int tr){
		for(;x<=len;x+=x&-x)sum[tr][x]+=v;
	}

	inline int query(int x,int tr){
		int res=0;
		for(;x;x-=x&-x)res+=sum[tr][x];
		return res;
	}
}

int n,D;
int T[N];
int u[N],v[N],l[N],to[N<<1];
int ans[N];

int rt,sum,Max,siz[N];
bool vis[N];
int dep[N],minL[N];

inline void getRoot(int x,int fa){
	int S=0;
	siz[x]=1;
	for(int i=l[x];i<l[x+1];i++){
		int y=to[i];
		if(y==fa||vis[y])continue;
		getRoot(y,x);
		siz[x]+=siz[y];
		S=max(S,siz[y]);
	}
	S=max(S,sum-siz[x]);
	if(!rt||Max>S)rt=x,Max=S;
}

inline void dfs(int x,int fa,bool fl=true,int sgn=1){
	if(fl){
		minL[x]=T[x]-dep[x];
		if(fa)minL[x]=min(minL[x],minL[fa]);
	}
	int L=max(minL[x]+1,1),R=min(D-dep[x]+1,n);
	if(L<=R)BIT::modify(L,sgn,0),BIT::modify(R+1,-sgn,0);
	if(R>=1)BIT::modify(1,sgn,1),BIT::modify(R+1,-sgn,1);
	for(int i=l[x];i<l[x+1];i++){
		int y=to[i];
		if(y==fa||vis[y])continue;
		if(fl)dep[y]=dep[x]+1;
		dfs(y,x,fl,sgn);
	}
}

inline void getAns(int x,int fa,int Min){
	Min=min(Min,T[x]+dep[x]);
	ans[x]+=BIT::query(dep[x]+1,dep[x]>=Min);
	for(int i=l[x];i<l[x+1];i++){
		int y=to[i];
		if(y==fa||vis[y])continue;
		getAns(y,x,Min);
	}
}

inline void verDiv(int x){
	dep[x]=0;
	dfs(x,0);
	ans[x]+=BIT::query(1,dep[x]>=T[x]+dep[x]);
	for(int i=l[x];i<l[x+1];i++){
		int y=to[i];
		if(vis[y])continue;
		dfs(y,x,false,-1);
		getAns(y,x,T[x]+dep[x]);
		dfs(y,x,false);
	}
	dfs(x,0,false,-1);
	vis[x]=true;
	for(int i=l[x];i<l[x+1];i++){
		int y=to[i];
		if(vis[y])continue;
		sum=siz[y];
		rt=Max=0;
		getRoot(y,x);
		verDiv(rt);
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>D;
	for(int i=1;i<=n;i++)
		cin>>T[i];
	for(int i=1;i<n;i++){
		cin>>u[i]>>v[i];
		l[u[i]]++;
		l[v[i]]++;
	}
	for(int i=2;i<=n+1;i++)l[i]+=l[i-1];
	for(int i=1;i<n;i++){
		to[--l[u[i]]]=v[i];
		to[--l[v[i]]]=u[i];
	}
	BIT::init(n);
	sum=n;
	getRoot(1,0);
	verDiv(rt);
	for(int i=1;i<=n;i++)
		cout<<ans[i]<<'\n';
	return 0;
}
```
::::
