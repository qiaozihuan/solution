### 题意

·给定有颜色无根树，问是否存在对称轴。

不难注意到，重心一定在对称轴上。

考虑有两个重心的情况，实际上是重心落在边的中点上。

要么是对称轴劈开了重心之间的边，要么是一条过两重心树链。

一棵重心的情况是，一条过重心的树链。

不难哈希求出一棵子树是否存在根链对称轴（用异或实现两两配对）。

那么两棵重心的情况等价于，劈成两棵树，两棵树同构或者都存在根链对称轴。

一棵重心的情况是，存在根链对称轴或两个儿子的根链对称轴拼起来。

代码简单讨论即可，时空均线性。

:::info[code]

```cpp
#include <bits/stdc++.h>
#define lc(x) (x<<1)
#define rc(x) (x<<1|1)
#define fi first
#define se second 
#define all(x) x.begin(),x.end()
#define lb(x) (x&-x)
using namespace std;
using ll=long long;
using pii=pair<int,int>;
using ull=unsigned long long;
using uint=unsigned int;
template<typename T> void chkmin(T &x,T y){ if(y<x) x=y; }
template<typename T> void chkmax(T &x,T y){ if(x<y) x=y; }
typedef vector<ll> poly;
const int N=1e4+5,mod=1e9+7;
int kse,n,g[N],siz[N],p[2];
ll f[N],xf[N]; char s[N];
vector<int>e[N];
ll shift(ll x){ return (x*x+x*13+91)%mod; }
void dfs0(int u,int fa){
	int mxp=0; siz[u]=1;
	for(int v:e[u]) if(v^fa)
		dfs0(v,u),siz[u]+=siz[v],chkmax(mxp,siz[v]);
	if(max(mxp,n-siz[u])<=n/2) p[!!p[0]]=u;
}
void dfs1(int u,int fa){
	f[u]=s[u]-'A'+1,xf[u]=g[u]=0;
	for(int v:e[u]) if(v^fa){
		dfs1(v,u),xf[u]^=f[v];
		(f[u]+=shift(f[v]))%=mod;
	}
	if(!xf[u]) return void(g[u]=1);
	for(int v:e[u]) if(v^fa)
		if(f[v]==xf[u]&&g[v]){
			g[u]=1; break;
		}
}
void Meguru(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		scanf("%s",s+i);
	for(int i=1,u,v;i<n;i++)
		scanf("%d%d",&u,&v),
		e[u].emplace_back(v),
		e[v].emplace_back(u);
	dfs0(1,p[0]=p[1]=0); int flag=0;
	if(p[1]) dfs1(p[0],p[1]),dfs1(p[1],p[0]),flag=(g[p[0]]&&g[p[1]])||f[p[0]]==f[p[1]];
	else{
		dfs1(p[0],0),flag=g[p[0]];
		if(!flag){
			map<ll,int>mp;
			for(int u:e[p[0]]) if(g[u]){
				if(mp.find(xf[p[0]]^f[u])!=mp.end())
					{ flag=1; break; } mp[f[u]]=1;
			}
		}
	}
	if(flag) printf("Case #%d: SYMMETRIC\n",++kse);
	else printf("Case #%d: NOT SYMMETRIC\n",++kse);
	for(int i=1;i<=n;i++) e[i].clear();
}
int main(){
	int T=1; scanf("%d",&T);
	while(T--) Meguru();
	return 0;
}
```
:::
