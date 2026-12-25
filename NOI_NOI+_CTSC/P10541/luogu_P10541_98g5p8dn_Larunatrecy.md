### [[THUPC2024] 研发计划](https://www.luogu.com.cn/problem/P10541)

如果没有 $f$ 的限制就是最大权闭合子图板子，因此我们考虑延续最小割的思路，稍微改一下建图。

对于每个技术 $i$ 拆成入点，出点 $i,i'$，然后连边：

- $i\to i'$，边权为 $f_i$。
- 如果选技术 $i$ 必须要选技术 $j$，连边 $i'\to j$，边权 `inf`。
- 如果选产品 $i$ 必须要选技术 $j$，连边 $i\to j$，边权  `inf`。
- 源点连向产品 $i$，$S\to i$，边权 $g_i$。
- 技术 $i'$ 连向汇点 $T$，边权 $h_i$。

答案就是 $\sum g_i-W$，其中 $W$ 是最小割。

正确性证明：

在这个图中，一个产品点如果和源点连代表选，否则代表不选；

那么对于一个技术 $i$，如果他选，那么它就不能和汇点连通，要么割掉 $i\to i'$（直接购买），要么它的前置技术都被选且 $i'\to T$ 被割掉，产品同理。

```cpp
#include <bits/stdc++.h>
using namespace std;
template <typename T>inline void read(T &x)
{
    x=0;char c=getchar();bool f=0;
    for(;c<'0'||c>'9';c=getchar())f|=(c=='-');
    for(;c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c-'0');
    x=(f?-x:x);
}
#define int long long
const int inf = 1e12+7;
typedef long long LL;
const int N = 5e5+7;
struct edge
{
    int y,next;
}e[N*2];
int flink[N],t=1;
int f[N*2];
void add(int x,int y,int v)
{
    e[++t].y=y;
    e[t].next=flink[x];
    f[t]=v;
    flink[x]=t;
}
void Link(int x,int y,int v)
{
    add(x,y,v);
    add(y,x,0);
}
int d[N],cur[N];
queue<int> q;
int S,T,tot;
int Extend()
{
    while(!q.empty()) q.pop();
    for(int i=1;i<=tot;i++) d[i]=-1,cur[i]=flink[i];
    q.push(S);
    d[S]=0;
    cur[S]=flink[S];
    while(!q.empty())
    {
        int x=q.front();
        q.pop();
        for(int i=flink[x];i;i=e[i].next)
        {
            int y=e[i].y;
            if(d[y]==-1&&f[i])
            {
                d[y]=d[x]+1;
                if(y==T) return 1;
                q.push(y);
            }
        }
    }
    return 0;
}
int Find(int x,int limit)
{
    if(x==T) return limit;
    int flow=0;
    for(int i=cur[x];i&&flow<limit;i=e[i].next)
    {
        cur[x]=i;
        int y=e[i].y;
        if(d[y]==d[x]+1&&f[i])
        {
            int v=Find(y,min(f[i],limit-flow));
            if(!v) d[y]=-1;
            f[i]-=v;
            f[i^1]+=v;
            flow+=v;
        }
    }
    return flow;
}
int dinic()
{
    int ans=0,flow=0;
    while(Extend())
    {
        while(flow=Find(S,inf))
        {
            ans+=flow;
        }
    }
    return ans;
}
int n,m,P,Q;
int F[N],h[N],g[N];
int id1[N],id2[N],id3[N];
signed main()
{
    read(n);read(m);read(P);read(Q);
    for(int i=1;i<=n;i++)read(F[i]);
    for(int i=1;i<=n;i++)read(h[i]);
    for(int i=1;i<=m;i++)read(g[i]);
    tot=2*n+m;S=++tot;T=++tot;
    for(int i=1;i<=P;i++)
    {
        int x,y;
        read(x);read(y);
        Link(y+2*n,x,inf);
    }
    for(int i=1;i<=Q;i++)
    {
        int x,y;
        read(x);read(y);
        Link(y+n,x,inf);
    }
    LL sum=0;
    for(int i=1;i<=m;i++)sum+=g[i],Link(S,i+n*2,g[i]);
    for(int i=1;i<=n;i++)
    {
        Link(i,i+n,F[i]);
        Link(i+n,T,h[i]);
    }
    cout<<sum-dinic();
    return 0;
}
```
