什么叫难点为注意到海洋也是连通的？？？

首先肯定要考虑网格图性质，但是直接观察只能发现度数不超过 $4$，并且连通性也用不上，所以肯定不能直接转一般图。

陆地是连通的看起来就没啥用，考虑海洋连通意味着什么，简单思考发现海洋连通意味着没有**陆地不组成封闭图形**，于是你发现这玩意路径看起来比较唯一，没有大分叉，只有一点点区别。

再套用经典 trick 将行的贡献和列的贡献分开，容易发现把行或者列连续的陆地段缩起来之后就变成树了，此时容易计算贡献。

时间复杂度 $O(n\log n+q\log n)$，瓶颈为 LCA。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=1010,M=1000010; 
char s[N][N];
basic_string<int>g[M];
int n,m;
int id[N][N],fa[M][21],dep[M];
map<int,int>mp[M];
void add(int x,int y){
	if(mp[x].find(y)==mp[x].end()){
		mp[x][y]=mp[y][x]=1;
		g[x].push_back(y);
		g[y].push_back(x);
	}
}
int lca(int u,int v){
	if(dep[u]<dep[v])swap(u,v);
	for(int i=20;i>=0;i--)if(dep[fa[u][i]]>=dep[v])u=fa[u][i];
	if(u==v)return u;
	for(int i=20;i>=0;i--)if(fa[u][i]!=fa[v][i])u=fa[u][i],v=fa[v][i];
	return fa[u][0];
}
int getdis(int u,int v){
	return dep[u]+dep[v]-2*dep[lca(u,v)];
}
void dfs(int u,int f){
	fa[u][0]=f;dep[u]=dep[f]+1;
	for(int i=1;i<=20;i++)fa[u][i]=fa[fa[u][i-1]][i-1];
	for(auto v:g[u]){
		if(v==f)continue;
		dfs(v,u);
	}
}
int ans[M],a[M],b[M],c[M],d[M];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>s[i]+1;
	for(int i=1;i<=m;i++)cin>>a[i]>>b[i]>>c[i]>>d[i];
	int cnt=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(s[i][j]=='.')continue;
			int k=j;
			cnt++;
			while(s[i][k]=='#'&&k<=n){
				if(i&&s[i-1][k]=='#')
					add(cnt,id[i-1][k]);
				id[i][k]=cnt;
				k++;
			}
			j=k-1;
		}
	}
	dfs(1,0);
	for(int i=1;i<=m;i++)ans[i]+=getdis(id[a[i]][b[i]],id[c[i]][d[i]]);
	for(int i=1;i<=cnt;i++){
		g[i].clear();
		dep[i]=0;
		for(int j=0;j<=20;j++)fa[i][j]=0;
		mp[i].clear();
	}
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)id[i][j]=0;
	cnt=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(s[j][i]=='.')continue;
			int k=j;
			cnt++;
			while(s[k][i]=='#'&&k<=n){
				if(i&&s[k][i-1]=='#')
					add(cnt,id[k][i-1]);
				id[k][i]=cnt;
				k++;
			}
			j=k-1;
		}
	}
	dfs(1,0);
	for(int i=1;i<=m;i++)ans[i]+=getdis(id[a[i]][b[i]],id[c[i]][d[i]]);
	for(int i=1;i<=m;i++)cout<<ans[i]<<'\n';
    return 0;
}
```
