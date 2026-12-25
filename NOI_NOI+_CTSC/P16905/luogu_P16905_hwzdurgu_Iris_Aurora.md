> 给定 $n$ 个节点的树。
>
> 若一个排列 $p_1,p_2,\cdots,p_n$ 同时满足以下两个条件，则称它为**合法排列**：
>
> 1. $\forall i\in [2,n]$，满足 $dis(p_{i-1},p_{i})\le K$。
> 2. $\forall 1\le i<j\le n$，满足 $dis(1,p_i)\le dis(1,p_j)$。
>
> 令 $f(K)$ 表示合法排列的数量。
>
> 现在给出 $Q$ 个正整数 $K_1,K_2,\dots,K_Q$，求 $f(K_1),f(K_2),\cdots,f(K_Q)$ 的值，对 $10^9+7$ 取模后的结果。
>
> $1\le T\le 5\times 10^5,1\le Q\le n\le 5\times 10^5,1\le K_i\le n$。

首先显然第二个条件等价于点要按照深度**从小到大**分层排列。

我们设深度为 $d$ 的点集为 $S_d=\{x|dep_x=d\}$，$cnt_d=|S_d|$。

那么要求同层之间相邻两个点的距离要 $\le K$，以及相邻两层之间，上一层最后一个点和下一层第一个点的距离要 $\le K$。

设深度为 $d$ 的层中有点 $u,v$，那么 $dis(u,v)=dep_u+dep_v-2dep_{\mathrm{lca}(u,v)}=2d-2dep_{\mathrm{lca}(u,v)}$。

令 $pub_d$ 表示深度为 $d$ 的所有点的 $\mathrm{lca}$，此时最远的两个点距离为 $2d-2dep_{pub_d}$，那么当 $K\ge 2d-2dep_{pub_d}$ 时，这层才可以随意排列。

（因为他们的 $\mathrm{lca}$ 为 $pub_d$，所以它们在 $pub_d$ 的 $\ge 2$ 不同子树中均有点，于是当我们离开一个子树到达另一个时，一定会经过最远距离，所以 $K<2d-2dep_{pub_d}$ 的时候时无解的）。

令 $mx=\max_d\{2d-2dep_{pub_d}\}$，那么当 $K<mx$ 时无解。

当 $K\ge mx$ 时，层内可以随意排列，但是对于最后一个点有限制，于是我们算出可以作为最后一个点的数量 $nw_d$，那么这一层的排列方案数就是 $nw_d\cdot (cnt_d-1)!$。

考虑判断一个点能否作为这一层最后一个点，考虑在深度 $d$ 的点 $x$，设 $mn_x$ 表示使得 $x$ 可以作为最后一个点的最小 $K$。

- 如果深度 $d+1$ 没有点，那么 $x$ 在最后一层，显然总是能作为最后一个点，$mn_x=0$。

- 否则 $x$ 作为深度 $d$ 的最后一个点时，需要能接到深度 $d+1$ 的第一个点。

  由于只有 $K\ge mx$ 时答案可能非零，而此时深度 $d+1$ 的所有点在深度 $d+1−\lfloor\frac{K}{2}\rfloor$ 的祖先相同，因此对于任意两个深度为 $d+1$ 的点 $y,z$，有 $dis(x,y)\le K\Leftrightarrow dis(x,z)\le K$。

  所以可以任意选择一个深度 $d+1$ 的代表点 $eid_{d+1}$ 作为判断阈值，当 $K\ge mn_x=dis(x,eid_{d+1})=dep_x+(dep_{x}+1)-2dep_{\mathrm{lca}(x,eid_{d+1})}$ 时 $x$ 可以作为最后一个点。

我们从小到大扫描 $K$，把节点按 $mn$ 从小到大排序，动态维护 $nw_d$ 和当前答案 $Mul$，当加入一个新节点使得 $nw_d$ 从 $t\to t+1$ 时，$Mul=Mul\times \frac{t+1}{t}$，同时记录 $ans_K$ 表示 $f(K)$。

最后 $\mathcal{O}(1)$ 回答询问即可。

时间复杂度 $\mathcal{O}(n\log n+Q)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 5e5 + 10;
const int mod = 1e9 + 7;

int n,q,Mul=1,mx=0;
int fac[MAXN],inv[MAXN];
int fa[MAXN],dep[MAXN],siz[MAXN],son[MAXN],top[MAXN];
int pub[MAXN],cnt[MAXN],eid[MAXN],mn[MAXN],nw[MAXN];
vector<int>G[MAXN];
int id[MAXN],ans[MAXN];

int lca(int u,int v){
	while(top[u]!=top[v]){
		if(dep[fa[top[u]]]<dep[fa[top[v]]]) swap(u,v);
		u=fa[top[u]];
	}
	return (dep[u]<dep[v]?u:v);
}

void dfs1(int u,int fth){
	dep[u]=dep[fth]+1,fa[u]=fth;
	siz[u]=1,son[u]=0;
	for(int v:G[u]){
		if(v==fth) continue;
		dfs1(v,u);
		if(siz[v]>siz[son[u]]) son[u]=v;
		siz[u]+=siz[v];
	}
}
void dfs2(int u,int tp){
	top[u]=tp;
	if(son[u]) dfs2(son[u],tp);
	for(int v:G[u]){
		if(v==fa[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}

bool cmp(int p,int q){
	return mn[p]<mn[q];
}

int main(){
	freopen("tree.in","r",stdin);
	freopen("tree.out","w",stdout);
	int Num;
	scanf("%d",&Num);
	fac[0]=1;
	FL(i,1,MAXN-1) fac[i]=1ll*fac[i-1]*i%mod;
	inv[0]=inv[1]=1;
	FL(i,2,MAXN-1) inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
	while(Num--){
		scanf("%d%d",&n,&q),Mul=1,mx=0;
		FL(i,1,n) G[i].clear(),pub[i]=cnt[i]=eid[i]=nw[i]=0;
		FL(i,1,n-1){
			int u,v;
			scanf("%d%d",&u,&v);
			G[u].push_back(v);
			G[v].push_back(u);
		}
		dfs1(1,0);
		dfs2(1,0);
		FL(i,1,n){
			if(!pub[dep[i]]) pub[dep[i]]=i;
			else pub[dep[i]]=lca(pub[dep[i]],i);
			cnt[dep[i]]++,eid[dep[i]]=i;
		}
		FL(i,1,n){
			if(pub[i]) mx=max(mx,((i-dep[pub[i]])<<1)),Mul=1ll*Mul*fac[cnt[i]-1]%mod;
			mn[i]=((dep[i]<n&&cnt[dep[i]+1])?(dep[i]+(dep[i]+1)-(dep[lca(i,eid[dep[i]+1])]<<1)):0);
		}
		FL(i,1,n) id[i]=i;
		sort(id+1,id+n+1,cmp);
		int j=1;
		FL(i,1,n){
			while(j<=n&&mn[id[j]]<=i)
				Mul=1ll*Mul*inv[nw[dep[id[j]]]]%mod*(nw[dep[id[j]]]+1)%mod,nw[dep[id[j]]]++,j++;
			ans[i]=(i>=mx?Mul:0);
		}
		while(q--){
			int k;
			scanf("%d",&k);
			printf("%d ",ans[k]);
		}
		puts("");
	}
}
```
