# P6157 题解

本题的一个关键性质为：$w_x\bmod w_y$ 最大值为路径上的严格次大权值，其中 $w_x$ 为严格次大，$w_y$ 为严格最大。

证明：

若 $w_x$ 小于严格次大值，则结果必定小于严格次大值。若 $w_x$ 为严格最大值，结果必定小于 $w_y$，而 $w_y$ 此时最大为严格次大值，结果最大为严格次大值 $-1$。

考虑使用树链剖分维护区间严格最大/次大值，对于未选择的点可以用 set 和 map 维护。时间复杂度 $O(q \log n)$。

## Code

```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=2e5+5;
int n,x,y,a[maxn],b[maxn],q,op,id[maxn],fa[maxn],dep[maxn],sz[maxn],son[maxn],top[maxn],cnt;
pair <int,int> f[4*maxn];
vector <int> e[maxn];
set <int> st;
map <int,int> m;
pair <int,int> merge(pair <int,int> a,pair <int,int> b){return {max(a.first,b.first),max({(a.first==b.first ? 0 : min(a.first,b.first)),a.second,b.second})};}
void build(int k,int l,int r){
	if(l==r){
		f[k]={b[l],0};
		return ;
	}int mid=(l+r)/2;
	build(2*k,l,mid);
	build(2*k+1,mid+1,r);
	f[k]=merge(f[2*k],f[2*k+1]);
}pair <int,int> query(int k,int l,int r,int x,int y){
	if(x<=l && r<=y) return f[k];
	else if(l>y || x>r) return {0,0};
	int mid=(l+r)/2;
	return merge(query(2*k,l,mid,x,y),query(2*k+1,mid+1,r,x,y));
}void update(int k,int l,int r,int x,int y){
	if(x==l && x==r){
		f[k]={y,0};
		return ;
	}else if(x<l || x>r) return ;
	int mid=(l+r)/2;
	update(2*k,l,mid,x,y);
	update(2*k+1,mid+1,r,x,y);
	f[k]=merge(f[2*k],f[2*k+1]);
}void dfs1(int now,int pre){
	dep[now]=dep[pre]+1,sz[now]=1,fa[now]=pre;
	for(int i:e[now]){
		if(i==pre) continue;
		dfs1(i,now);
		if(sz[i]>sz[son[now]]) son[now]=i;
		sz[now]+=sz[i];
	}
}void dfs2(int now,int pre,int tp){
	top[now]=tp,id[now]=++cnt;
	if(son[now]) dfs2(son[now],now,tp);
	for(int i:e[now]){
		if(i==pre || i==son[now]) continue;
		dfs2(i,now,i);
	}
}int lca(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=fa[top[x]];
	}if(dep[x]<dep[y]) return x;
	else return y;
}int dis(int x,int y){return dep[x]+dep[y]-2*dep[lca(x,y)]+1;}
void del(int x){
	m[x]--;
	if(!m[x]) st.erase(x);
}void add(int x){
	m[x]++;
	if(m[x]==1) st.insert(x);
}pair <int,int> solve(int x,int y){
	if(dis(x,y)<2 || n-dis(x,y)<2) return {-1,-1};
	pair <int,int> ret={0,0};
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]){
			ret=merge(ret,query(1,1,n,id[top[y]],id[y]));
			y=fa[top[y]];
		}else{
			ret=merge(ret,query(1,1,n,id[top[x]],id[x]));
			x=fa[top[x]];
		}
	}ret=merge(ret,query(1,1,n,min(id[x],id[y]),max(id[x],id[y])));
	if(ret.second==0) return {-1,-1};
	del(ret.first);
	del(ret.second);
	int tmp=(st.size()<2 ? -1 : *(----st.end()));
	add(ret.first);
	add(ret.second);
	return {ret.second,tmp};
}signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n ;
	for(int i=1;i<n;i++) cin >> x >> y ,e[x].push_back(y),e[y].push_back(x);
	dfs1(1,0);
	dfs2(1,0,1);
	for(int i=1;i<=n;i++) cin >> a[i] ,b[id[i]]=a[i],add(a[i]);
	build(1,1,n);
	cin >> q ;
	while(q--){
		cin >> op >> x >> y ;
		if(op==0) del(a[x]),a[x]+=y,add(a[x]),update(1,1,n,id[x],a[x]);
		else{
			auto tmp=solve(x,y);
			if(!~tmp.second) cout << "-1\n" ;
			else cout << tmp.first << " " << tmp.second << "\n" ;
		}
	}return 0;
}
```
