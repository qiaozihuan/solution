首先有一结论：存在满足条件的光线，当且仅当不存在由元件相连的连接 $AC$ 和 $BD$ 的“墙”。

将元件和 $AC,BD$ 看成点，相交的关系看成边，那么不存在“墙”就是 $AC,BD$ 对应的点在建出的图上不连通。

将每一个元件 $i$ 拆成两个点 $i_1,i_2$ 表示入点和出点。$i_1\to i_2$ 边权为 $1$，表示割掉这条边（取走元件）有 $1$ 的代价。

对于一对相交的元件 $i,j$，$i_2\to j_1,j_2\to i_1$，边权为 $\infty$。

$AC$ 向所有与它相交的 $i_1$ 连边，所有与 $BD$ 相交的 $i_2$ 向它连边，边权为 $\infty$。

图的最小割就是答案，根据最大流最小割定理转为最大流解决。

---

考虑怎么判断两个元件是否相交，实际上这部分有不用计算几何的方法。

分类考虑每种情况：

- 圆与圆相交

判断圆心之间的距离是否 $\le$ 半径之和，为避免精度误差可以将两边平方再比较。

- 矩形与矩形相交

判断它们在 $x,y$ 轴上的投影是否分别相交。

:::info[正确性？]
矩形等价于满足 $l_x\le x\le r_x,l_y\le y\le r_y$ 的所有点 $(x,y)$。

它们存在交集等价于这一个不等式组有解：

$$
\begin{cases}
l_{1,x}\le x\le r_{1,x}\\
l_{1,y}\le y\le r_{1,y}\\
l_{2,x}\le x\le r_{2,x}\\
l_{2,y}\le y\le r_{2,y}
\end{cases}
$$

注意到 $x,y$ 相互独立，可以拆开成两个方程组形如

$$
\begin{cases}
l_{1,x}\le x\le r_{1,x}\\
l_{2,x}\le x\le r_{2,x}
\end{cases}
$$

存在解等价于 $[l_{1,x},r_{1,x}]$ 和 $[l_{2,x},r_{2,x}]$ 有交。而这两个区间就是矩形在 $x$ 轴上的投影。
:::

- 圆与矩形相交

判断矩形中离圆最近的点的距离是否 $\le$ 半径，可以用和上文同样的方法避免精度误差。

:::info[怎么求矩形中离圆最近的点？]

离圆最近 $\lrArr$ 离圆心最近。

矩形等价于满足 $l_x\le x\le r_x,l_y\le y\le r_y$ 的所有点 $(x,y)$。

可以按 $x,y$ 轴分别考虑。转化为求一维区间 $[l,r]$ 中离点 $k$ 最近的点，是 $\min(\max(k,l),r)$。
:::

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
constexpr int N=305;
int n,m1,m2,X,Y,S,T,idx;
namespace Network{
	constexpr int N=605;
	struct edge{int x,w,id;};
	vector<edge>s[N];
	vector<edge>::iterator cur[N];
	int n,S,T,maxflow,gap[N],dep[N];
	void add(int u,int v,int w){
		n=max({n,u,v});
		int id1=s[u].size();
		int id2=s[v].size();
		s[u].push_back({v,w,id2});
		s[v].push_back({u,0,id1});
	}
	void bfs(){
		queue<int>q;q.emplace(T);
		memset(gap,0,sizeof gap);
		memset(dep,-1,sizeof dep);
		for(gap[dep[T]=0]=1;!q.empty();){
			int x=q.front();q.pop();
			for(auto p:s[x]) if(!~dep[p.x])
				q.push(p.x),gap[dep[p.x]=dep[x]+1]++;
		}
	}
	int dfs(int x,int flow){
		if(x==T) return
			maxflow+=flow,flow;int res=0;
		for(auto &it=cur[x];it!=s[x].end();it++){
			auto &p=*it;if(p.w&&dep[p.x]+1==dep[x]){
				int t=dfs(p.x,min(flow-res,p.w));
				p.w-=t,s[p.x][p.id].w+=t,res+=t;
				if(res==flow) return res;
			}
		}gap[dep[x]]--,gap[++dep[x]]++;
		if(!gap[dep[x]-1]) dep[S]=n;
		return res;
	}
	int ISAP(int st,int ed){
		for(S=st,T=ed,maxflow=0,bfs();dep[S]<n;dfs(S,INT_MAX))
			for(int i=1;i<=n;i++) cur[i]=s[i].begin();return maxflow;
	}
}using Network::add;
struct Circle{
	int x,y,r,id1,id2;
	void read(){
		add(id1=++idx,id2=++idx,1);
		scanf("%d%d%d",&x,&y,&r);
	}
}a[N];
struct Rectangle{
	int xl,yl,xr,yr,id1,id2;
	void read(){
		add(id1=++idx,id2=++idx,1);
		scanf("%d%d%d%d",&xl,&yl,&xr,&yr);
	}
}b[N];
ll sqr(int x){return (ll)x*x;}
int lim(int x,int mn,int mx){return min(max(x,mn),mx);}
ll dis(int x,int y,int p,int q){return sqr(x-p)+sqr(y-q);}
void Add(auto x,auto y){add(x.id2,y.id1,1),add(y.id2,x.id1,1);}
int check1(Circle x,Circle y){return dis(x.x,x.y,y.x,y.y)<=sqr(x.r+y.r);}
int check2(Rectangle x,Rectangle y){return x.xl<=y.xr&&y.xl<=x.xr&&x.yl<=y.yr&&y.yl<=x.yr;}
int check3(Circle x,Rectangle y){return dis(x.x,x.y,lim(x.x,y.xl,y.xr),lim(x.y,y.yl,y.yr))<=sqr(x.r);}
int main(){
	scanf("%d%d%d",&X,&Y,&n),S=++idx,T=++idx;
	for(int i=1,op;i<=n;i++) scanf("%d",&op),op^2?a[++m1].read():b[++m2].read();
	for(int i=1;i<=m1;i++){if(a[i].y<=a[i].r) add(S,a[i].id1,1);if(Y-a[i].y<=a[i].r) add(a[i].id2,T,1);}
	for(int i=1;i<=m2;i++){if(b[i].yl<=0) add(S,b[i].id1,1);if(b[i].yr>=Y) add(b[i].id2,T,1);}
	for(int i=1;i<=m1;i++) for(int j=i+1;j<=m1;j++) if(check1(a[i],a[j])) Add(a[i],a[j]);
	for(int i=1;i<=m2;i++) for(int j=i+1;j<=m2;j++) if(check2(b[i],b[j])) Add(b[i],b[j]);
	for(int i=1;i<=m1;i++) for(int j=1;j<=m2;j++) if(check3(a[i],b[j])) Add(a[i],b[j]);
	printf("%d",Network::ISAP(S,T));
	return 0;
}
```
