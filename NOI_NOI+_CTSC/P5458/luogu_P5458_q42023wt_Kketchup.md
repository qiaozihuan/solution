### [[BJOI2016] 水晶](https://www.luogu.com.cn/problem/P5458)

**Sol:** 首先发现，在二维中用三个参数表示点属实多此一举，想办法转化成二维的点。注意到，如果在三个方向上各走一步，就相当于原地不动，所以 $(x,y,z)=(x-z,y-z,z-z)$，那么所有点都可以表示为 $(x-z,y-z)$。

看到这样的删点使没有贡献，很像最小割的**删边使图不连通**形式，于是往这个方向上思考。根据题目的提示，能量源在 $x+y+z \equiv 0 \pmod 3$ 的位置，让我们想到根据坐标和对 $3$ 取模将点分类。我们把坐标和模 $3$ 是 $1$ 的点称为 $A$ 类点，把坐标和模 $3$ 是 $2$ 的点称为 $B$ 类点。那么发现整张图都被 $3$ 类点覆盖，且这三类点正好能组成一个紧靠着的三联通图形（即形成 $a$ 类共振）。

考虑建图，我们先钦定流量的方向：$B\rightarrow A$。超级源点 $S$ 向所有 $B$ 类点连边，容量为点权，表示割掉这个边的代价；所有 $A$ 类点向超级汇点连边，容量为点权。发现对于 $b$ 类共振，中间一定是能量源，而对于 $a$ 类共振，一定也会经过能量源，因为相邻的 $3$ 个中必有一个能量源。对于中间的能量源，先拆成入点和出点，入点连向出点，容量是点权，表示割能量源代价；相邻的 $B$ 类点向入点连边，出点向相邻的 $A$ 类点连边，容量都为 $inf$，这样保证只会割一次能量源。

这样建图就可以了，来看下正确性，对于一条直线上的 $B\rightarrow A$，相当于 $b$ 类共振；对于有相同相邻能量源的 $B\rightarrow A$，是 $a$ 类共振。这样图的最小割就是答案，使用了 $dinic$ 求最大流。

细节处理方面，尽量避免浮点数的精度问题，故先把点权扩大 $10$ 倍，最后除回来。对于对应点相同的点，用一个 map 存里面的边。

**Trick:** 低维里只用尽量少的信息表示点；根据题目给定条件想到依据坐标和取模分类点；看到答案形式想到最小割，钦定好流量方向确定连边方向；把一个点拆成出点与入点保证只会割一次。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define db long double
typedef vector<int> ve;
#define endl '\n'
#define F(i,x,y) for(int i=(x);i<=(y);++i)
#define Fo(i,x,y) for(int i=(x);i>=(y);--i)
const int N=1e6+10,INF=1e9;
int n,s,t;
struct edge{
    int v,next,w;
}e[N];
int head[N],tot=1;
void add(int u,int v,int w){
	e[++tot]=edge{v,head[u],w};
	head[u]=tot;
    e[++tot]=edge{u,head[v],0};
    head[v]=tot;
}
ll ans;
int dis[N],now[N];
bool bfs(){
	queue<int> q;
	memset(dis,0,sizeof(dis));
	q.push(s),dis[s]=1;
	now[s]=head[s];
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=head[u];i;i=e[i].next){
			int v=e[i].v;
			if(!dis[v]&&e[i].w){
				dis[v]=dis[u]+1;
				q.push(v);
				now[v]=head[v];
				if(v==t) return 1;
			}
		}
	}
	return 0;
}
ll dfs(int u,int sum){
	if(u==t) return sum;
	ll res=0,tmp;
	for(int i=now[u];i&&sum;i=e[i].next){
		now[u]=i;
		int v=e[i].v;
		if((dis[v]==dis[u]+1)&&e[i].w){
			tmp=dfs(v,min(e[i].w,sum));
			if(!tmp) dis[v]=0;
			e[i].w-=tmp,e[i^1].w+=tmp;
			res+=tmp,sum-=tmp;
		}
	}
	return res;
}
struct node{
    int x,y,w;
    node(){}
    node(int u,int v,int val){
        x=u,y=v,w=val;
    }
}a[N];
map<int,map<int,ve>> ma;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n;
    s=0,t=2*n+1;
    auto calc=[](int x,int y){return ((x+y)%3+3)%3;};
    for(int i=1,x,y,z,w;i<=n;++i){
        cin>>x>>y>>z>>w;
        x-=z,y-=z;
        if(calc(x,y)==0) w*=11;
        else w*=10;
        ans+=w;
        a[i]=node(x,y,w);
        ma[x][y].push_back(i);
    }
    for(int i=1,x,y,w;i<=n;++i){
        x=a[i].x,y=a[i].y,w=a[i].w;
        if(calc(x,y)==1) add(i,t,w);
        else if(calc(x,y)==2) add(s,i,w);
        else{
            add(i,i+n,w);
            for(int p:ma[x-1][y]) add(p,i,INF);
            for(int p:ma[x+1][y]) add(i+n,p,INF);
            for(int p:ma[x-1][y-1]) add(i+n,p,INF);
            for(int p:ma[x+1][y+1]) add(p,i,INF);
            for(int p:ma[x][y-1]) add(p,i,INF);
            for(int p:ma[x][y+1]) add(i+n,p,INF);
        }
    }
    while(bfs()) ans-=dfs(s,INF);
    cout<<fixed<<setprecision(1)<<ans/10.0<<endl;
    return 0;
}
```
