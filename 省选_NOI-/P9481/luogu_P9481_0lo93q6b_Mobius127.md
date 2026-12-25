[题传](https://www.luogu.com.cn/problem/P9481)

好简单的 D2T1。

设 $pre_{i}$ 表示 $i$ 到 $1$ 的最短路径，可以简单前缀和处理。

不难发现 $\operatorname{dist}(x, y)=\operatorname{dist}(x, \operatorname{LCA}(x, y))+\operatorname{dist}(\operatorname{LCA}(x, y), y)$ 恒成立，考虑在 $\operatorname{LCA(x, y)}$ 处计算贡献。

$\operatorname{dist}(x, \operatorname{LCA}(x, y))$ 只能通过走“第一类道路”，这部分的和是很好统计的，对于 $\operatorname{dist}(\operatorname{LCA}(x, y), y)$，合法的路径只有可能是向上走若干步后，通过祖先到后代的“第二类道路”再向上走。

即我们要求 $\operatorname{LCA}$ 到子树内所有点的最短路径，因为我们只可能走“第二类道路”一次，因此先枚举所有后代 $v$ 的合法入边 $(anc_{\operatorname{LCA}}, v, w)$，提前用 $pre_{\operatorname{LCA}}-pre_{anc_{\operatorname{LCA}}}+w$ 更新 dijstra 中的 $dis_{v}$，对于子树内的一类边和二类边做 dijstra 即可。

复杂度 $T(m)=2T(\frac{m}{2})+O(m\log m)$，根据主定理总复杂度为 $O(2^{n}n^2)$。

### Code:

```cpp
#include <stdio.h>
#include <algorithm>
#include <string.h>
#include <cctype>
#include <vector>
#include <queue>
#include <bitset>
#define int long long
#define vi vector<int>
#define pb push_back
#define mp make_pair
#define st first
#define nd second
using namespace std;
typedef long long ll;
typedef pair <int, int> Pii;
typedef pair <ll, int> Pli;
const ll INF=2e18;
const int cp=998244353;
inline int mod(int x){x=(x%cp+cp)%cp;if(x>=cp) x-=cp;if(x<0) x+=cp;return x;}
inline void plust(int &x, int y){x=mod(x+y);return ;}
inline void minut(int &x, int y){x=mod(x-y);return ;}
inline int read(){
	char ch=getchar();int x=0, f=1;
	while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
inline void write(int x){
    if(x<0) putchar('-'), x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
inline int ksm(int a, int b=cp-2){
	int ret=1;
	for(; b; b>>=1, a=1ll*a*a%cp)
		if(b&1) ret=1ll*ret*a%cp;
	return ret;
}
const int N=(1<<18)+5;
int n, m, S, lg[N], w[N], ans;bool vis[N], in[N];
ll dis[N], pre[N];
vector <Pii> G[N], T[N];
priority_queue <Pli> Q;
int tag(int x, int dep, bool t, int mat, int cnt){
	int res=0;
	vis[x]=0;in[x]=t;
	if(!t&&dis[x]!=INF) 
		res=mod(dis[x]%cp*cnt%cp+mat);
	else dis[x]=INF;
	if(t&&x!=mat){
		for(auto [y, z]:T[x]) if(lg[y]<lg[mat])
			dis[x]=min(dis[x], pre[mat]-pre[y]+z);
		Q.push({-dis[x], x});
	} 
	if(dep>1) plust(res, mod(tag(x<<1, dep-1, t, mat, cnt)+tag(x<<1|1, dep-1, t, mat, cnt)));
	return res;
}
int dfs(int u, int dep){
	int lz=0, rz=0;
	if(dep>1) lz=dfs(u<<1, dep-1), rz=dfs(u<<1|1, dep-1);
	else return w[u];
	tag(u, dep, 1, u, 0);
	Q.push({dis[u]=0, u});
	ll p=0;
	while(!Q.empty()){
		int x=Q.top().nd;Q.pop();
		if(vis[x]) continue;vis[x]=1;
		if(in[x>>1]&&dis[x]+w[x]<dis[x>>1]) Q.push({-(dis[x>>1]=dis[x]+w[x]), x>>1});
		for(auto [y, z]:G[x]) if(in[y]&&dis[x]+z<dis[y]) Q.push({-(dis[y]=dis[x]+z), y});
	}
	int lp=tag(u<<1, dep-1, 0, rz, (1<<dep-1)), rp=tag(u<<1|1, dep-1, 0, lz, (1<<dep-1));
	plust(ans, (lz+rz+lp+rp)%cp);//printf("%d:%d %d %d %d\n", u, lz, rz, lp, rp);
	return mod((lz+rz)%cp+1ll*w[u]*((1<<dep)-1)%cp);
}
signed main(){
	n=read(), m=read(), S=1<<n;
	for(int i=2; i<S; ++i) w[i]=read(), pre[i]=pre[i>>1]+w[i];
	for(int i=1, u, v, w; i<=m; ++i) 
		u=read(), v=read(), w=read(), G[u].pb({v, w}), T[v].pb({u, w});
	lg[0]=-1;
	for(int i=1; i<S; ++i) sort(G[i].begin(), G[i].end()), lg[i]=lg[i>>1]+1;
	dfs(1, n);
	printf("%lld\n", ans);
	return 0;
}
```
