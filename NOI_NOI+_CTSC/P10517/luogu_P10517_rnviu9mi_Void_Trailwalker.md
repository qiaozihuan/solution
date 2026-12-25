首先你发现删点就像一个圆方树的样子，所以你现把圆方树建出来。  
然后你发现条件等价于在树上这个节点的两个不同子树都有至少一个 $a_i=1$ 的节点。  
进一步推到发现不满足条件的点集就是包含所有 $a_i=1$ 的点的最小联通块。  
然后就变成了 P3320，回到本题，将点权放到边权上，然后特判最顶端的节点即可。  
然后你就做完了。  
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
int low[N] , dfn[N<<1] , idx , s[N] , tp , sc;
int n , m , q;
vector<int> vec[N] , tr[N<<1];
void tarjan(int u , int fa){
	low[u] = dfn[u] = ++idx , s[++tp] = u;
	int child = 0;
	for(int v:vec[u]){
		if(v==fa)continue;
		if(!dfn[v]){
			child++;
			tarjan(v,u) , low[u] = min(low[u],low[v]);
			if(low[v]>=dfn[u]){
				sc++;
				do{
                    tr[n+sc].push_back(s[tp]) , tr[s[tp]].push_back(n+sc);
				}while(s[tp--]!=v);
                tr[n+sc].push_back(u) , tr[u].push_back(n+sc);
			}
		}else low[u] = min(low[u],dfn[v]);
	}
    if(child==0&&fa==0){
        sc++;
        tr[n+sc].push_back(u) , tr[u].push_back(n+sc);
    }
}
int anc[N<<1][20] , dep[N<<1] , dis[N<<1] , rnk[N<<1];
void dfs(int u , int fa){
	dis[u] = dis[fa] + (u <= n) , dep[u] = dep[fa] + 1;
	if(fa==0)dis[u] = 0;
	dfn[u] = ++idx , rnk[idx] = u;
	anc[u][0] = fa;
	for(int i=1;i<20;i++)anc[u][i] = anc[anc[u][i-1]][i-1];
	for(int v:tr[u]){
		if(v==fa)continue;
		dfs(v,u);
	}
}
int lca(int x , int y){
	if(dep[x]>dep[y])swap(x,y);
	int tmp = dep[y] - dep[x];
	for(int j=0;tmp;j++,tmp>>=1){
		if(tmp&1)y = anc[y][j];
	}
	if(y==x)return x;
	int j;
	for(j=19;j>=0&&y!=x;j--){
		if(anc[x][j]!=anc[y][j]){
			x = anc[x][j] , y = anc[y][j];
		}
	}
	return anc[x][0];
}
int dist(int u , int v){
	if(u==0||v==0)return 0;
	int l = lca(u,v);
	return dis[u] + dis[v] - dis[l] * 2;
}
bool vis[N<<1];
set<int> st;
set<int>::iterator it;
int ans;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m >> q;
	for(int i=1;i<=m;i++){
		int u , v;cin >> u >> v;
		vec[u].push_back(v) , vec[v].push_back(u);
	}
	tarjan(1,0);
	memset(dfn,0,sizeof(dfn)) , idx = 0;
	dfs(1,0);
	while(q--){
		int x;cin >> x;
		x = dfn[x];
		if(!vis[rnk[x]])st.insert(x);
		int y = rnk[(it=st.lower_bound(x))==st.begin()?*--st.end():*--it];
		int z = rnk[(it=st.upper_bound(x))==st.end()?*st.begin():*it];
		if(vis[rnk[x]])st.erase(x);
		x = rnk[x];
		int d = dist(x,y) + dist(x,z) - dist(y,z);
		if(!vis[x])vis[x] = 1 , ans += d;
		else vis[x] = 0 , ans -= d;
		if(st.empty())cout << n << "\n";
		else cout << n - (ans / 2 + (lca(rnk[*st.begin()],rnk[*st.rbegin()]) <= n)) << "\n";
	}
    return 0;
}
```
