感觉，这个题是不是有点太板了？

再板也不一定打的出来，哦哦哦。

### Solution

显然点 $u$ 的期望可以表示为 $\sum_{v}p(u,v)$，其中 $p(u,v)$ 表示 $u$ 与 $v$ 连通的概率。

考虑树的部分分。显然此时 $p(u,v)=\prod_{(x,y)\in\text{path}(u,v)}w(x,y)$，其中 $w(x,y)$ 是边 $(x,y)$ 激活的概率。

设 $f_u=\sum_{v\in\text{subtree}(u)}p(u,v)$，$g_u=\sum_{v\notin\text{subtree}(u)}p(u,v)$。不难得到转移式：

$$
f_u=1+\sum_{v\in\text{son}(u)}f_v\times w(u,v)\\
g_v=(g_u+f_u-f_v\times w(u,v))\times w(u,v)
$$

考虑正解。由于图是点仙人掌，我们考虑建出广义圆方树并在上面执行类似的 DP。

考虑环上两点 $u,v$ 连通的概率。环上 $u,v$ 之间有两条路径，显然两条路径任意一条连通即可。设两条路径连通的概率分别为 $r,s$，则 $p(u,v)=r+s-r\times s$（减去 $r\times s$ 是因为整个环激活的状态算了两次）。

同样设 $f_u$ 和 $g_u$，分别表示广义圆方树上 $u$ 的子树概率和及子树外概率和。综合树部分的 DP 和环上两点连通概率转移即可，由于转移式较难描述，此处不再展开。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
constexpr int N=6e5+5,mod=998244353;
int n,m,q;
ll qpow(ll a,ll b){
	ll res=1;
	for(;b;b>>=1,a=a*a%mod)
		if(b&1)res=res*a%mod;
	return res;
}
struct edge{
	int y;ll z;
	edge(){y=z=0;}
	edge(int _y,ll _z){y=_y,z=_z;}
};
vector<edge> Gr[N],T[N];
int dfn[N],low[N],dfc,sta[N],top,tot;
ll w[N],iw[N],to[N];
void dfs(int x,int fa){
	dfn[x]=low[x]=++dfc;
	sta[++top]=x;
	iw[x]=qpow(w[x],mod-2);
	for(auto &o:Gr[x])
		if(!dfn[o.y]){
			w[o.y]=w[x]*o.z%mod;
			dfs(o.y,x);
			low[x]=min(low[x],low[o.y]);
			if(low[o.y]>=dfn[x]){
				int u;++tot;
				w[tot]=w[sta[top]]*iw[x]%mod*to[sta[top]]%mod;
				do{
					u=sta[top--];w[u]=w[u]*iw[x]%mod;
					T[tot].emplace_back(u,w[u]);
					T[u].emplace_back(tot,w[u]);
				}while(u!=o.y);
				T[tot].emplace_back(x,1);
				T[x].emplace_back(tot,1);
			}
		}
		else if(o.y!=fa&&dfn[o.y]<low[x]){
			low[x]=dfn[o.y];
			to[x]=o.z;
		}
}
ll f[N],g[N];
void dp1(int x,int fa){
	if(x<=n){
		f[x]=1;
		for(auto &o:T[x])
			if(o.y!=fa){
				dp1(o.y,x);
				f[x]=(f[x]+f[o.y])%mod;
			}
	}
	else{
		for(auto &o:T[x])
			if(o.y!=fa){
				dp1(o.y,x);
				f[x]=(f[x]+(w[o.y]+w[x]*iw[o.y]-w[x]+mod)%mod*f[o.y])%mod;
			}
	}
}
void dp2(int x,int fa){
	if(x<=n){
		for(auto &o:T[x])
			if(o.y!=fa){
				g[o.y]=(g[x]+f[x]-f[o.y]+mod)%mod;
				dp2(o.y,x);
			}
	}
	else{
		ll sum1=0,sum2=0,sum3=0;
		for(auto &o:T[x])
			if(o.y!=fa){
				g[o.y]=(g[o.y]+sum1*w[o.y]+sum2*iw[o.y]+(mod-sum3)*w[x])%mod;
				sum1=(sum1+w[x]*iw[o.y]%mod*f[o.y])%mod;
				sum2=(sum2+w[o.y]*f[o.y])%mod;
				sum3=(sum3+f[o.y])%mod;
			}
		reverse(T[x].begin(),T[x].end());
		sum1=w[x]*g[x]%mod,sum2=g[x],sum3=g[x];
		for(auto &o:T[x])
			if(o.y!=fa){
				g[o.y]=(g[o.y]+sum1*iw[o.y]+sum2*w[o.y]+(mod-sum3)*w[x])%mod;
				sum1=(sum1+w[x]*w[o.y]%mod*f[o.y])%mod;
				sum2=(sum2+iw[o.y]*f[o.y])%mod;
				sum3=(sum3+f[o.y])%mod;
			}
		for(auto &o:T[x])
			if(o.y!=fa)
				dp2(o.y,x);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++){
		int x,y,p,q;ll v;
		cin>>x>>y>>p>>q;v=p*qpow(q,mod-2)%mod;
		Gr[x].emplace_back(y,v);
		Gr[y].emplace_back(x,v);
	}
	w[1]=1,tot=n;
	dfs(1,0);
	for(int i=1;i<=tot;i++)
		iw[i]=qpow(w[i],mod-2);
	dp1(1,0);
	dp2(1,0);
	while(q--){
		int u;
		cin>>u;
		cout<<(f[u]+g[u])%mod<<'\n';
	}
	return 0;
}
```
