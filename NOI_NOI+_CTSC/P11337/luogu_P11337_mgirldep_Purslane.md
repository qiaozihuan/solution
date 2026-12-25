# Solution

感觉还是有点难想啊……下文定义距离为两点之间简单路径上的颜色数。

考虑所有距离为 $1$ 的点对 $(u,v)$，发现它们的颜色必须相同，且这样的 $(u,v)$ 形成了一个完全图。他们之间的地位也是完全等价的（因为实际上我们只需要考虑缩点之后的联通块之间的颜色和边关系）所以认为任意两点之间的距离 $\ge 2$。

再考虑两点之间距离 $=2$ 的点对构成的形态。首先，所有树边必定距离等于 $2$；如果两点之间路径的颜色是两种颜色互相交替，其距离也等于 $2$。对于后者，点对 $(u,v)$ 会形成一个完全图——实际上将 $(u,v)$ 连边会得到很多完全图，通过共用一个顶点连接在一起。

注意到我们还是只关注完全图之间的位置关系（因为一条路径，进出完全图一次，如果进出所用的点不一样，那么一定走过了这个完全图对应的两种颜色）——因此我们可以对这样的 $(u,v)$ 随便建立一棵 DFS 树，就是最终的形态。

然后在这棵树上构造（树的形态确定后，问题会大为简化）

随便拉一个 BFS 序，每次可以找到一个点在**已确定的节点中有无同色点**，没有则赋一个新的颜色。

如果有解，这样做一定能找出来。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3000+10;
int op,tot,col[MAXN],n,cnt[MAXN][MAXN],fa[MAXN],vis[MAXN];
vector<int> G[MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
int get_col(int u,int f,int anc) {
	for(auto v:G[u]) if(v!=f&&vis[v]) {
		if(cnt[anc][v]==cnt[fa[anc]][v]) return col[v];
		int ans=get_col(v,u,anc);
		if(ans!=-1) return ans;
	}
	return -1;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>op>>n;
	ffor(i,1,n) ffor(j,1,n) cin>>cnt[i][j];
	ffor(i,1,n) fa[i]=i;
	vector<pair<int,pair<int,int>>> e;
	ffor(i,1,n) ffor(j,i+1,n) e.push_back({cnt[i][j],{i,j}});
	sort(e.begin(),e.end());
	for(auto pr:e) {
		int w=pr.first,u=pr.second.first,v=pr.second.second;
		if(find(u)==find(v)) continue ;
		G[u].push_back(v),G[v].push_back(u),fa[find(v)]=find(u);	
	}
	queue<int> q;
	q.push(1);
	ffor(i,1,n) {
		int u=q.front();
		q.pop();
		col[u]=get_col(u,0,u),vis[u]=1;
		if(col[u]==-1) col[u]=++tot;
		for(auto v:G[u]) if(!vis[v]) fa[v]=u,q.push(v);
	}
	ffor(i,1,n) cout<<col[i]<<' ';
	cout<<'\n';
	ffor(i,1,n) for(auto v:G[i]) if(v>i) cout<<i<<' '<<v<<'\n';
	return 0;
}
```
