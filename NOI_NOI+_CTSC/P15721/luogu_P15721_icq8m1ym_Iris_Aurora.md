> 给定一棵 $n$ 个节点的树，每个节点有权值 $p_i$，$p_1\sim p_n$ 是 $1\sim n$ 的排列，
>
> 你可以进行一次操作如下：
>
> 选择两个权值 $x,y$，满足 $|x-y|=1$，且当前 $\exist (u,v)$ 满足 $p_u=x\land p_v=y$，则将所有权值为 $x$ 的节点权值修改为 $y$。
>
> 我们称一个权值方案是合法的当且仅当存在一个长度为 $n-1$ 的操作序列，使得操作结束后，树上所有节点的权值都相等。
>
> $1\le n\le 300$。

只能说太神秘我居然场上能过 T1。

就是你会发现这棵树一定能够从一条边被割开，变成两个连通块，

并且有分界点 $k$，使得一个连通块是 $1\sim k$，合并到 $k$，另一个连通块是 $k+1\sim n$，合并到 $k+1$。

我们枚举这条边。

然后就相当于你要求连通块中以每个节点为根的合法拓扑序数量，合法拓扑序的公式是：
$$
\frac{n!}{\prod siz_u}
$$
然后你做一下换根 dp 就能求出在一个连通块内，以每个点为根的合法拓扑序数量的和。

然后剩下一些需要去重的方案，也就是对于一条长链连接两个连通块的情况，断掉链上任意一条边的操作方案都是合法的。

换句话说，这种染色方案在多种操作方案中合法，但是我们只希望计算一次，所以我们减去。

```c++
/*
g++ -std=c++14 A.cpp -o A
*/
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 3e3 + 10;
const int mod = 998244353;

int n;
ll ans=0; 
int siz[MAXN];
ll fac[MAXN],inv[MAXN];
vector<int>G[MAXN];
vector<int>Val[MAXN];
vector<int>V;

int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=1ll*res*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return res;
}

void dfs1(int u,int fth,int id){
	siz[u]=1;
	V.push_back(u);
	for(int v:G[u]){
		if(v==fth||v==id) continue;
		dfs1(v,u,id);
		siz[u]+=siz[v];
	}
}
int K,sum=0;
void dfs2(int u,int fth,int id,int nw){
	sum=(sum+nw)%mod;
	for(int v:G[u]){
		if(v==fth||v==id) continue;
		dfs2(v,u,id,1ll*nw*siz[v]%mod*inv[K-siz[v]]%mod);
	}
}
int Calc(int u,int id){
	V.clear();
	dfs1(u,0,id);
	K=(int)V.size();
	int nw=1;
	for(auto i:V) nw=1ll*nw*siz[i]%mod;
	sum=0,dfs2(u,0,id,qpow(nw,mod-2));
	return 1ll*fac[K]*sum%mod;
}

int Get_val(int v,int u){
	for(int i=0;i<(int)G[u].size();i++)
		if(G[u][i]==v) return Val[u][i];
	assert(0);
}

int main(){
	freopen("color.in","r",stdin);
	freopen("color.out","w",stdout);
	scanf("%d",&n);
	if(n==1) puts("1"),exit(0);
	fac[0]=1;
	FL(i,1,n) fac[i]=1ll*fac[i-1]*i%mod;
	inv[0]=inv[1]=1;
	FL(i,2,n)
		inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
	FL(i,1,n-1){
		int u,v;
		scanf("%d%d",&u,&v);
		G[u].push_back(v);
		G[v].push_back(u);
	}
	FL(u,1,n)
		for(int v:G[u])
			Val[u].push_back(Calc(v,u));
	FL(u,1,n)
		for(int v:G[u])
			if(u<v)
				ans=(ans+1ll*Get_val(v,u)*Get_val(u,v)%mod)%mod;
	FL(u,1,n){
		if(G[u].size()==2){
			int v1=G[u][0],v2=G[u][1];
			ans=(ans-1ll*Get_val(v1,u)*Get_val(v2,u)%mod+mod)%mod;			
		}
	}
	printf("%lld\n",2ll*ans%mod);
}
```
