### [P14706 [ICPC 2023 Tehran R] Cup of Tea](https://www.luogu.com.cn/problem/P14706)

qwqqwq。

#### solution

设 $f_u$ 为走到 $u$ 点的答案。直接转移还要记一维当前幸福感，寄。

注意到，当 $a_u=1$，幸福感一定是 $k$。所以只考虑从 $a_p=1$ 的点 $p$ 转移过来，这显然是可以覆盖所有情况的。

对于一个可能的转移点 $p$，转移式为：

$f_p+\operatorname{dis}(p,v) \xrightarrow{\operatorname{dis}(p,v)\le k} f_v$。

感受一下，对于一个点 $v$，可能会从哪些 $a_p=1$ 的点走来。形如，在从根到 $v$ 的过程中，走到 $v$ 的某一个祖先 $u$，拐进 $u$ 的一个子树，走到 $u$ 某一个 $a_p=1$ 的后代 $p$ 上，然后拐回来。

> Lemma1：对于一个 $u$，这个 $p$ 一定是 $u$ 的后代中离 $u$ 最近且满足 $a_p=1$ 的点。显然这样会使得答案最优。
>
> Lemma2：对于一个 $u$，“拐进子树”这个过程只会发生至多一次。多走一次并不能使得你在 $p$ 点的幸福感更高（只能是 $k$）。

:::info[举个例子]
（$a_{p_0}=a_{p_1}=1$，$p_0,p_1$ 分别是 $u_0,u_1$ 子树内离它们最近的关键点）：

![](https://cdn.luogu.com.cn/upload/image_hosting/ecv56vd5.png)

对于这个 $v$ 来说，只有可能从 $p_0$ 或 $p_1$ 转移而来。
:::

转移合法的条件：

$$
\begin{align*}
&\operatorname{dis}(p,v)\le k \\
\iff &dep_p+dep_v-2dep_u\le k \\
\iff &dep_p-2dep_u\le k-dep_v \\
\end{align*}
$$

所以只需要在 $u$ 插入 $p$ 的贡献，在 $v$ 处查询。一个单点更新，查询前缀最小状物。

注意到需要保证 $u$ 是 $v$ 的祖先，容易想到的是主席树。但是其实删除一个子树的贡献只需要撤销，所以用一个栈维护修改了哪些点，撤销的时候把值直接赋回去，树状数组就可以做了。

对于每个 $u$，遍历一次求出 $p$ 是简单的。不赘述。

### code

写了树状数组。有少量细节。

- 一次修改可能波及到的 BIT 节点是 $O(\log)$ 的，所以栈要开 $O(n\log n)$。不然会 WA on #8。。

- 因为查询的是 $\le$，所以 `lower_bound` 是错的。可以 `upper_bound-1`。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
bool LIZ_;
typedef pair<int,ll> pil;
#define fi first
#define se second
#define mkp make_pair
const int maxn=300005,inf=1e9+1121,maxl=23;
const ll lnf=1e18+58623,lnf_=-lnf,yys=(ll)maxn*inf;
inline void chkx(ll &x,ll y){x=max(x,y);}
inline void chkn(ll &x,ll y){x=min(x,y);}
int n,k;
struct Edge{int to,nxt,w;}edg[maxn<<1];
int hd[maxn],tt;
inline void adde(int u,int v,int w){edg[++tt]={v,hd[u],w},hd[u]=tt;}
bool kcs[maxn];
ll dep[maxn];
int o[maxn];
ll b[maxn];int len;
void dfs0(int u,int fa,ll dis){
	dep[u]=dis,o[u]=(kcs[u]?u:0);
	for(int e=hd[u],v;e;e=edg[e].nxt){
		v=edg[e].to;if(v==fa) continue;
		dfs0(v,u,dis+edg[e].w),(dep[o[v]]<dep[o[u]])&&(o[u]=o[v]);
	}if(o[u]) b[++len]=dep[o[u]]-2ll*dep[u];
}
namespace BIT{
	int L;
	ll tr[maxn];
	pil stk[maxn*30];int tp;
	void Binit(){
		tp=0;
		memset(tr,0x3f,sizeof(tr));
	}
	inline void upda(int i,const ll &val){
		for(;i<=L;i+=i&-i)
			stk[++tp]=mkp(i,tr[i]),chkn(tr[i],val);
	}
	inline ll qry(int i){if(i<=0) return lnf;ll res=lnf;for(;i;i&=i-1) chkn(res,tr[i]);return res;}
	inline void del(const int &lim){for(;tp>lim;tp--) tr[stk[tp].fi]=stk[tp].se;}
}using namespace BIT;
ll ans[maxn];
inline int id(const ll &val){return upper_bound(b+1,b+1+len,val)-b-1;}
inline void upd(const int &u){
	if(!u||ans[u]<=yys) return;
	ans[u]=min(lnf,qry(id((ll)k-dep[u]))+dep[u]);
}
void dfs(int u,int fa){
	upd(u),upd(o[u]);
	const int mky=tp;
	if(o[u]&&ans[o[u]]<=yys) upda(id(dep[o[u]]-2ll*dep[u]),ans[o[u]]+dep[o[u]]-2ll*dep[u]);
	for(int e=hd[u],v;e;e=edg[e].nxt){
		v=edg[e].to;if(v==fa) continue;
		dfs(v,u);
	}
	del(mky);
}
void Solve(){
	cin>>n>>k;
	for(int i=1,u,v,w;i<n;i++) cin>>u>>v>>w,adde(u,v,w),adde(v,u,w);
	for(int i=1;i<=n;i++) cin>>kcs[i];
	dep[0]=lnf,dfs0(1,0,0);
	sort(b+1,b+1+len),len=unique(b+1,b+1+len)-(b+1),L=len;
	memset(ans,0x3f,sizeof(ans));
	Binit(),ans[1]=0;
	dfs(1,0);
	for(int i=2;i<=n;i++)
		cout<<(ans[i]>=yys?-1:ans[i])<<' ';
}
bool JUUN_;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	Solve();
	#ifdef Jiuun_Sheh
		cerr<<"\n\nLIMIT\n"<<(clock()*1000./CLOCKS_PER_SEC)<<"ms\n"<<fixed<<setprecision(3)<<((&LIZ_-&JUUN_)/1024./1024)<<"MB\n";
	#endif
	return 0;
}
```
