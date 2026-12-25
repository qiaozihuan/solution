对于每个结点，特殊处理其父亲，用 trie 维护其所有儿子的权值的异或和，在 trie 上做单点修改，并利用懒标记做全局加 $1$ 即可。

---

用 trie 维护一些数的异或和是简单的，只需要对于 trie 上的每个结点 $u$ 维护下列信息：

- 该结点到其父亲结点之间的边被经过的次数 $w_u$；
- 以该结点为根的子树内的数的异或和 $x_u$。

直接转移即可。

---

在 trie 上做全局加 $1$ 也是简单的，只需要从低位到高位维护，每次交换当前结点的左右儿子，并对交换后 $0$ 侧的儿子继续递归即可。

注意这样做只在该结点维护的 trie 中做了加 $1$ 操作，需要给父亲结点的权值加 $1$，并给当前结点的懒标记加 $1$。记得在父亲结点的父亲结点的 trie 中对父亲结点的权值进行单点修改。

```cpp
#include <bits/stdc++.h>

#define ll long long
#define ull unsigned long long
#define i128 __int128
#define endl '\n'
#define pb push_back
#define pii pair<int,int>
#define fi first
#define se second
#define vei vector<int>
#define pq priority_queue
#define yes puts("yes")
#define no puts("no")
#define Yes puts("Yes")
#define No puts("No")
#define YES puts("YES")
#define NO puts("NO")
#define In(x) freopen(x".in","r",stdin)
#define Out(x) freopen(x".out","w",stdout)
#define File(x) (In(x),Out(x))
using namespace std;
const int N=6e5,L=20;
int n,m,tot,fa[N],a[N];
int nxt[N*22][2],tag[N],w[N*22],x[N*22];
vei ve[N];
void dfs(int u,int f){
	fa[u]=f;
	for(auto v:ve[u]){
		if(v==f) continue;
		dfs(v,u);
	}
}
void maintain(int u){
	w[u]=x[u]=0;
	if(nxt[u][0]){
		w[u]+=w[nxt[u][0]];
		x[u]^=x[nxt[u][0]]<<1;
	}
	if(nxt[u][1]){
		w[u]+=w[nxt[u][1]];
		x[u]^=(x[nxt[u][1]]<<1)|(w[nxt[u][1]]&1);
	}
}
void insert(int &u,int x,int dp){
	if(!u) u=++tot;
	if(dp==L) w[u]++;
	else insert(nxt[u][x&1],x>>1,dp+1),maintain(u);
}
void erase(int u,int x,int dp){
	if(dp==L) w[u]--;
	else erase(nxt[u][x&1],x>>1,dp+1),maintain(u);
}
void add(int u){
	if(u==0) return;
	swap(nxt[u][0],nxt[u][1]);
	add(nxt[u][0]);
	maintain(u);
}
int get(int u){
	if(fa[u]) return a[u]+tag[fa[u]];
	else return a[u];
}
void solve(){
	cin>>n>>m;
	tot=n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		ve[u].pb(v);
		ve[v].pb(u);
	}
	dfs(1,0);
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int u=2;u<=n;u++) insert(fa[u],get(u),0);
	for(int i=1;i<=m;i++){
		int op,u;
		cin>>op>>u;
		if(op==1){
			add(u);
			if(fa[fa[u]]) erase(fa[fa[u]],get(fa[u]),0);
			if(fa[u]) a[fa[u]]++;
			tag[u]++;
			if(fa[fa[u]]) insert(fa[fa[u]],get(fa[u]),0);
		}
		else if(op==2){
			int v;
			cin>>v;
			if(fa[u]) erase(fa[u],get(u),0);
			a[u]-=v;
			if(fa[u]) insert(fa[u],get(u),0);
		}
		else{
			if(fa[u]) cout<<(get(fa[u])^x[u])<<endl;
			else cout<<x[u]<<endl;
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	signed T=1;
//	cin>>T;
	while(T--) solve();
	return 0;
}
```
