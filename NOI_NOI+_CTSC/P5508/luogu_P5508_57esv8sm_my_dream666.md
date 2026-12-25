## 前言

[题目传送门](https://www.luogu.com.cn/problem/P5508)。

写了 $n$ 年代码，代码能力较弱的做好心理准备。

## 题意简述

在 $n$ 个点的图上有 $2$ 种**单向**边：

- 有 $m$ 个区间连边。$[l,r]$ 向 $[L,R]$ 连一条权值为 $w_i$ 的边。

- 对于第 $i$ 个点，如果 $v_i\neq 0$，那么它可以向其他点连一条权值为 $\lvert i-j\rvert\times v_i$ 的边。

求 $1$ 到 $n$ 的最短路并输出方案，如果没有一条合法路径，则输出 $-1$。

$0\le n,m\le 5\times 10^5$，$0\le w_i,v_i\le 10^9$。

## 做法

区间连边很容易想到线段树优化建图，难点在于如何处理第 $2$ 类边。

对于第 $i$ 个点，它到其他点的距离实际上是一个绝对值函数，由两条直线构成，$k=\pm v_i,b=\mp (v_i\times i)$，不难想到用李超线段树维护。

求最短路可以用 Dijkstra 算法。考虑 Dijkstra 的过程，每一次都是从一个点扩展，松弛与其相连的边。

因此我们只需要维护它到其他节点的距离：

- 对于第 $1$ 类，线段树优化建图后，直接遍历松弛即可。

- 对于第 $2$ 类，在一棵李超线段树上全局维护，每一个位置的值表示，由其他点通过第 $2$ 类边松弛而来的最小值。

每次只需要比较堆顶和李超线段树上最小值的大小，决定从哪个点开始松弛。

李超线段树全局查询直接维护一个 $minn$，表示该区间的最小值。

但是还需要支持删除操作，因为从 $x$ 点松弛过后，它就不能再次松弛，所以在李超线段树上需要将其赋值为 $+\infty$。具体地开一个 `bool` 类型，表示它是否被删除，在 `push_up` 上相应修改即可。

还需要维护 $pos$ 表示取到最小值的位置，为了支持输出方案，维护 $from$ 表示由哪个点松弛而来，还是在 `push_up` 上维护。

李超线段树插入线段的时间开销 $2$ 个 $\log$，故总的时间复杂度为 $\mathcal O(n\log^2n+n\log n\log (n\log n))$，$n,m$ 视为同阶。

代码比较难写：

:::info[code]
```cpp
#include<cstdio>
#include<vector>
#include<queue>
#include<algorithm>
# define F first
# define S second
# define pli pair <LL,int>
using namespace std;
typedef long long LL;
const int N=5e4+10;
const int M=5.5e5+10;
const LL inf=1e18;

struct Edge
{
    int x,w;
};
struct Line
{
    LL k,b;
}L[N<<1];
struct segnote
{
    int l,r;
    int data,pos,from;
    LL minn;
    bool del;
}segtree[N<<2];
vector <Edge> e[M];
int n,num,more,k[N],pre[M],len,path[M],idx,fr[N<<1];
LL dis[M];
bool vis[M];
priority_queue <pli,vector<pli>,greater<pli>> q;

void read(){}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    read(args...);
}

inline void add(int x,int y,int z)
{
    e[x].push_back({y,z});
}

void seg_build(int x,int l,int r)
{
    if(l==r)
    {
        add(l,x+n,0);  add(x+more,l,0);
        return ;
    }
    int mid=(l+r)>>1;
    add((x<<1)+n,x+n,0);  add((x<<1|1)+n,x+n,0);
    add(x+more,(x<<1)+more,0);  add(x+more,(x<<1|1)+more,0);
    seg_build(x<<1,l,mid);  seg_build(x<<1|1,mid+1,r);
}

void seg_add(int x,int l,int r,int left,int right,int k,int z,bool opt)
{
    if(left<=l&&r<=right)
    {
        opt?add(k,x+z,0):add(x+z,k,0);
        return ;
    }
    int mid=(l+r)>>1;
    if(left<=mid) seg_add(x<<1,l,mid,left,right,k,z,opt);
    if(right>mid) seg_add(x<<1|1,mid+1,r,left,right,k,z,opt);
}

void addedge(int l,int r,int left,int right,int w)
{
    seg_add(1,1,n,l,r,num+1,n,0);
    seg_add(1,1,n,left,right,num+2,more,1);
    add(num+1,num+2,w);
    num+=2;
}

void lichao_build(int x,int l,int r)
{
    segtree[x].l=l;  segtree[x].r=r;
    segtree[x].minn=inf;  segtree[x].pos=l;
    if(l==r) return ;
    int mid=(l+r)>>1;
    lichao_build(x<<1,l,mid);  lichao_build(x<<1|1,mid+1,r);
}

inline LL cal(int x,int pos)
{
    return L[pos].k*x+L[pos].b;
}

inline void push_up(int x,int ll,int rr)
{
    int l=x<<1,r=x<<1|1;
    if(ll!=rr)
    {
        if(segtree[l].minn<segtree[r].minn)
            segtree[x].minn=segtree[l].minn,segtree[x].pos=segtree[l].pos,segtree[x].from=segtree[l].from;
        else segtree[x].minn=segtree[r].minn,segtree[x].pos=segtree[r].pos,segtree[x].from=segtree[r].from;
        if(segtree[l].del) segtree[x].l=segtree[r].l;
        else segtree[x].l=segtree[l].l;
        if(segtree[r].del) segtree[x].r=segtree[l].r;
        else segtree[x].r=segtree[r].r;
    }
    LL Dis=cal(segtree[x].l,segtree[x].data);
    if(Dis<segtree[x].minn)
        segtree[x].minn=Dis,segtree[x].pos=segtree[x].l,segtree[x].from=fr[segtree[x].data];
    Dis=cal(segtree[x].r,segtree[x].data);
    if(Dis<segtree[x].minn)
        segtree[x].minn=Dis,segtree[x].pos=segtree[x].r,segtree[x].from=fr[segtree[x].data];
}

void update(int x,int left,int right,int l,int r,int k)
{
    if(segtree[x].del) return ;
    if(left<=l&&r<=right)
    {
        if(!segtree[x].data)
        {
            segtree[x].data=k;
            push_up(x,l,r);
            return ;
        }
        int mid=(l+r)>>1;
        if(cal(mid,k)<cal(mid,segtree[x].data)) swap(k,segtree[x].data);
        if(cal(segtree[x].l,k)<cal(segtree[x].l,segtree[x].data)) update(x<<1,left,right,l,mid,k);
        if(cal(segtree[x].r,k)<cal(segtree[x].r,segtree[x].data)) update(x<<1|1,left,right,mid+1,r,k);
        push_up(x,l,r);
        return ;
    }
    int mid=(l+r)>>1;
    if(left<=mid) update(x<<1,left,right,l,mid,k);
    if(right>mid) update(x<<1|1,left,right,mid+1,r,k);
    push_up(x,l,r);
}

void del(int x,int l,int r,int pos)
{
    if(l==r)
    {
        segtree[x].del=true;
        segtree[x].minn=inf;
        return ;
    }
    int mid=(l+r)>>1;
    if(pos<=mid) del(x<<1,l,mid,pos);
    else del(x<<1|1,mid+1,r,pos);
    if(segtree[x<<1].del&&segtree[x<<1|1].del)
    {
        segtree[x].del=true;
        segtree[x].minn=inf;
        return ;
    }
    push_up(x,l,r);
}

void Dij()
{
    q.push({0,1});
    dis[1]=0;
    for(int i=2;i<=num;i++) dis[i]=inf;
    pli now;
    int temp=0;
    while(!q.empty()||segtree[1].minn!=inf)
    {
        if(q.empty()||q.top().F>segtree[1].minn)
        {
            now={segtree[1].minn,segtree[1].pos};
            temp=segtree[1].from;
            del(1,1,n,segtree[1].pos);
        }
        else now=q.top(),q.pop();
        if(vis[now.S])
        {
            temp=0;
            continue;
        }
        dis[now.S]=now.F;
        if(temp) pre[now.S]=temp,temp=0;
        vis[now.S]=true;
        if(now.S<=n&&k[now.S])
        {
            L[++len]={-k[now.S],1ll*now.S*k[now.S]+now.F};
            fr[len]=now.S;
            update(1,1,now.S,1,n,len);
            L[++len]={k[now.S],-1ll*now.S*k[now.S]+now.F};
            fr[len]=now.S;
            update(1,now.S,n,1,n,len);
        }
        for(const auto &i:e[now.S])
        {
            if(dis[i.x]>now.F+i.w)
            {
                dis[i.x]=now.F+i.w;
                pre[i.x]=now.S;
                q.push({dis[i.x],i.x});
            }
        }
    }
}

int main()
{
    int m,l,r,left,right,x;
    read(n,m);
    for(int i=1;i<=n;i++) read(k[i]);
    more=n*5,num=n*9;
    seg_build(1,1,n);
    for(int i=1;i<=m;i++)
    {
        read(l,r,left,right,x);
        addedge(l,r,left,right,x);
    }
    L[0]={0,inf};
    lichao_build(1,1,n);
    Dij();
    if(dis[n]==inf) puts("-1");
    else
    {
        printf("%lld\n",dis[n]);
        x=n;
        while(x)
        {
            if(x<=n) path[++idx]=x;
            x=pre[x];
        }
        printf("%d\n",idx);
        for(int i=idx;i>=1;i--) printf("%d ",path[i]);
    }
    return 0;
}
```
:::
