## 前言

此文章摘自笔者的学习笔记，旨在使初学者弄懂上下界网络流。

做这道题首先要学会 [无汇源上下界可行流](https://www.luogu.com.cn/article/0udb869y)。

部分定义可能会从中直接引用。

附上 [有源汇上下界最小流](https://www.luogu.com.cn/article/zn7qhaob)。

## 题目描述

给定有向图 $G=(E,V)$，源点 $s$，汇点 $t$，每条边的容量有上界 $r_i$，和下界 $l_i$。求出是否有一种合法的流的方式满足每条边的流量 $f_i$，满足 $l_i\le f_i\le r_i$。如果有，请求出流的最大值。

## 解决方案

我们的思路是**先找出可行流，在可行流的基础上找最大流**。

### 找出可行流

首先我们从汇点向源点连一条容量为 $+\infty$ 的边。这样将问题转换成无汇源上下界可行流。

因为对于一条有汇源上下界可行流，可以将源点到汇点的流量再从汇点导向源点，这样就相当于无汇源。

跑一遍无汇源上下界网络流。

### 找最大流

删去相较原图新加入的边（包括汇点向源点的连边），在找可行流时的残量网络上跑最大流。就是所说的在可行流的基础上找最大流。

## 证明正确性

为什么在可行流的基础上跑最大流所得的结果使符合条件的？

因为增量网络上的容量是上界减下界，你同时增加 $f$ 的流量，肯定是在上界范围内的。

这样能满足大于等于下界（可行流已满足），小于等于上界（增量网络容量的限制），且流量最大（找不出增广路了）。

## 输出方案

与无汇源上下界可行流类似，一条边的实际流量就是下界加增量网络上的流量。

::::info[代码]

```cpp
#include<cstdio>
#include<queue>
#include<algorithm>
# define inf 1e9
using namespace std;

const int N=1e4+10;
const int M=1e5+10;

struct bian
{
    int data;
    int nex;
    int w;
}e[M];
int s,t,maxn;
int head[N],cnt=1;
int deep[N],cur[N];
int in[N];
queue <int> q;

void read(int &x)
{
    x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
}

void add(int x,int y,int z)
{
    e[++cnt].data=y;  e[cnt].nex=head[x];  e[cnt].w=z;  head[x]=cnt;
    e[++cnt].data=x;  e[cnt].nex=head[y];  e[cnt].w=0;  head[y]=cnt;
}

bool bfs()
{
    for(int i=1;i<=maxn;i++) deep[i]=0;
    deep[s]=1;
    while(!q.empty()) q.pop();
    q.push(s);
    int now;
    while(!q.empty())
    {
        now=q.front();  q.pop();
        for(int i=head[now];i;i=e[i].nex)
        {
            if(!deep[e[i].data]&&e[i].w)
            {
                deep[e[i].data]=deep[now]+1;
                q.push(e[i].data);
                if(e[i].data==t) return true;
            }
        }
    }
    return false;
}

int dfs(int x,int mf)
{
    if(x==t) return mf;
    int sum=0,f;
    for(int i=cur[x];i;i=e[i].nex)
    {
        cur[x]=i;
        if(deep[e[i].data]==deep[x]+1&&e[i].w)
        {
            f=dfs(e[i].data,min(mf,e[i].w));
            e[i].w-=f;  e[i^1].w+=f;
            sum+=f;  mf-=f;
            if(!mf) break;
        }
    }
    if(!sum) deep[x]=0;
    return sum;
}

int dinic()
{
    int ans=0;
    while(bfs())
    {
        // printf("%d\n",ans);
        for(int i=1;i<=maxn;i++) cur[i]=head[i];
        ans+=dfs(s,inf);
    }
    return ans;
}

int main()
{
    int n,m,start,last,x,y,l,r,ans,sum=0;
    read(n);  read(m);  read(start);  read(last);
    for(int i=1;i<=m;i++)
    {
        read(x);  read(y);  read(l);  read(r);
        add(x,y,r-l);
        in[y]+=l;  in[x]-=l;
    }
    add(last,start,inf);
    s=n+1;  t=s+1;  maxn=t;
    for(int i=1;i<=n;i++)
    {
        if(in[i]>0) add(s,i,in[i]),sum+=in[i];
        else if(in[i]<0) add(i,t,-in[i]);
    }
    ans=dinic();
    if(sum!=ans)
    {
        putchar('N');
        return 0;
    }
    ans=e[(m+1)<<1|1].w; //汇点到源点的流量就是源点到汇点的总流量。
    s=start;  t=last;
    for(int i=(m+1)<<1;i<=cnt;i++) e[i].w=0;
    printf("%d\n",ans+dinic());
    return 0;
}
```
::::
