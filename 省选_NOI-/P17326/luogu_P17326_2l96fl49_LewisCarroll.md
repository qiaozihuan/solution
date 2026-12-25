如果没有药水，显然是个经典模型。每个英雄与怪物都建节点，原点连每一个英雄，英雄连他能杀死的怪物，每个怪物连汇点。这些边权都设为 $1$。

现在考虑药水，给药水建个点，原点连上边权为 $k$，代表有 $k$ 瓶，由于每个英雄只能喝一瓶药水，那就让药水连每个英雄边权为 $1$。这样每个英雄的流量最多为 $2$。

最后套个最大流板子就行了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define int long long
const int N=1010;
struct edge{int to,re,w;};
vector<edge> e[N];
void add(int a,int b,int c)
{
    e[a].push_back({b,(int)e[b].size(),c});
    e[b].push_back({a,(int)e[a].size()-1,0});
}
int dis[N],cur[N],s,t,ans;
bool bfs()
{
    queue<int> q;
    memset(dis,0,sizeof dis);
    q.push(s);dis[s]=1;
    while(!q.empty())
    {
        int a=q.front();q.pop();
        for(auto i:e[a])
            if(i.w>0&&!dis[i.to])
                dis[i.to]=dis[a]+1,q.push(i.to);
    }
    return dis[t];
}
int dfs(int x,int lst)
{
    if(x==t) return lst;
    int res=lst;
    for(int &i=cur[x];i<e[x].size();i++)
    {
        edge &u=e[x][i];
        if(u.w>0&&dis[u.to]==dis[x]+1)
        {
            int k=dfs(u.to,min(res,u.w));
            if(!k) {dis[u.to]=0;continue;}
            res-=k,u.w-=k,e[u.to][u.re].w+=k;
            if(!res) break;
        }
    }
    return lst-res;
}
int n,m,k;
signed main()
{
    cin>>n>>m>>k;
    s=n+m+2,t=s+1;
    add(s,n+m+1,k);
    rep(i,1,n)
    {
    	add(n+m+1,i,1);
    	add(s,i,1);
    	int sz,a;cin>>sz;
    	rep(j,1,sz) cin>>a,add(i,n+a,1);
	}
	rep(i,1,m) add(n+i,t,1);
    while(bfs()) {memset(cur,0,sizeof cur);ans+=dfs(s,1e10);}
    cout<<ans;
}

```
