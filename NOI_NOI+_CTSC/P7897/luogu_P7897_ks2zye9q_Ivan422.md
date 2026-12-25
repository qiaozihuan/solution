可以列出简单 DP 式子：

$$
f_u=a_u+x+\sum_{v\subseteq son_u} \max(f_v,0)
$$

首先我们可以考虑按照 $x$ 离线下来做。考虑一个点走父亲边的有效转移：本质是 $f_u\ge 0$。那么我们考虑维护**动态图**，如果存在有效转移那么就有边。此时一个点的 dp 值的本质就是子树内所有连通点的 $a_u+x$ 之和。

直接做貌似不是很容易，因为同时存在删与加边。观察这个 dp 值，你发现有边当且仅当 $sz_u\cdot x+su_u\ge 0$（其中都是对于已有连通子树相对计算的 $sz$ 和 $su$，表示连通块大小以及连通块的 $a$ 之和）。转化可知 $x\ge -\frac{su_u}{sz_u}$。所以得出按照 $x$ 从小到大排序，就能保证只有加边，没有删边。

然后对于一次加边，其影响力是向上的树链。使用树状数组维护树上差分即可。每次连边 $u\to fa$，先用并查集维护根，然后 $rt_u\to fa_u$ 的 $sz$ 要进行更新，$su$ 直接同步更新（这个可以使用两个树上差分）。

于是我们就做完了，没有达到 Ynoi 该有的做题体验（？）。

::::success[完整代码]
```cpp
//#define FILE
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define fi first
#define se second
#define il inline
bool stMem; double stT=clock();
const int N=1e6+10;
const ll P=998244353;
il ll qp(ll a,ll b=P-2){
	ll res=1;
	for(;b;b>>=1,a=(a*a)%P) if(b&1) res=(res*a)%P;
	return res;
}
// ---------------------------------------------------- //
struct qry{ int u,x,i; } qs[N];
il bool cmp_by_x(qry x,qry y){ return x.x<y.x; }
ll ans[N];
int n,Q,fat[N]; ll a[N];
int sz[N],id[N],dc;
bool is_connected[N];
vector<int>e[N];
void dfs(int p,int fa){
	sz[p]=1; id[p]=++dc;
	for(auto v:e[p]) if(v^fa){
		dfs(v,p);
		sz[p]+=sz[v];
	}
	return;
}
int fa[N];
int find(int x){ return x==fa[x]?x:fa[x]=find(fa[x]); }
priority_queue<pair<double,int>> q; // -g, for minn sorting.
struct bit{
	int n; ll tr[N], a[N]; // tr: pre d val, a: once contribution.
	il void init(int _n){ n=_n; memset(tr,0,sizeof(tr)); }
	il void upd(int p,ll x){ for(;p<=n;p+=(p&-p)) tr[p]+=x; }
	il ll qry(int p){ ll su=0; for(;p;p-=(p&-p)) su+=tr[p]; return su; }
	il ll qry_son(int p){ return qry(id[p]+sz[p]-1)-qry(id[p])+a[p]; } // effect of son[p].
} tsz, tsu;
// ---------------------------------------------------- //
il void solve(){
	cin>>n>>Q;
	tsz.init(n), tsu.init(n);
	for(int i=1;i<=n;++i) fa[i]=i;
	for(int i=2;i<=n;++i){
		cin>>fat[i];
		e[i].push_back(fat[i]);
		e[fat[i]].push_back(i);
	}
	for(int i=1;i<=n;++i) cin>>a[i], tsz.a[i]=1, tsu.a[i]=a[i];
	for(int i=1;i<=Q;++i) cin>>qs[i].u>>qs[i].x, qs[i].i=i;
	sort(qs+1,qs+Q+1,cmp_by_x);
	dfs(1,0);
	// su[u]=a[u], sz[u]=1, -su[u]/sz[u] = -a[u]
	for(int i=2;i<=n;++i) q.push({--a[i],i}); // i -> fa[i], root
	for(int _qd=1;_qd<=Q;++_qd){
		ll now_u=qs[_qd].u, now_x=qs[_qd].x;
		while(q.size()){
			double now_g=-q.top().fi; int now_root=q.top().se;
			if(now_g>now_x) break; // x can't make effect on minn.
			q.pop(); 
			if(is_connected[now_root]) continue; // useless.
			if(find(now_root)!=now_root) continue; // wait for its root, forbidden reconnect.
			// now_root -> fa[now_root]
			is_connected[now_root]=1;
			if(now_root==1) continue; // havn't contribution.
			int new_root=find(fat[now_root]);
			ll pre_sz=tsz.qry_son(now_root), pre_su=tsu.qry_son(now_root);
			tsz.upd(id[now_root],pre_sz); tsz.upd(id[new_root], -pre_sz);
			tsu.upd(id[now_root],pre_su); tsu.upd(id[new_root], -pre_su);
			fa[now_root]=new_root;
			ll new_sz=tsz.qry_son(new_root), new_su=tsu.qry_son(new_root);
			q.push({--new_su*1.00/new_sz,new_root});
		}
		ll ans_sz=tsz.qry_son(now_u), ans_su=tsu.qry_son(now_u);
		ans[qs[_qd].i]=ans_sz*now_x+ans_su;
	}
	for(int i=1;i<=Q;++i) cout<<ans[i]<<"\n";
	return;
}
// ---------------------------------------------------- //
bool edMem;
int main(){
	#ifdef FILE
		freopen("file.in","r",stdin);
		freopen("file.out","w",stdout);
	#endif
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int T=1; //cin>>T;
	while(T--) solve();
	cerr<<"\n";
	cerr<<"[Info] End Of Running. \n";
	cerr<<"       Time Used   : "<<(clock()-stT)/CLOCKS_PER_SEC*1000.00<<" ms\n";
	cerr<<"       Memory Used : "<<(&stMem-&edMem)/1048576.00<<" Mib\n";
	return 0;
}

```

::::
