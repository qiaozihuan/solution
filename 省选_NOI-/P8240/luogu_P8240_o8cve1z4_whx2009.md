## 本题思路：
这道题我们需要找到一条偷铀的路线，使得在不被守卫发现的情况下可以运的最多。

首先我们可以跑一遍最短路的方式求出每一个点到任意一个守卫的最短距离。这是非常简单的，可以先把有守卫的位置的距离赋值成零，以他们为出发点跑一遍 dijkstra，就可以了。

然后我们发现能运的铀是距离去减一，那么我们就可以把边权改成连接的两个点到任意守卫最短的距离中最短的一个减一，然后以从大到小跑  Kruskal 重构树，求的值就是起点与终点的 lca 的值。
## 本题代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct ff{int x,k;};
vector<ff>s[100005];vector<int>v[200005];
int dis[200005],vis[100005];
priority_queue<pair<int,int> >q;
struct f1{int l,r,k;}a[200005];
bool cmp(f1 x,f1 y){return x.k>y.k;}
int dep[200005],f[200005][30];
int fa[200005];int find(int x){if(fa[x]==x) return x;return fa[x]=find(fa[x]);}
void dfs(int p,int fa){
	f[p][0]=fa;for(int i=1;i<=20;i++) f[p][i]=f[f[p][i-1]][i-1];
	dep[p]=dep[fa]+1;
	for(int i=0;i<v[p].size();i++){int y=v[p][i];dfs(y,p);}
}
int lca(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	for(int i=20;i>=0;i--){if(dep[f[x][i]]>=dep[y]) x=f[x][i];}
	if(x==y) return x;
	for(int i=20;i>=0;i--){if(f[x][i]!=f[y][i]) x=f[x][i],y=f[y][i];}
	return f[x][0];
}
signed main(){
	int n,m;cin>>n>>m;
	for(int i=1;i<=n;i++) dis[i]=1e18;
	for(int i=1;i<=m;i++){
		int x,y,k;cin>>x>>y>>k;a[i].l=x,a[i].r=y;
		s[x].push_back(ff{y,k});
		s[y].push_back(ff{x,k});
	}
	int k;cin>>k;
	for(int i=1;i<=k;i++){int x;cin>>x;dis[x]=0;q.push(make_pair(0,x));}
	while(q.size()){
		int p=q.top().second;q.pop();
		if(vis[p]) continue;vis[p]=1;
		for(int i=0;i<s[p].size();i++){
			int x=s[p][i].x,k=s[p][i].k;
			if(dis[x]>dis[p]+k){
				dis[x]=dis[p]+k;
				q.push(make_pair(-dis[x],x));
			}
		}
	}
	for(int i=1;i<=n;i++) s[i].clear(),dis[i]--,fa[i]=i;
	for(int i=1;i<=m;i++){a[i].k=min(dis[a[i].l],dis[a[i].r]);}
	sort(a+1,a+1+m,cmp);
	int cnt=n;
	for(int i=1;i<=m;i++){
		int u=find(a[i].l),vv=find(a[i].r);
		if(u!=vv){
			cnt++;fa[u]=fa[vv]=cnt;
			v[cnt].push_back(u);fa[cnt]=cnt;
			v[cnt].push_back(vv);
			dis[cnt]=a[i].k;
		}
	}
	dfs(find(1),0);
	int q;cin>>q;
	while(q--){
		int l,r;cin>>l>>r;int sum=dis[lca(l,r)];
		cout<<max(0ll,sum)<<'\n';
	}
	return 0;
}
```
