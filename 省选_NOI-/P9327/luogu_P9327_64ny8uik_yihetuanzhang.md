想出我这个做法的有福了。

先不考虑重边，我们发现题目让你求可以被删去的边的 $c_i$ 的和最大值。

但是这非常不优美，如果可以经一定转化变成所有删去的边互不影响的就好了。注意到不满足上述条件的图为存在边权为 $0$ 的图。简要证明如下。
::::info[证明]
考虑用如下方法切割图
![](https://cdn.luogu.com.cn/upload/image_hosting/zxkoo869.png)
在一般情况下，图满足上述条件，若此时存在绿边（边权为0），且边权 $w_1=w_2$，则这 2 边互斥，即这两条边不能同时选择。其余情况均为正常松弛操作。
::::
我们怎么处理这些边呢，把所有可以通过边权为 0 的边相互抵达的点缩起来，代价为联通所用 $c$ 的最小和，这不就是最小生成树吗！最后要删除的边相互独立，删去不影响最短路的即可。

记两点 $i,j$ 的最短路为 $dis_{i,j}$。则边 $(u,v,w)$ 不影响全局最短路的充要条件为 $\exists p \neq u,v,dis_{u,v}=dis_{u,p}+dis_{p,v}$，这个结论是显然的，因为删去后直接走 $u \rightarrow p \rightarrow v$ 的路径即可。

::::success[参考代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
int n,m;
pair<int,int> MLE[2005][2005],MLE1[2005][2005];
int bl[2005];
struct WZOI{
	int u,v,w;
};
bool operator<(WZOI x,WZOI y){
	return x.w<y.w;
}
vector<WZOI> p;
void dfs(int u,int x){
	for(int i=1;i<=n;i++){
		if(MLE[u][i].first)continue;
		p.push_back({u,i,MLE[u][i].second});
		if(bl[i])continue;
		bl[i]=x;
		dfs(i,x);
	}
}
int fa[2005];
int gf(int u){
	return fa[u]==u?fa[u]:fa[u]=gf(fa[u]);
}
vector<pair<int,int> > a[2005];
int dis[2005][2005];
struct ZJOI{
	int u,w;
};
bool operator<(ZJOI x,ZJOI y){
	return x.w>y.w;
}
priority_queue<ZJOI> q;
bool vis[2005];
void dij(int x){
	memset(dis[x],127,sizeof(dis[x]));
	memset(vis,0,sizeof(vis));
	dis[x][x]=0;
	q.push({x,0});
	while(!q.empty()){
		int u=q.top().u;q.pop();
		if(vis[u])continue;
		vis[u]=1;
		for(auto [v,w]:a[u]){
			if(dis[x][v]>dis[x][u]+w){
				dis[x][v]=dis[x][u]+w;
				q.push({v,dis[x][v]});
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){fa[i]=i;
		for(int j=1;j<=n;j++){
			MLE[i][j]=MLE1[i][j]={INT_MAX,INT_MAX};
		}
	}
	while(m--){
		int u,v,l,c;
		cin>>u>>v>>l>>c;
		MLE[u][v]=min(MLE[u][v],make_pair(l,c));
		MLE[v][u]=min(MLE[v][u],make_pair(l,c));
	}
	int cnt=0;
	long long ans=0;
	for(int i=1;i<=n;i++){
		if(bl[i])continue;
		bl[i]=++cnt;
		dfs(i,cnt);
		sort(p.begin(),p.end());
		for(int i=0;i<p.size();i++){
			if(gf(p[i].u)!=gf(p[i].v)){
				fa[gf(p[i].u)]=gf(p[i].v);
				ans+=p[i].w;
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			MLE1[bl[i]][bl[j]]=min(MLE[i][j],MLE1[bl[i]][bl[j]]);
		}
	}
	for(int i=1;i<=cnt;i++){
		for(int j=i+1;j<=cnt;j++){
			if(MLE1[i][j].first!=INT_MAX){
				a[i].push_back({j,MLE1[i][j].first});
				a[j].push_back({i,MLE1[i][j].first});
				ans+=MLE1[i][j].second;
			}
		}
	}
	for(int i=1;i<=n;i++)dij(i);
	for(int i=1;i<=cnt;i++){
		for(int j=i+1;j<=cnt;j++){
			if(MLE1[i][j].first!=INT_MAX){
				if(MLE1[i][j].first>dis[i][j]){
					ans-=MLE1[i][j].second;
					continue;
				}
				for(int k=1;k<=n;k++){
					if(k==i||k==j)continue;
					if(dis[i][j]==dis[i][k]+dis[k][j]){
						ans-=MLE1[i][j].second;
						break;
					}
				}
			}
		}
	}
	cout<<ans;
	return 0;
}
::::
时间复杂度 $\Theta(n^2\times\log n +n \times m)$。
