# Solution

真没素质，出题人能不能似一似啊。

结论：问题可以等价于所有点海拔为 $0/1$ 的情形。

现证明把海拔设为 $0/1$ 满足条件。这是因为，假设存在一个 $0/1$ 的解，我们可以给每个点定义一个 $\epsilon_u > 0$，任意小且互不相同。如果这个点原始海拔为 $0$，我们设为 $\epsilon_u$；如果这个点原始海拔为 $1$，我们设为 $1 - \epsilon_u$。这样对人的劳累程度总和的改变是 $O(n^2f \epsilon)$ 的，$f$ 是每条边的流量的量级。当 $\epsilon$ 足够小，它会小于 $\dfrac{1}{2}$，四舍五入之后相当于没有改变。

再证明所有点不是 $0$ 就是 $1$。

这是因为，假设有 $>1$ 的，我们把全部砍成 $1$，肯定不劣；

如果有在 $(0,1)$ 中的，注意到固定其他点，改变这个点，总的劳累程度将会是关于这个点高度的一次函数，那么最值必定在两个端点：$0$ 和 $1$ 的时候取到。

然后显然发现为 $0$ 和 $1$ 的部分必然组成两个连通块，于是又变成了最小割问题。

我发现，我不会，有向平面图的，最小割 /fad

其实就是对偶图加上双向边。你画几个图看一看，我从一个格子跑到另一个格子，两个方向分别是割哪一条边即可。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=500+10,MAXV=MAXN*MAXN;
int n,tot,s,t,id[MAXN][MAXN],vis[MAXV],dis[MAXV];
vector<pair<int,int>> G[MAXV];
struct Node {int u,dis;};
bool operator <(Node A,Node B) {return A.dis>B.dis;}
void add_edge(int u,int v,int w) {return G[u].push_back({v,w}),void();}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) ffor(j,1,n) id[i][j]=++tot;
	s=0,t=++tot;
	ffor(i,1,n+1) id[0][i]=t;
	ffor(i,0,n) id[i][n+1]=t;
	ffor(i,1,n+1) ffor(j,1,n) {
		int v; cin>>v;
		add_edge(id[i][j],id[i-1][j],v);	
	}
	ffor(i,1,n) ffor(j,1,n+1) {
		int v; cin>>v;
		add_edge(id[i][j-1],id[i][j],v);	
	}
	ffor(i,1,n+1) ffor(j,1,n) {
		int v; cin>>v;
		add_edge(id[i-1][j],id[i][j],v);	
	}
	ffor(i,1,n) ffor(j,1,n+1) {
		int v; cin>>v;
		add_edge(id[i][j],id[i][j-1],v);	
	}
	priority_queue<Node> q;
	memset(dis,0x3f,sizeof(dis));
	dis[s]=0,q.push({s,0});
	while(!q.empty()) {
		int u=q.top().u; q.pop();
		if(vis[u]) continue ;
		vis[u]=1;
		for(auto pr:G[u]) {
			int v=pr.first,w=pr.second;
			if(dis[u]+w<dis[v]) dis[v]=dis[u]+w,q.push({v,dis[v]});
		}
	}
	cout<<dis[t];
	return 0;
}
```
