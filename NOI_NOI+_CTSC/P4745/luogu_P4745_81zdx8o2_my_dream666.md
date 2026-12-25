## 前言

期望喵喵题，[题目传送门](https://www.luogu.com.cn/problem/P4745)。

## 做法

考虑树怎么做，路径是唯一的，根据经典公式，对于边 $u-v$，成功走到令一个点 $v$ 的期望步数是 $deg_u$ 的。然后在树上从 $1$ 直接往下算就没了。

但是此题并不需要用这个公式，考虑直接期望倒推。令 $f_v$ 为从 $n$ 到 $v$ 期望走的步数，那么有公式：

$$
f_u=1+\frac{1}{deg_u}\sum _{v\in son_u} \min(f_u,f_v)
$$

这个是简单的，因为无论怎样必须走一步，因此是 $+1$，然后 $v$ 选择的概率是 $\frac{1}{deg_v}$，如果 $f_v$ 的期望步数大一些，那么此次作废，仍然停留在 $u$ 节点，因此 $\min(f_u,f_v)$。

考虑如何做这个事情，只有 $f_v<f_u$ 的会做有效更新，令这样的 $v$ 有 $cnt_u$ 个，$S$ 为这样的 $v$ 的集合。那么公式变为：

$$
f_{u}=1+\frac{1}{deg_u}\left(\sum_{v\in S}f_v+cnt_u\times f_u\right)
$$

然后变一下可以得到 $f_u$ 的式子：

$$
f_u=\frac{deg_u+\sum_{v\in S}f_v}{cnt_u}
$$

这个可以用小根堆维护每个 $f_v$，从最小的 $f_v$ 开始更新，酷似 Dijkstra 的过程。

:::info[code]

```cpp
#include<cstdio>
#include<queue>
#include<vector>
#include<utility>
#include<algorithm>
# define F first
# define S second
# define pdi pair <double,int>
using namespace std;
typedef long long LL;
const int N=3e5+10;
const LL inf=1e18;

struct bian
{
    int data;
    int nex;
}e[N<<1];
int head[N],cnt;
int deg[N],num[N];
bool vis[N];
double sum[N],dis[N];
priority_queue <pdi,vector<pdi>,greater<pdi>> q;

void read(){}
template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;  char ch=getchar_unlocked();
    while(ch<'0'||ch>'9') ch=getchar_unlocked();
    while(ch>='0'&&ch<='9') {x=x*10+ch-'0';  ch=getchar_unlocked();}
    read(args...);
}

inline void add(int x,int y) {e[++cnt].data=y;  e[cnt].nex=head[x];  head[x]=cnt;}

void dij(int n)
{
    dis[n]=0;  q.push({0,n});  int now;
    while(!q.empty())
    {
        now=q.top().S;  q.pop();
        if(vis[now]) continue;
        vis[now]=true;
        for(int i=head[now],v;i;i=e[i].nex)
        {
            if(vis[v=e[i].data]) continue; 
            sum[v]+=dis[now];  num[v]++;  dis[v]=(deg[v]+sum[v])/num[v];  q.push({dis[v],v});
        }
    }
}

int main()
{
    int n,m,x,y;  read(n,m);
    for(int i=1;i<=m;i++) read(x,y),add(x,y),add(y,x),deg[x]++,deg[y]++;
    dij(n);  printf("%.9lf\n",dis[1]);
    return 0;
}
```

:::

### 带权

模拟赛搬这题是带权的，即在 $u$ 选择一次，需要花费 $a_u$ 的代价，需要最小化代价和。

其实做法一模一样，就是将 $+1$ 改成 $+a_i$，最后可以得到：

$$
f_u=\frac{deg_u\times a_u+\sum_{v\in S}f_v}{cnt_u}
$$

也是 Dijkstra 的过程直接做就行了：

:::info[code]

```cpp
#include<cstdio>
#include<queue>
#include<vector>
#include<utility>
#include<algorithm>
# define F first
# define S second
# define pdi pair <double,int>
using namespace std;
typedef long long LL;
const int N=2e5+10;
const LL inf=1e18;

struct bian
{
    int data;
    int nex;
}e[N<<1];
int head[N],cnt;
int deg[N],num[N];
LL a[N];
bool vis[N];
double sum[N],dis[N];
priority_queue <pdi,vector<pdi>,greater<pdi>> q;

void read(){}
template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;  char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') {x=x*10+ch-'0';  ch=getchar();}
    read(args...);
}

inline void add(int x,int y) {e[++cnt].data=y;  e[cnt].nex=head[x];  head[x]=cnt;}

void dij(int n)
{
    dis[n]=0;  q.push({0,n});  int now;
    while(!q.empty())
    {
        now=q.top().S;  q.pop();
        if(vis[now]) continue;
        vis[now]=true;
        for(int i=head[now],v;i;i=e[i].nex)
        {
            if(vis[v=e[i].data]) continue; 
            sum[v]+=dis[now];  num[v]++;  dis[v]=(a[v]*deg[v]+sum[v])/num[v];  q.push({dis[v],v});
        }
    }
}

int main()
{
    freopen("redraw3.in","r",stdin);
    freopen("redraw.out","w",stdout);
    int n,m,x,y;  read(n,m);
    for(int i=1;i<=n;i++) read(a[i]);
    for(int i=1;i<=m;i++) read(x,y),add(x,y),add(y,x),deg[x]++,deg[y]++;
    dij(n);  printf("%.9lf\n",dis[1]);
    return 0;
}
```

:::
