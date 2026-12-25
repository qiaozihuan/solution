写一个 2log 的简单做法。不知道能不能优化到单 log。

显然是一个树上组合优化问题，考虑树 dp。

设 $f_{u,i}$ 表示在 $u$ 的子树中的餐厅最多的还可以往外走多少步，注意这里的 $i \in [-n, n]$。

然后考虑把相对下标转为绝对下标，给 $f_{u,i}$ 的 $i$ 维度加上 $n-dep_u+1$。

在 $j < dep_u+dep_v-k$ 时，有转移 $f'_{u, \max(j,k)} \leftarrow f_{u,j}+f_{v,k}$

这样就可以发现 $f_u$ 中有用的值只有 $sz_u$ 个，启发式合并转移即可。

这样的话，代码挺好理解的，也比较好写吧。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;
#define REP(i,l,r) for(int i=(l);i<=(r);++i)
#define PER(i,r,l) for(int i=(r);i>=(l);--i)

namespace Main {
	#define I inline
	const int N=3e5+5;
	const int M=N<<2;
	int n,m;
	vector<int>G[N];
	struct node {
		int lson,rson; ll mx,tag;
	} t[N<<6];
	int tot;
	int ba=0;
	pair<pair<ll,ll>,int> q[M];
	
	tuple<ll,ll,ll> a[M];
	int cur;
	#define ls t[u].lson
	#define rs t[u].rson
	I void pushup(int u){t[u].mx=max(t[ls].mx,t[rs].mx);}
	I void mktag(int u,ll k){if(u)t[u].mx+=k,t[u].tag+=k;}
	I void pushdown(int u){
		if(t[u].tag){
			mktag(ls,t[u].tag),mktag(rs,t[u].tag);
			t[u].tag=0;
		}
	}
	ll ask(int u,int l,int r,int x,int y) {
		if(x>y||!u)return 0;
		if(x<=l&&r<=y) return t[u].mx;
		ll mid=(l+r)>>1,res=0; pushdown(u);
		if(x<=mid)res=max(res,ask(ls,l,mid,x,y));
		if(y>mid) res=max(res,ask(rs,mid+1,r,x,y));
		return res;
	}
	void set(int &rt,int l,int r,int x,ll k){
		if(!rt)rt=++tot;
		int u=rt;
		while(l!=r) {
			pushdown(u); 
			t[u].mx=max(t[u].mx,k); 
			int mid=(l+r)>>1;
			if(x<=mid && !ls) ls=++tot;
			if(x>mid && !rs) rs=++tot;
			(x<=mid?(u=ls,r=mid):(u=rs,l=mid+1));
		}
		t[u].mx=max(t[u].mx,k);
	}
	void change(int &u,int l,int r,int x,int y,ll k){
		if(!u)u=++tot;
		if(!u || x>y)return;
		if(x<=l&&r<=y) return mktag(u,k);
		int mid=(l+r)>>1; pushdown(u);
		if(x<=mid) change(ls,l,mid,x,y,k);
		if(y>mid) change(rs,mid+1,r,x,y,k);
		pushup(u);
	}
	void print(int u,int l,int r){
		if(!u)return;
		if(l==r) return q[++ba]={{t[u].mx,0},l}, void();
		int mid=(l+r)>>1; pushdown(u);
		print(ls,l,mid),print(rs,mid+1,r);
	}
	#undef ls
	#undef rs
	vector<int> d[N],g[N];
	int sz[N];
	int R,dep[N];
	int rt[N];
	multiset<ll>qwq;
	void dfs(int u,int prt) {
		dep[u]=dep[prt]-1;
		set(rt[u],0,R,0,0); 
		for(int i=0;i<(int)d[u].size();i++) {
			set(rt[u],0,R,d[u][i]+n+dep[u],g[u][i]);
		}
		sz[u]=1+d[u].size();
		for(int &v: G[u]) {
			if(v==prt) continue;
			dfs(v,u);
			if(sz[u]<sz[v])swap(sz[u],sz[v]),swap(rt[u],rt[v]);
			int Z=2*n+dep[u]+dep[v];
			ba=0;print(rt[v],0,R);
			cur=0;
			REP(i,1,ba) {
				int k=q[i].second; ll w=q[i].first.first;
				q[i].first.second=ask(rt[u],0,R,0,min(k,Z-k)) + w;
				if(k<=min(R,Z-k)) {
					a[++cur]={k,1,w},a[++cur]={min(R,Z-k)+1,0,w};
				}
			}
			sort(a+1,a+1+cur);
			qwq.clear();
			a[cur+1]={R+1,0,0};
			REP(i,1,cur) {
				if(get<1>(a[i])==1)qwq.emplace(get<2>(a[i]));
				else qwq.erase(qwq.find(get<2>(a[i])));
				if(qwq.size()) {
					change(rt[u],0,R,get<0>(a[i]),get<0>(a[i+1])-1,*qwq.rbegin());
				}
			}
			REP(i,1,ba) set(rt[u],0,R,q[i].second,q[i].first.second);
			sz[u]+=sz[v];
		}
	}
	int main() {
		std::ios::sync_with_stdio(false);
		std::cin.tie(nullptr);
		cin>>n>>m;
		REP(i,1,n-1) {
			int u,v;cin>>u>>v;G[u].push_back(v),G[v].push_back(u);
		}
		R=3*n;
		REP(i,1,m) {
			int x;cin>>x;int v1,v2;cin>>v1>>v2;
			d[x].push_back(v1),g[x].push_back(v2);
		}
		dep[0]=n+1; 
		dfs(1,0);
		cout<<t[rt[1]].mx<<'\n';
		return 0;
	}
} 

int main() {
	freopen("delicacy.in", "r", stdin);
	freopen("delicacy.out", "w", stdout);
	Main::main();
	return 0;
} 
```
