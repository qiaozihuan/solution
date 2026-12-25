很平凡的一道题啊！

假设忽略旅客在路上走的时候的贡献，我们发现我们可以把旅客所在的城市当作颜色，然后操作基本上带来的就是颜色加，区间涂色，单点求值，这个和 [CF1683E](https://www.luogu.com.cn/problem/solution/CF1638E) 是完全一致的，直接用树状数组 + ODT 维护一下即可。

然后加上走路的贡献也是容易的。在推区间的时候用随便什么方法求一下距离顺便减去就好了。

::::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;using ll=long long;using ull=unsigned long long;using uint=unsigned int;mt19937_64 rnd(time(0));
#define lowbit(x) ((x)&-(x))

template<int N> struct fenwick_tree{
	ll a[N];
	fenwick_tree(){
		memset(a,0,sizeof(a));
	}
	void add(int l,int r,ll k){
		for(l=l;l<N;l+=lowbit(l)) a[l]+=k;
		for(r++;r<N;r+=lowbit(r)) a[r]-=k;
	}
	ll operator[] (int x) const{
		ll res=0;
		for(;x;x-=lowbit(x)) res+=a[x];
		return res;
	}
};

constexpr int N=3e5+9,inf=0x3f3f3f3f;
int n,m,qq,a[N];
int pa[N],sz[N],hf[N],de[N];
int mxd,disc[N],top[N];
ll tag[N]; //for cities
map<int,tuple<int,int,ll>> tr={{-inf,{inf,0,0}}}; //[l,[r,c,k]]
basic_string<int> adj[N];
fenwick_tree<N> ftr;

void dfs1(int u){
	sz[u]=1;
	for(auto v:adj[u]){
		if(v==pa[u]) continue;
		de[v]=de[u]+1,pa[v]=u;
		dfs1(v);
		sz[u]+=sz[v];
		if(sz[v]>sz[hf[u]]) hf[u]=v;
	}
}

void dfs2(int u){
	disc[u]=++mxd;
	if(!top[u]) top[u]=u;
	if(hf[u]){
		top[hf[u]]=top[u];
		dfs2(hf[u]);
	}
	for(auto v:adj[u]){
		if(v==pa[u]||v==hf[u]) continue;
		dfs2(v);
	}
}

inline int lca(int u,int v){
	for(;top[u]!=top[v];u=pa[top[u]]) de[top[u]]<de[top[v]]?swap(u,v):void();
	return de[u]<de[v]?u:v;
}

inline int dis(int u,int v){
	return de[u]+de[v]-2*de[lca(u,v)];
}

void split(int x){
	auto it=prev(tr.upper_bound(x));
	if(it->first==x) return;
	tr[x]=it->second,get<0>(it->second)=x-1;
}

void assign(int l,int r,int v){
	split(l),split(r+1);
	for(auto it=tr.find(l);it->first<=r;it=tr.erase(it)){ //assign the tourists from city u to city v
		auto [q,u,k]=it->second;
		ftr.add(it->first,q,tag[u]-k-dis(u,v));
	}
	tr[l]={r,v,tag[v]};
}

ll getval(int x){
	split(x),split(x+1);
	auto& [r,u,k]=tr.find(x)->second;
	ftr.add(x,r,tag[u]-k);
	k=tag[u];
	return ftr[x];
}

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>qq;
	for(int i=1;i<=m;i++) cin>>a[i];
	for(int i=1,u,v;i<=n-1;i++){
		cin>>u>>v;
		adj[u]+=v,adj[v]+=u;
	}
	dfs1(1),dfs2(1);
	for(int i=1;i<=m+1;i++) split(i);
	for(int i=1;i<=m;i++) tr[i]={i,a[i],0};
	for(int i=1,x,y,z;i<=qq;i++){
		char opt;
		cin>>opt>>x;
		switch(opt){
			case 't':{
				cin>>y>>z;
				assign(x,y,z);
				break;
			}
			case 'e':{
				cin>>y;
				tag[x]+=y;
				break;
			}
			case 'q':{
				cout<<getval(x)<<'\n';
				break;
			}
		}
	}
	return 0;
}
```

::::

假设 $m,q$ 同阶，时间复杂度 $O(m\log m)$，空间复杂度 $O(n+m)$。
