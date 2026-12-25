### sol
~~蒟蒻第一次写紫题题解，吓哭了。~~

考虑拆点。将一条边上的两个端点都弄成新的点。可以转换成这样：进入一个点的边边权为 $a$，出这个点的边边权为 $b$，的这个点代价为 $\frac{a+b+\lvert a-b\rvert}{2}$。举个例子：
![](https://cdn.luogu.com.cn/upload/image_hosting/aacjkxua.png)

对于来自相同点的点之间连边（也就是为 $\lvert a-b\rvert$ 连边），暴力连是要两两之间连一条，也就是 $(x-1)\cdot x$ 条，但是我们将边权排序，之连相邻的边。如 $a,b,c$（$a<b<c$），有 $(c-a)=(c-b)+(b-c)$。可能我讲的不是很清楚，画个图可能您就懂了：
![](https://cdn.luogu.com.cn/upload/image_hosting/2nen9s14.png)

按照上述方案将一个新图，建一个超级源点与超级汇点跑最短路就行了。

最后，由于来自不同点的点之间的边在两个端点都应算到，所以边权应该翻倍。上面转换中是有除 $2$ 的，所以最后应将答案除 $2$。

### code
~~话说我不会写最短路?~~

```cpp
#include<bits/stdc++.h>
#define LL long long
#define int LL
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define dow(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
	{
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
	{
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
void write(int x)
{
    if(x<0)
	{
        putchar('-');
        x=-x;
    }
    if(x>9) write(x/10);
    putchar(x%10+'0');
}

#define pb push_back
const int N=1e5+5,NN=1e6+5,inf=1e18;
int n,m;
struct edge{
	int to,w;
};
bool cmp(edge x,edge y){return x.w<y.w;}
vector<edge> e[N],ne[NN];
map<pair<int,int>,int> mp; //mp[{u,v}]原节点编号为u且连v的新节点的编号 
int idx;
void add(int u,int v,int w)
{
	e[u].pb({v,w});
	e[v].pb({u,w});
	mp[{u,v}]=++idx;
	mp[{v,u}]=++idx;
	ne[mp[{v,u}]].pb({mp[{u,v}],2*w});
	ne[mp[{u,v}]].pb({mp[{v,u}],2*w});
}

int vis[NN],d[NN];
void dijkstra(int s)
{
    for(int i=1;i<=idx;i++) d[i]=inf;
    d[s]=0;
    priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> pq;
    pq.push(make_pair(0,s));
    while(!pq.empty()){
        int u=pq.top().second;
        int dis=pq.top().first;
        pq.pop();
        if(vis[u]) continue;
        vis[u]=1;
        for(auto ed:ne[u])
		{ 
            int v=ed.to,w=ed.w;
            if(d[v]>d[u]+w)
			{ 
                d[v]=d[u]+w;
                pq.push(make_pair(d[v],v));
            }
        }
    }
}

signed main()
{
	n=read(),m=read();
	add(0,1,0);
	rep(i,1,m)
	{
		int u=read(),v=read(),w=read();
		add(u,v,w);
	}
	add(n,n+1,0);
	
	rep(i,1,n) sort(e[i].begin(),e[i].end(),cmp);
	rep(k,1,n)
	{
		if(e[k].size()<=1) continue;
		rep(i,0,e[k].size()-2)
		{
			int j=i+1;
			int u=mp[{k,e[k][i].to}],v=mp[{k,e[k][j].to}],w=abs(e[k][i].w-e[k][j].w);
			ne[u].pb({v,w});
			ne[v].pb({u,w});
		}
	}
	dijkstra(1);
	write(d[idx]/2);
	return 0;
}
```
