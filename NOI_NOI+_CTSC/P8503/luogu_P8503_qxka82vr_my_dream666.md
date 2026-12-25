## 前言

[题目传送门](https://www.luogu.com.cn/problem/P8503)，写起来并不容易。

## 做法

不妨先考虑树的情况，树的情况是简单的，直接求出两点距离就好了，答案就是 $\sum\limits_{i=1}^{n-1}dis(i,i+1)$，因为两点之间的最短路径有且仅有一条，写个树剖 LCA 即可。

至于基环树，每次尽可能走最短路一定是更优的，而在基环树上最短路最多只有两条，分别是绕环的两种方向。但可能有些边没有激活，这时就只有一条路径。因此重点考虑环上边的激活情况。

考虑环的处理，这里把子树略去。环只有两种情况：

- $1\to 2\to x\cdots \to n\to 1$。
  
  $x,y$ 之间的最短路只有两种，一种是按编号顺着走，另一种必须经过 $1\to n$。**但 $1\to n$ 这条关键边被激活了，说明环上的所有边均已被激活。**
  因为经过 $n\to 1$ 的前提是经过环上所有边。

  那么只需要关心 $n\to 1$ 这一条边即可。令 $f_{i,0/1}$ 表示时间 $i$，边 $n\to 1$ 是否被激活的最小代价。然后稍稍转移一下即可。

- $1\to 2\cdots \to x$ 和 $1\to n\to n-1\cdots \to x$。
  

  此时有两条关键边，如果 $x-1\to x$ 被激活，说明 $1\to x-1$ 这条路径的边全部被激活；$x+1\to x$ 被激活，说明 $1\to n\to x+1$ 这条路径的边也已经被激活。

  这样 DP 只需要关心两条边即可，记为 $f_{i,0/1,0/1}$。

剩下的就是找环，求基环树两点距离，还有 DP 转移即可。这里详细讲解一下写法，毕竟此题最大难点其实在于代码实现。（TP 开始都写了 9K）

#### 找环

基环树的找环方式因题而异，是大部分基环树题最不好写、最容易写错的一部分：

```cpp
int head[N],cnt=1;  // 从 1 开始，用于判断边的方向
inline void add(int x,int y) {e[++cnt].data=y;  e[cnt].nex=head[x];  head[x]=cnt;}

bool get_cycle(int x,int before)
{
    bool flag=false;  vis[x]=true;
    for(int i=head[x],v;i;i=e[i].nex)
    {
        if((v=e[i].data)==before) continue;
        if(vis[v]||get_cycle(v,x))
        {
            // pos 是分界点，i&1 表示边的方向
            k[++Top]=v;  if(!pos&&!(i&1)) pos=Top;  
            e[i].data=0;  e[i^1].data=0;  flag=true;  // 把环上的边断开，用于后面求出两点距离
        }
    }
    return flag&&x!=k[1];  // x!=k[1] 说明环闭合了，后面的不再是环
}

int main()
{
    for(int i=1;i<=m;i++) read(x,y),add(x,y),add(y,x);
}
```

那么，$k$ 从 $1$ 开始的编号其实是：$1\to n\cdots\to x+1\to x\gets x-1\gets \cdots 2$。

然后将环断成链，方便处理：

```cpp
if(pos)
{
    a[0]=k[pos];  // 注意给左边复制一个分界点
    for(int i=1;i<pos;i++) a[i]=k[pos-i];
    for(int i=pos;i<=Top;i++) a[i]=k[Top+pos-i];
}
else for(int i=0;i<Top;i++) a[i]=k[i+1];
```

效果是将环变成 $x\gets x+1\gets\cdots n\gets 1\to 2\to \cdots \to x-1\to x$。

如果分界点 $x=0$（代码中的 $pos$），说明是第一种环，变成 $1\gets n\gets n-1\gets \cdots \gets2$ 即可。

#### 距离

假设需要求 $u$ 到 $v$ 的距离。

将环上的边断开后，如果 $u,v$ 仍在一棵子树内，套路地求 LCA，然后深度加减一下即可。代码里用了树剖 LCA。

否则，需要计算环上的距离。令 $u,v$ 为其对应环上节点的编号。$s,t$ 为断成链后的数组下标（$s<t$）。那么 $u,v$ 的两个方向的距离分别为 $t-s$ 和 $m-(t-s)$，$m$ 是环的大小。

至于求出 $u$ 对应的环上节点 $v$，可以以每个 $v$ 的子树染色成 $v$，在树剖的时候顺带做一下。钦定分界点 $x$ 的子树染色成 $0$。

#### 动态规划

先考虑第二种环的形态。令 $f_{i,0/1,0/1}$ 表示到了点 $i$，$x\to x+1$ 与 $x-1\to x$ 是否被激活的最小代价。

从 $u$ 到 $v$ 转移需要考虑一些特殊情况。

- $v=x$，即 $t=0$。$u$ 无论从哪个方向都一定能到达 $v$，这和 $f_{i-1}$ 的状态无关。并且无论从哪个方向走都一定会激活一边。

- $u=x$，即 $s=0$。
  
  - 如果 $f_{i-1}$ 没有一边被激活（即 $f_{i-1,0,0}$），显然不合法，因为到达了 $x$ 说明肯定至少激活了一边。
  
  - 如果 $f_{i-1}$ 只有右边被激活，说明 $x$ 一定由 $x-1$ 到达。这时 $s=0$ 会导致计算环上距离错误，因为不经过关键边的路径，只能从 $x-1$ 那边走，所以 $s\gets m$ 才行。

- 至于剩下的情况，$u,v$ 不经过关键边的距离就是 $\lvert s-t\rvert$，不管 $f_{i-1}$ 的状态，均可以直接转移。
  
  如果需要经过关键边，根据 $0/1$ 状态判断是否可以走，而且走了后，两条关键边一定会被激活。

到达 $v$ 后，还可以像样例一样，先去激活关键边，然后走回来。

注意转移要加上原始点到环上点的距离。（代码中的 $dis$）

代码中 $x,y$ 表示 $s,t$，$u,v$ 就是 $i-1,i$，$Top$ 就是 $m$。注释均采用上文的变量。

```cpp
y=color[i];  dis=deep[i-1]+deep[i];
for(int p=0;p<=1;p++)
    for(int q=0;q<=1;q++)
    {
        x=color[i-1];
        if(!x)  // u 在分界点 x 上
        {
            if(!p&&!q) continue;  // 肯定不合法，跳过
            if(!p) x=Top;  // s <- m
        }
        if(!y)  // v 在分界点 x 上
        {
            f[i][p][1]=min(f[i][p][1],f[i-1][p][q]+dis+Top-x);  //环上距离省掉了 -y，因为 y=0
            f[i][1][q]=min(f[i][1][q],f[i-1][p][q]+dis+x);  // 两种方向均可以转移，都至少会激活一条关键边
        }
        else
        {
            f[i][p][q]=min(f[i][p][q],f[i-1][p][q]+dis+Abs(x-y));  // 不经过关键边的转移
            if((x<y&&q)||(x>y&&p)) f[i][1][1]=min(f[i][1][1],f[i-1][p][q]+dis+Top-Abs(x-y));  // 需要经过关键边，判断是否可以转移，走了后，两条关键边一定都被激活
        }
    }
if(y)  // 走到关键边，再走回来
    for(int p=0;p<=1;p++)
    {
        f[i][1][p]=min(f[i][1][p],f[i][0][p]+(y<<1));
        f[i][p][1]=min(f[i][p][1],f[i][p][0]+(Top-y<<1));
    }
printf("%lld\n",sum+(ans=min({f[i][0][0],f[i][0][1],f[i][1][0],f[i][1][1]})));
```

此时还剩第一种环的形态没有考虑，其实可以共用上面的转移（本质上是 $x$ 与节点 $1$ 重合），因为无论左右两边的关键边被激活，都可以转移，因此不影响。

最后贴一份无注释总代码：

:::info[code]

```cpp
#include<cstdio>
#include<cstring>
#include<algorithm>
using namespace std;
typedef long long LL;
const int N=5e5+10;
const int M=20;

struct bian
{
    int data;
    int nex;
}e[N<<1];
int head[N],cnt=1;
int son[N],siz[N],deep[N],fa[N],top[N],color[N];
int k[N],a[N],Top,pos;
LL f[N][2][2];
bool vis[N];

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

void dfs1(int x,int before,int u)
{
    fa[x]=before;  deep[x]=deep[before]+1;  siz[x]=1;  color[x]=u;
    for(int i=head[x],v;i;i=e[i].nex)
    {
        if(!(v=e[i].data)||v==before) continue;
        dfs1(v,x,u);  siz[x]+=siz[v];
        if(siz[v]>siz[son[x]]) son[x]=v;
    }
}

void dfs2(int x,int u)
{
    top[x]=u;
    if(son[x]) dfs2(son[x],u);
    for(int i=head[x],v;i;i=e[i].nex)
        if((v=e[i].data)&&!top[v]) dfs2(v,v);
}

inline int LCA(int x,int y)
{
    while(top[x]!=top[y])
    {
        if(deep[top[x]]<deep[top[y]]) swap(x,y);
        x=fa[top[x]];
    }
    return deep[x]<deep[y]?x:y;
}

inline int Abs(int x) {return x<0?-x:x;}
inline int get_dis(int x,int y) {return deep[x]+deep[y]-(deep[LCA(x,y)]<<1);}

bool get_cycle(int x,int before)
{
    bool flag=false;  vis[x]=true;
    for(int i=head[x],v;i;i=e[i].nex)
    {
        if((v=e[i].data)==before) continue;
        if(vis[v]||get_cycle(v,x))
        {
            k[++Top]=v;  if(!pos&&!(i&1)) pos=Top;
            e[i].data=0;  e[i^1].data=0;  flag=true;
        }
    }
    return flag&&x!=k[1];
}

int main()
{
    int n,x,y;  read(n);  deep[0]=-1;
    for(int i=1;i<=n;i++) read(x,y),add(x,y),add(y,x);
    get_cycle(1,0);  LL sum=0,ans=0,dis;
    if(pos)
    {
        a[0]=k[pos];
        for(int i=1;i<pos;i++) a[i]=k[pos-i];
        for(int i=pos;i<=Top;i++) a[i]=k[Top+pos-i];
    }
    else for(int i=0;i<Top;i++) a[i]=k[i+1];
    for(int i=0;i<Top;i++) dfs1(a[i],0,i),dfs2(a[i],a[i]);
    memset(f,0x3f,sizeof(f));  f[1][0][0]=0;
    f[1][1][0]=color[1]<<1;  f[1][0][1]=(Top-color[1])<<1;  f[1][1][1]=f[1][1][0]+f[1][0][1];
    for(int i=2;i<=n;i++)
    {
        if(color[i]==color[i-1]) printf("%lld\n",ans+(sum+=get_dis(i-1,i))),memcpy(f[i],f[i-1],sizeof(f[i]));
        else
        {
            y=color[i];  dis=deep[i-1]+deep[i];
            for(int p=0;p<=1;p++)
                for(int q=0;q<=1;q++)
                {
                    x=color[i-1];
                    if(!x)
                    {
                        if(!p&&!q) continue;
                        if(!p) x=Top;
                    }
                    if(!y)
                    {
                        f[i][p][1]=min(f[i][p][1],f[i-1][p][q]+dis+Top-x);
                        f[i][1][q]=min(f[i][1][q],f[i-1][p][q]+dis+x);
                    }
                    else
                    {
                        f[i][p][q]=min(f[i][p][q],f[i-1][p][q]+dis+Abs(x-y));
                        if((x<y&&q)||(x>y&&p)) f[i][1][1]=min(f[i][1][1],f[i-1][p][q]+dis+Top-Abs(x-y));
                    }
                }
            if(y)
                for(int p=0;p<=1;p++)
                {
                    f[i][1][p]=min(f[i][1][p],f[i][0][p]+(y<<1));
                    f[i][p][1]=min(f[i][p][1],f[i][p][0]+(Top-y<<1));
                }
            printf("%lld\n",sum+(ans=min({f[i][0][0],f[i][0][1],f[i][1][0],f[i][1][1]})));
        }
    }
    return 0;
}
```

:::
