首先这个直接 dp 完全做不了，所以考虑其他的东西。

考虑 $i$，$j$ 这两个地方的贡献，是 $\frac{c_{i}}{p_{i}p_{j}} +\frac{c_{j}}{p_{j}}$。交换后是$\frac{c_{j}}{p_{i}p_{j}} +\frac{c_{i}}{p_{i}}$，考虑 Exchange Argument。

那么一定要满足 $\frac{c_{i}}{p_{i}p_{j}} +\frac{c_{j}}{p_{j}} < \frac{c_{j}}{p_{i}p_{j}} +\frac{c_{i}}{p_{i}}$。

化简后得到 $\frac{c_{i}}{1-p_{i}} < \frac{c_{j}}{1-p_{j}}$，如果没有限制的话可以直接对这个排序。

有先选父亲再选儿子的限制怎么做，这个是[经典的](https://www.luogu.com.cn/problem/AT_agc023_f)。具体的设计一个结构体，需要支持 $+$ 和 $<$，用来表示每一个连通块。维护一个并查集，表示每个点被合并到哪个点上了。

维护一个优先队列，用于不断地取出最小的点。每次取出最小的点以后，就查询它父亲所在的连通块，把这两个连通块合并到一起。这些操作在本题中都是平凡的。最后维护 $r_i$ 表示目前这个联通块合并上一个点是什么。然后输出方案即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+5,mod=998244353,INF=2e9;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
#define rep(i,l,r)	for(int i=(l);i<=(r);i++)
#define atrep(i,l,r)	for(int i=(r);i>=(l);i--)
typedef long double db;
typedef pair<double,int> pdi;
struct node{
	db c;db p;
	db val;
	int fa;
}g[N];
int fa[N],p[N],vis[N];
priority_queue<pdi,vector<pdi>,greater<pdi> >q;
int find(int x){
    if(fa[x]==x)    return x;
    return fa[x]=find(fa[x]);
}
db ans=0;
int nxt[N],l[N],r[N];
void merge(int x,int y){
	int tmp=y;
	x=find(x),y=find(y);
	if(x==y)	return ;
	nxt[r[x]]=y;
	r[x]=r[y];
	fa[y]=x;
	g[x].c=1.0*(g[x].c+g[x].p*g[y].c);
	g[x].p=g[x].p*g[y].p;
	g[y].c=0;g[y].p=1;
}
int n;
main(){
	cin>>n;
	rep(i,1,n){
		cin>>g[i].c>>g[i].p>>p[i];
		g[i].val=1.0*g[i].c/(1.0-g[i].p);
	}
	rep(i,0,n)	fa[i]=r[i]=i;
	rep(i,0,n)	nxt[i]=-1;
	g[0].p=1;
	rep(i,1,n){
		q.push({g[i].val,i});
	}	
	while(!q.empty()){
        auto u=q.top();q.pop();
        if(vis[u.second])   continue;
        vis[u.second]=1;
		int i=find(p[u.second]);
		merge(i,u.second);
		if(i!=0){
			g[i].val=1.0*g[i].c/(1.0-g[i].p);
			q.push({g[i].val,i});
		}
    }
	int x=nxt[0];
	while(x!=-1){
		cout<<x<<endl;
		x=nxt[x];
	}
}

```
