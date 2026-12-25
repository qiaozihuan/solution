双倍经验 [P5236 【模板】静态仙人掌](https://www.luogu.com.cn/problem/P5236)。

建出圆方树，因为此题特殊性，一个点双对应一个简单环（或单独的一条边）。于是圆方树中每个方点代表一个环，连向的圆点就是这个环里的点。

首先考虑怎么求任意环内任意两点的最短路。因为是环，所以最短路只有两个方向可以走。预处理出环内从某一个点开始朝某一个方向走的路径上的边权前缀和 $s_i$，并记录某个点是第几个被经过的，这样差分一下就能查询一个方向的路径长度；另一个方向的路径长度就是环上所有边权和减去该方向路径长。两者取 $\min$ 即可。

那么环之间怎么办？

因为圆方树保留了割点信息，那么 $u \to v$ 的路径上的必经点信息不变，即在树上 $u\to v$ 要经过的所有圆点，在原图中同样必经。因此设 $u\to v$ 在树上经过的圆点是 $u \to x_1 \to x_2 \to \dots \to x_l \to v$，那么 $u\to v$ 的最短路可以从这些圆点被分割开，也即 $\text{minpath}(u,v)=\text{minpath}(u,x_1)+\text{minpath}(x_1,x_2)+\dots+\text{minpath}(x_l,v)$。而树上路径一定是圆方点交错，故每组 $\text{minpath}(x_i,x_{i+1})$ 都在同一个环内（或者单独一条边相接）。这样就把问题转化为了快速求出路径上的一些环内点对最短路之和。

因为是树，我们给圆方树定一个根，把 $(u,v)$ 拆成 $(u,\text{lca}),(\text{lca},v)$。配合节点的深度，我们只需要求出从树上某个圆点跳到 $x$ 级祖先的最短路。

这是好做的。我们可以预处理每个圆点 $u\to fa_{fa_u}$ 的最短路（注意这里叠了两层 $fa$，因为 $fa_u$ 是方点），这可以用环内最短路做。然后套上倍增即可实现 $O(\log n)$ 求出到任意圆点祖先的最短路。

如果 $\text{lca}$ 是圆点，那么皆大欢喜，做完了；如果是方点，意味着还要在 $\text{lca}$ 所代表的那个环中走一步。这个时候只能拆成 $(u \to \dots \to son_u\to \text{lca} \to son_v \to \dots v)$，那么 $son_u,son_v$ 一定是圆点，可以配合深度信息通过树上 $k$ 级祖先求出；然后计算 $(u,son_u)$ 和 $(v,son_v)$ 的答案，加上 $\text{lca}$ 环内的 $son_u\to son_v$ 的最短路即可。

代码仅供参考，写的比较丑。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
#define f(i,a,b) for(ll i=a;i<=b;i++)
#define wt int tt=d;while(tt--)
#define py puts("Yes")
#define pn puts("No")
#define fe(i,e) for(int i=0;i<e.size();i++)
#define vi vector<ll>
inline ll rd() {
	ll x=0,f=1;
	char c=getchar();
	while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
	while(isdigit(c))x=x*10+c-'0',c=getchar();
	return x*f;
}
namespace binom{
	const ll Lim=300010,mod=998244353;
	ll jc[Lim],inv[Lim],inc[Lim];
	void pre(){
		jc[0]=jc[1]=inc[0]=inc[1]=inv[0]=inv[1]=1;
		f(i,2,Lim-1)jc[i]=jc[i-1]*i%mod,inv[i]=(mod-mod/i)*inv[mod%i]%mod,
		inc[i]=inc[i-1]*inv[i]%mod;
	}ll C(ll n,ll m){if(n<0||m<0||n<m)return 0;return jc[n]*inc[m]%mod*inc[n-m]%mod;}
}
// using namespace binom;
ll dx[4]={0,1,0,-1};
ll dy[4]={1,0,-1,0};
#define d rd()
#define pb push_back
ll qp(ll a,ll b,ll p){
	ll ans=1;while(b){
		if(b&1)ans=ans*a%p;
		a=a*a%p;b>>=1;
	}return ans;
}ll n,m;

vector<array<ll,2>> e[20010];
ll dfn[20010],low[20010],tim;
ll st[20010],tp,dcc;
bool in[20010];
ll deg[20010];
ll sum[20010];
vector<ll>E[20010],val[20010];
unordered_map<ll,ll>id[20010];
void dfs(ll u){
	dfn[u]=low[u]=++tim;
	st[++tp]=u;in[u]=1;
	for(auto t:e[u]){ll v=t[0];
		if(!dfn[v]){
			dfs(v);if(dfn[u]==low[v]){
				dcc++;E[dcc].pb(u);E[u].pb(dcc);ll now;
				while(1){
					now=st[tp--];in[now]=0;
					E[dcc].pb(now);E[now].pb(dcc);
                    if(now==v)break;
				}
			}low[u]=min(low[u],low[v]);
		}else if(in[v])low[u]=min(low[u],dfn[v]);
	}
}
bool is[20010];
void lp(ll x){
    for(auto v:E[x])is[v]=1;
    ll u=E[x][0];id[u][x]=0;is[u]=0;
    val[x].resize(E[x].size()+1);ll o=0;
    while(1){
        bool fl=0;
        ll sp=-1;
        for(auto t:e[u]){
            ll v=t[0],w=t[1];
            if(v==E[x][0])sp=w;
            if(!is[v])continue;fl=1;
            id[v][x]=++o;val[x][o]=val[x][o-1]+w;
            is[v]=0;u=v;break;
        }if(!fl){
            sum[x]=val[x][o]+sp;
            break;
        }
    }
}
ll dis(ll u,ll v,ll o){
    ll x=id[u][o],y=id[v][o];
    if(x>y)swap(x,y);
    return min(val[o][y]-val[o][x],sum[o]-(val[o][y]-val[o][x]));
}
ll f[20010][15];
ll ds[20010][25];
ll de[20010];
void dfs2(ll u,ll fa){
    f[u][0]=fa;de[u]=de[fa]+1;
    for(int i=1;i<=14;i++)f[u][i]=f[f[u][i-1]][i-1];
    if(u!=1&&u<=n){
        ds[u][1]=dis(u,f[u][1],f[u][0]);
        f(i,2,14)ds[u][i]=ds[u][i-1]+ds[f[u][i-1]][i-1];
    }
    for(auto v:E[u]){
        if(v==fa)continue;
        dfs2(v,u);
    }
}ll lca(ll u,ll v){
    if(de[u]<de[v])swap(u,v);
    for(int i=14;i>=0;i--)if(de[f[u][i]]>=de[v])u=f[u][i];
    if(u==v)return u;    
    for(int i=14;i>=0;i--)if(f[u][i]!=f[v][i])u=f[u][i],v=f[v][i];
    return f[u][0];
}ll getd(ll u,ll dep){ll res=0;
    for(int i=14;i>=1;i--)if(dep>=(1<<i)){
        dep-=(1<<i);res+=ds[u][i];u=f[u][i];
    }return res;
}ll getn(ll u,ll dep){
    for(int i=14;i>=0;i--)if(dep>=(1<<i)){
        dep-=(1<<i);u=f[u][i];
    }return u;
}
int main(){
	n=d,m=d;ll q=d;
    f(i,1,m){
		ll u=d,v=d,w=d;
        if(u!=v)deg[u]++,deg[v]++;
		e[u].pb({v,w}),e[v].pb({u,w});
	}dcc=n;
    f(i,1,n)if(!dfn[i])tp=0,dfs(i);
    f(i,n+1,dcc){lp(i);
        // for(auto v:E[i])cout<<v<<" ";cout<<endl;
        // for(auto v:E[i])cout<<id[v][i]<<" ";cout<<endl;
        // for(auto v:E[i])cout<<val[i][id[v][i]]<<" ";cout<<endl;
        // cout<<sum[i]<<endl;
        // for(auto u:E[i])for(auto v:E[i])cout<<u<<" "<<v<<" "<<dis(u,v,i)<<endl;
    }dfs2(1,0);
    // f(i,1,n)cout<<ds[i][1]<<" ";cout<<endl;
    while(q--){
        ll u=d,v=d;ll L=lca(u,v);
        if(L<=n)cout<<getd(u,de[u]-de[L])+getd(v,de[v]-de[L])<<endl;
        else{
            ll res=getd(u,de[u]-de[L]-1)+getd(v,de[v]-de[L]-1);
            u=getn(u,de[u]-de[L]-1);v=getn(v,de[v]-de[L]-1);
            cout<<res+dis(u,v,L)<<endl;
        }
    }
	return 0;
}
```
