## 题解

设 $l=\operatorname{lca}(x,y)$。

树上一条路径显然可以拆成两端，一段从 $x$ 到 $l$ 和 $l$ 到 $y$（还要再减去一次 $l$ 的贡献，但这很简单）。

先考虑 $x$ 到 $l$ 这段的贡献。

看到式子里 $a_i$ 加的数不同不好处理，现在把 $a_i$ 统一变成 $a_i+n-dep_i$ 这样每次操作只要一条链减去一个数就行了。

考虑怎么算答案。

先二进制拆位。假设现在考虑到第 $j$ 个位置。对这位置有贡献的 $a_i$ 取值一定在 $ \operatorname{mod} 2^j$ 的一个或两个区间里。可以用树状数组维护。

然后就没啥了。把这条链做一个树上差分，在 $fa_l$ 和 $x$ 做标记，离线下来统一处理。

$l$ 到 $y$ 的计算方式差不多，只不过是把 $a_i$ 变成 $a_i+dep_i$。

总时间复杂度 $O(n\log^2n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
//#define int long long
void init();void Solve();
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	int T=1;init();
//	cin>>T;
	while(T--) Solve();
	return 0;
}
void init(){
}
int n,Q,X[200005],Y[200005],a[200005];
int son[200005],siz[200005],dep[200005],top[200005],dfn[200005],rnk[200005],fa[200005],tot;
vector<int> q[200005];
void dfs1(int u,int f){
	siz[u]=1;
	dep[u]=dep[f]+1;
	fa[u]=f;
	for(int v:q[u]){
		if(v==f) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(!son[u]||siz[son[u]]<siz[v]) son[u]=v;
	}
}
void dfs2(int u,int f,int to){
	dep[u]=dep[f]+1;
	dfn[u]=++tot;
	rnk[tot]=u;
	top[u]=to;
	if(son[u]) dfs2(son[u],u,to);
	for(int v:q[u]){
		if(v==f||v==son[u]) continue;
		dfs2(v,u,v);
	}
}
int lca(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]>dep[top[v]]) u=fa[top[u]];
		else v=fa[top[v]];
	}
	return dep[v]>dep[u]?u:v;
}
struct Question{
	int add,id;
}s1[200005<<2],s2[200005<<2];
vector<int> q1[200005],q2[200005];
int ans[200005];
struct TREE{
	int n,t[600005];
	void add(int x,int y){
		for(;x<=n;x+=x&-x) t[x]+=y;
	}
	int query(int x){
		int res=0;
		for(;x;x-=x&-x) res+=t[x];
		return res;
	}
	int query(int l,int r){
		return query(r)-query(l-1);
	}
}T1[20],T2[20];
void solve(int u,int f){
	for(int j=1;j<=19;j++) T1[j].add((a[u]+n-dep[u])%(1<<j)+1,1);
	for(int j=1;j<=19;j++) T2[j].add((a[u]+dep[u])%(1<<j)+1,1);
	for(int x:q1[u]){
		for(int j=1;j<=19;j++){
			int l,r,t=s1[x].add%(1<<j);
			if(t<(1<<(j-1))){
				l=(1<<(j-1))+t;
				r=(1<<j)-1;
				l++;r++;
				ans[s1[x].id]^=(T1[j].query(l,r)%2)*(1<<(j-1));
				if(t){
					l=0;
					r=t-1;
					l++;r++;
					ans[s1[x].id]^=(T1[j].query(l,r)%2)*(1<<(j-1)); 
				}
			}
			else{
				l=t-(1<<(j-1));
				r=t-1;
				l++;r++;
				ans[s1[x].id]^=(T1[j].query(l,r)%2)*(1<<(j-1)); 
			}
		}
	}
	for(int x:q2[u]){
		for(int j=1;j<=19;j++){
			int l,r,t=(s2[x].add%(1<<j)+(1<<j))%(1<<j);
			if(t<(1<<(j-1))){
				l=(1<<(j-1))+t;
				r=(1<<j)-1;
				l++;r++;
				ans[s2[x].id]^=(T2[j].query(l,r)%2)*(1<<(j-1)); 
				if(t){
					l=0;
					r=t-1;
					l++;r++;
					ans[s2[x].id]^=(T2[j].query(l,r)%2)*(1<<(j-1)); 
				}
			}
			else{
				l=t-(1<<(j-1));
				r=t-1;
				l++;r++;
				ans[s2[x].id]^=(T2[j].query(l,r)%2)*(1<<(j-1)); 
			}
		}
	}
	for(int v:q[u]){
		if(v==f) continue;
		solve(v,u);
	}
	for(int j=1;j<=19;j++) T1[j].add((a[u]+n-dep[u])%(1<<j)+1,-1);
	for(int j=1;j<=19;j++) T2[j].add((a[u]+dep[u])%(1<<j)+1,-1);
}
void Solve(){
	cin>>n>>Q;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		q[u].push_back(v);
		q[v].push_back(u);
	}
	dfs1(1,0);
	dfs2(1,0,1);
	for(int i=1;i<=Q;i++){
		cin>>X[i]>>Y[i];
		int z=lca(X[i],Y[i]);
		s1[i]={(n-dep[X[i]]),i};
		q1[X[i]].push_back(i);
		q1[fa[z]].push_back(i);
		int len=dep[X[i]]+dep[Y[i]]-dep[z]-dep[z];
		ans[i]^=(a[z]+dep[X[i]]-dep[z]);
		s2[i]={(dep[Y[i]]-len),i};
		q2[Y[i]].push_back(i);
		q2[fa[z]].push_back(i);
	}
	for(int j=1;j<=19;j++) T1[j].n=T2[j].n=(1<<j);
	solve(1,0);
	for(int i=1;i<=Q;i++) cout<<ans[i]<<endl;
}
```
