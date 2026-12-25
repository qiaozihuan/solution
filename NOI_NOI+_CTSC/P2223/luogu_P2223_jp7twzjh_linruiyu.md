## 题目介绍
有 $n$ 天，每天需要 $T_i$ 个物品，每个物品可以进行购买，通过第一个操作花 $a$ 元使其在 $fa$ 天后可以重新使用，或通过第二个操作花 $b$ 元使其在 $fb$ 天后可以重新使用，求过 $n$ 天所需要的最小花费。
## 解题思路
这样的题目与网络流的餐巾计划问题很像，所以可以来考虑网络流，来建图。那对于每天的点，可以分为两个点，为晚上的情况与早上情况，以早上情况为当前可用的物品数量，晚上为待消毒物品的数量。

可以发现晚上待消毒的数量一定为本日需要用的物品数量，则这样，考虑把源点与每日的晚上节点相连，容量为 $T_i$，费用为 $0$，表示每日用完的物品。

而每日用完的物品都可以消毒，考虑通过第一个操作消毒，即从本日的晚上节点连向 $a$ 日后的早上节点，容量为 $\infty$，费用为 $fa$，表示通过第一种操作来消毒，让 $i$ 的晚上的不可用物品变为 $i+a+1$ 日时的早上的可用物品，第二个操作同样如此。

再把每日的早上节点连向汇点，容量为 $T_i$，费用为 $0$，表示每日所需要的物品。再把源点向每个早上节点连边，容量为 $\infty$，费用为 $f$，即每日可以买的物品。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
using namespace std;
constexpr int N=100000+10,M=200000+10,inf=0x3f3f3f3f3f3f3f3f;
int n,flow,cost,s,t,a,b,f,fa,fb;
int dis[N];
bool vis[N];
int to[M],nxt[M],cst[M],val[M],head[N],cur[N],tot=1;
inline void add(int x,int y,int w,int ct){
    to[++tot]=y;
    val[tot]=w;
    cst[tot]=ct;
    nxt[tot]=head[x];
    head[x]=tot;
}
inline bool spfa(){
    memset(dis,0x3f,sizeof dis);
    queue<int> q;
    q.push(s); vis[s]=1;
    dis[s]=0;
    while(!q.empty()){
        int x=q.front(); q.pop();
        vis[x]=0;
        for(int i=head[x];i;i=nxt[i]){
            int y=to[i];
            if(dis[y]>dis[x]+cst[i]&&val[i]){
                dis[y]=dis[x]+cst[i];
                if(!vis[y]) q.push(y),vis[y]=1;
            }
        }
    }
    return dis[t]!=inf;
}
inline int dfs(int x,int mf){
    if(x==t) return mf;
    vis[x]=1;
    int sum=0;
    for(int i=cur[x];i;i=nxt[i]){
        cur[x]=i;
        int y=to[i];
        if(dis[y]==dis[x]+cst[i]&&!vis[y]&&val[i]){
            int f=dfs(y,min(mf,val[i]));
            mf-=f; sum+=f; cost+=f*cst[i];
            val[i]-=f;
            val[i^1]+=f;
            if(!mf) break;
        }
    }
    if(!sum) dis[x]=inf;
    vis[x]=0;
    return sum;
}
inline void dinic(){
    while(spfa()){
        memcpy(cur,head,sizeof head);
        flow+=dfs(s,inf);
    }
}
signed main(){
    cin>>n>>a>>b>>f>>fa>>fb;
    a++; b++;
    s=1; t=2*n+2;
    for(int i=1,x;i<=n;i++){
        cin>>x;
        add(i+n+1,t,x,0),add(t,i+n+1,0,0);
        add(s,i+1,x,0); add(i+1,s,0,0);
    }
    for(int i=1;i<=n;i++){
        add(s,i+n+1,inf,f),add(i+n+1,s,0,-f);
        if(i+a<=n) add(i+1,i+a+n+1,inf,fa),add(i+a+n+1,i+1,0,-fa);
        if(i+b<=n) add(i+1,i+b+n+1,inf,fb),add(i+b+n+1,i+1,0,-fb);
        if(i+1<=n) add(i+1,i+2,inf,0),add(i+2,i+1,0,0);
    }
    dinic();
    cout<<cost<<"\n";
	return 0;
}
```
