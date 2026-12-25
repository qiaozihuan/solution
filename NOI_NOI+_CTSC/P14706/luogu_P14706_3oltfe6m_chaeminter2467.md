# P14706 [ICPC 2023 Tehran R] Cup of Tea 题解

### Solution

称有咖啡店的城市为补给站，幸福感回满为补给。有引理如下。

> 假设当前在点 $u$，如果需要补给，那么我只会去 $u$ 子树内离 $u$ 最近的补给站**一次**。
>
> 证明：因为每一次补给是直接把幸福感回满，所以去多次补给站后，幸福感仍然是 $k$ 减去当前点与补给站的距离。所以肯定只去一次，自然取最近的。

那么可以进行 dp。设 $f_u$ 表示到达**离 $u$ 最近的补给站**的最小消耗，$d_u$ 为离 $u$ 最近的补给站到 $u$ 的距离，$des_u$ 为 $1$ 到 $u$ 的距离。转移如下。
$$
f_v = \min_{v \in \mathrm{subtree}(u)} (f_u + d_u + des_v - des_u +d_v)
$$
上面的转移应满足 $d_u + des_v - des_u +d_v \le k$。

进行移项得到 $d_u - des_u \le k - d_v -des_v$。此时我们要查询一个类似前缀最大值的东西，也就是用 $f_u + d_u - des_u$ 更新 $\ge d_u - des_u$ 的位置。可以使用树状数组。

但是你这时候发现有撤回操作，因为你要满足 $v$ 在 $u$ 的子树内，也就是 $u$ 是 $v$ 的祖先。只需要我们再更新后缀的时候，记一下我们修改了的区间，撤销的时候再覆盖回去就可以了，实际上还是单 $\log $ 的。

更新答案直接用 $f$ 去更新就可以，实际上就是比转移式子少了一个 $d_v$。

我写的很丑，把所有可能被查询的值都扔进了树状数组，所以会有三倍常数，精细实现可以做到小常数的吧！。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
//#define WooYU
#define pii pair<int,ll>
#define fi first
#define se second
#define mkp make_pair
typedef long long ll;
bool FL0;
const int maxn=3e5+5,maxl=20;
const ll inf=1e16;
int n,k,a[maxn],len;
ll des[maxn],tmp[maxn*3],d[maxn],ans[maxn],f[maxn];
namespace Graph{
	int hd[maxn],cnt=0;
	struct edge{int to,nxt,w;}e[maxn<<1];
	void ade(int from,int to,int w){e[++cnt]={to,hd[from],w};hd[from]=cnt;}
}using namespace Graph;
namespace BIT{
	ll tr[maxn*3],tt;
	pii gb[maxl*maxn];
	#define lb(x) (x&(-x))
	void ini(){for(int i=1;i<=len;i++) tr[i]=inf;}
	void upd(int x,ll va){for(;x<=len;x+=lb(x)) gb[++tt]=mkp(x,tr[x]),tr[x]=min(tr[x],va);}
    //上面是记被修改的区间。
	void win(int o){while(tt>o) tr[gb[tt].fi]=gb[tt].se,tt--;}//撤销回退。
	ll qry(int x){if(!x) return inf;x=min(x,len);ll res=inf;for(;x;x-=lb(x)) res=min(res,tr[x]);return res;}
}using namespace BIT;
int Rk(ll va){if(va<tmp[1]) return 0;return lower_bound(tmp+1,tmp+len+1,va)-tmp;}
void dfs0(int u,int fa){
	d[u]=inf;
	if(a[u]) d[u]=0;
	for(int i=hd[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==fa) continue;
		des[v]=des[u]+e[i].w;
		dfs0(v,u);
		d[u]=min(d[u],d[v]+e[i].w); 
	}
	if(d[u]^inf) tmp[++len]=d[u]-des[u],tmp[++len]=k-d[u]-des[u];
	tmp[++len]=k-des[u];
}
void dfs(int u,int fa){
	ans[u]=f[u]=inf;
	int qwq=tt;
	if(u^1) ans[u]=qry(Rk(k-des[u]))+des[u],(d[u]^inf)&&(f[u]=qry(Rk(k-des[u]-d[u]))+des[u]+d[u]);
	else f[u]=0;
	if(f[u]<inf) upd(Rk(d[u]-des[u]),f[u]+d[u]-des[u]);
	for(int i=hd[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==fa) continue;
		dfs(v,u);
	}
	win(qwq);
}
bool FL1;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=1,u,v,w;i<n;i++){
		cin>>u>>v>>w;
		ade(u,v,w),ade(v,u,w);
	}
	for(int i=1;i<=n;i++) cin>>a[i];
	dfs0(1,0);
	sort(tmp+1,tmp+len+1);len=unique(tmp+1,tmp+len+1)-tmp-1;
	ini();
	dfs(1,0);
	for(int i=2;i<=n;i++) cout<<(ans[i]>=inf?-1:ans[i])<<' ';
	cout<<'\n'; 
	#ifdef WooYU
		cerr<<"\n\nLIMIT\n"<<(clock()*1000./CLOCKS_PER_SEC)<<"ms\n"<<fixed<<setprecision(3)<<((&FL0-&FL1)/1024./1024)<<"MB\n";
	#endif
	return 0;
}
```
