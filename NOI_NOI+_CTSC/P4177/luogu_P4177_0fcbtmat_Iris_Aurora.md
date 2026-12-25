先看一道最大权值闭合子图模板题：[P2762 太空飞行计划问题](https://www.luogu.com.cn/problem/P2762)

最大权闭合子图定义：
最大权闭合子图是最小割的一个模型。即每一个子图中的每一个点，其出边的点也全应该在这个子图中。而所有子图中，其点的权值和最大就是最大权闭合子图。

最大权闭合子图建图方式：

- 从源点向每个工作连边，权值为这个工作的收入。
- 从每个工作向每个工作所需机器连边，权值为 INF。
- 从每个机器向汇点连边，权值为这个购买这个机器的费用。

那我们考虑这道题如何修改建图，这道题唯一的不同点在于**租用**操作，我们考虑将工作和工作所需机器间连的边的权值改成租用的价格，问题就愉快解决了。

```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 24e2 + 20;
const int MAXM = 2e6 + 10;
const ll INF = 1e18;
int n,m,s,t,ans,cnt=1;
int vis[MAXN],head[MAXN],now[MAXN],d[MAXN];
struct edge{
	int v;
	ll w,nxt;
}e[MAXM<<1];
void add(int u,int v,int w){
	e[++cnt].v=v;
	e[cnt].w=w;
	e[cnt].nxt=head[u];
	head[u]=cnt;
}
bool bfs(){
    queue<int> q;
	q.push(s);
    memset(d,0,sizeof(d));
	d[s]=1;
    while(!q.empty()){
        int u=q.front();
		q.pop();
        for(int i=now[u]=head[u];i;i=e[i].nxt){
        	int v=e[i].v;
        	int w=e[i].w;
        	if(w&&!d[v]){
        		q.push(v);
				d[v]=d[u]+1;
			}
		}
    }
    return d[t];
}
ll dinic(int u,ll in){
    if(u==t) return in;
	ll out=0;
    for(int i=now[u];i&&in;i=e[i].nxt){
        int v=e[i].v;
		ll w=e[i].w;
		now[u]=i;
        if(d[v]==d[u]+1&&w){
            ll flow=dinic(v,min(in,w));
            in-=flow;
			out+=flow;
            e[i].w-=flow;
			e[i^1].w+=flow;
        }
    }
    if(!out) d[u]=0;
	return out;
}
int main(){
    scanf("%d%d",&n,&m);
	s=0,t=n+m+1;
    FL(i,1,n){
		int tmp,x;
        scanf("%d%d",&x,&tmp);
		ans+=x;
        add(s,i,x);
		add(i,s,0);
        FL(j,1,tmp){
            int u,v;
			scanf("%d%d",&u,&v);
            add(i,n+u,v);
			add(n+u,i,0);
        }
    }
    FL(i,1,m){
    	int x;
        scanf("%d",&x);
        add(n+i,t,x);
		add(t,n+i,0);
    }
    ll num=0;
    while(bfs()) num+=dinic(s,INF);
	printf("%lld\n",ans-num);
    return 0;
}
```
