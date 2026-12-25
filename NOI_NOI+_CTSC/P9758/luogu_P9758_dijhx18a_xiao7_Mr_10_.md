一个无脑做法，有点拉。规定一些记号，令最短路长度为 $D$。

先确定 $1 \to n$ 的最短路图，修改必须落在这些边的某一条上，不然走原路径最短路长度还是 $D$。这是第一个条件。

第二个条件在于最短路变成 $D+1$，条件拆成：

- 删掉第 $i$ 条边使得不存在长度为 $D$ 的合法路。

- 删除这条边后，最短路长度为 $D+1$。

观察最短路图的特殊性，本质上是一个 DAG，指向是从小到大的。把视角换成无向图，可以想象成类似 flow 的流动，且每条边有一个固定的流向。可以得到，没有一条流（路径）到 $n$ 的条件就是 $1$ 和 $n$ 不连通。

所以我们得到一组判定方法，判断是否存在一条长度 $\le x$ 的合法路径：

- 将必须经过第 $i$ 条边的最短路长度 $w$ 算出来，如果 $w\le x$ 就将这条边纳入判定图。

每次枚举删哪条边，判断 $1,n$ 连通性，这一点可以使用线段树分治完成。所以一条边成为答案的条件可以写成：

- 删除这条边后，$\le D$ 的判定图 $G_0$ 起点终点不连通。

- 删除这条边后，$\le D+1$ 的判定图 $G_1$ 起点终点仍然联通。

做两次检查，总时间复杂度为 $O(m \log^2 m)$。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ull unsigned long long
#define ll __int128
#define mkp make_pair
mt19937_64 rnd(time(0));
const int N=3e5+5,inf=1e18;
struct Edge{
	int u,v,w;
}a[N];
struct Point{
	int v,val;
};
struct cmp{
	bool operator()(Point x,Point y){
		return x.val>y.val;
	}
};
priority_queue <Point,vector<Point>,cmp> q;
int t,n,m,u,v,w,dis1[N],dis2[N],vis[N],p[N],tot,bj[N][2];
vector <Point> e[N];
void dij(int st,int dis[]){
	for(int i = 1;i <= n;i++)vis[i]=0,dis[i]=inf;
	dis[st]=0;q.push((Point){st,0});
	while(!q.empty()){
		int now = q.top().v;q.pop();
		if(vis[now])continue;vis[now]=1;
		for(auto it:e[now]){
			int v = it.v,val=it.val;
			if(dis[v]>dis[now]+val){
				dis[v]=dis[now]+val;
				if(!vis[v])q.push((Point){v,dis[v]});
			}
		}
	}
}vector <int> c[N<<2];
void build(int x,int l,int r){
	c[x].clear();
	if(l==r)return;int mid=(l+r)>>1;
	build(x<<1,l,mid),build(x<<1|1,mid+1,r);
}
void change(int x,int l,int r,int s,int t,int cid){
	if(s>t)return;
	if(l>=s&&r<=t){
		c[x].push_back(cid);
		return;
	}int mid=(l+r)>>1;
	if(s<=mid)change(x<<1,l,mid,s,t,cid);
	if(t>mid)change(x<<1|1,mid+1,r,s,t,cid);
}int f[N],siz[N],st[N],top;
int getf(int u){
	if(f[u]==u)return u;
	return getf(f[u]);
}
void merge(int x,int y){
	x=getf(x),y=getf(y);
	if(x==y)return;
	if(siz[x]<siz[y])swap(x,y);
	f[y]=x,siz[x]+=siz[y];st[++top]=y;
}
void del(){
	int now=st[top--];
	siz[f[now]]-=siz[now],f[now]=now;
}int ans[N];
void dfs(int x,int l,int r){
	int lst = top;
	for(auto it:c[x])merge(a[it].u,a[it].v);
	if(l==r){
		ans[l]=(getf(1)!=getf(n));
	}else{
		int mid=(l+r)>>1;
		dfs(x<<1,l,mid);dfs(x<<1|1,mid+1,r);
	}
	while(lst<top)del();
}vector <int> s;int tim;
void solve(int op){
	top=0;
	for(int i = 1;i <= n;i++)siz[i]=1,f[i]=i;
	build(1,1,m);
	for(int i = 1;i <= m;i++){
		int u = a[i].u,v = a[i].v;
		if(min(dis1[u]+dis2[v],dis1[v]+dis2[u])+a[i].w<=dis1[n]+op){
			change(1,1,m,1,i-1,i);
			change(1,1,m,i+1,m,i);
		}
	}dfs(1,1,m);
	for(int i = 1;i <= m;i++)bj[i][op]=ans[i];
}
void work(){
	cin >> n >> m;tot=top=0;
	for(int i = 1;i <= n;i++)siz[i]=1,f[i]=i,e[i].clear();
	for(int i = 1;i <= m;i++){
		cin >> u >> v >> w;
		a[i]=(Edge){u,v,w};ans[i]=0;
		e[u].push_back((Point){v,w});
		e[v].push_back((Point){u,w});
	}dij(1,dis1),dij(n,dis2);solve(0),solve(1);
	int sum = 0;s.clear();
	for(int i = 1;i <= m;i++)if(bj[i][0]&&!bj[i][1])s.push_back(i);
	cout << s.size() << "\n";
	for(auto it:s)cout << it << " ";cout << "\n";
}
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> t;
	while(t--)work();
	return 0;
}

```
