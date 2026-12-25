## Description
[原题链接](https://www.luogu.com.cn/problem/P11220)。

[更好的浏览体验](https://www.luogu.com.cn/article/fukmqcf0)。

-----

## Solution

题目给出了“$n$ 最大为 $3\times10^5$”这个重要信息。

发现 $3\times10^5$ 的三进制表示只有 $12$ 位，考虑如何运用这个信息。

考虑建图。

发现题目所述与圆方树的性质很像，用 tarjan 跑出圆方树。

思考需要在圆方树上维护什么信息。

对于每个点，我们维护以下三个信息：

- $sum_t$ 表示若有一条以节点 $t$ 为结尾的序列 $c$，它的总贡献。

- $ssum_t$ 表示对于以节点 $t$ 为根的**整棵子树的总贡献**。

- $sumson_t$ 表示对于节点 $t$ 的所有儿子，它们的 $ssum$ 之和。

维护 $sumson$ 数组是容易的，考虑如何维护 $sum$ 数组和 $ssum$ 数组。

对 $sum_t$ 有贡献的情况可以分为两种：

- 有一条以 $t$ 为端点的路径，贡献为 $size_t\times2$。
- 有一条以 $t$ 为 $lca$ 的路径，贡献为 $\sum_{i=1}^d (size_t-size_{son_i}-1)\times size_i$，其中 $d$ 为 $t$ 儿子的数量。

考虑计算 $ssum_t$：

- 如果 $t$ 为圆点，那么 $t$ 点的所有儿子对其都有贡献，$ssum_t=(\sum_{i=1}^d ssum_{son_i})+sum_t$。

- 如果 $t$ 为方点，那么位于同一个点双内的点均无贡献，$ssum_t=(\sum_{i=1}^d sumson_{son_i})+sum_t$。

预处理是 $O(n)$ 的，考虑计算答案。

由于这棵树的高度较低（本题中不会超过 $23$），考虑对每一个圆点暴力往上跳，计算答案。

对于当前跳到的点，我们考虑两部分的贡献：

- 当前点的贡献。
- 兄弟节点的贡献。

有了预处理好的数组，这部分的计算是容易的。

总时间复杂度 $O(n\log_3n)$，可以通过本题。

这个做法的常数较小，还有一个 $O(n)$ 的换根 dp 做法，实现起来较为复杂，常数较大。

std 是 $O(n\log_3 n)$ 的。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

namespace fastio {
const int MAXBUF = 1 << 23;
char buf[MAXBUF], *p1 = buf, *p2 = buf;
char pbuf[MAXBUF], *pp = pbuf;
inline char getc() { return (p1 == p2) && (p2 = (p1 = buf) + fread(buf, 1, MAXBUF, stdin)), p1 == p2 ? EOF : *p1++; }
inline void putc(char c) { (pp == pbuf + MAXBUF) && (fwrite(pbuf, 1, MAXBUF, stdout), pp = pbuf), *pp++ = c; }
inline void print_final() { fwrite(pbuf, 1, pp - pbuf, stdout), pp = pbuf; }
} // namespace fastio
using fastio::getc; using fastio::putc; using fastio::print_final;
template <class _Tp>
inline _Tp& read(_Tp& x) {
  bool sign = 0;
  char ch = getc();
  for (; !isdigit(ch); ch = getc()) sign |= (ch == '-');
  for (x = 0; isdigit(ch); ch = getc()) x = x * 10 + (ch ^ 48);
  return sign ? (x = -x) : x;
}
template <class _Tp>
inline void write(_Tp x) {
  if (x > 9) write(x / 10);
  putc((x % 10) ^ 48);
}

int n,w,cnt;
vector<int> G[300005],T[600005];
int dfn[600005],low[600005],dfc;
int stk[600005],tp;

void tarjan(int u)
{
    low[u]=dfn[u]=++dfc;               
    stk[++tp]=u;                         
    for(int v:G[u])
    {                   
        if(!dfn[v])
        {                      
            tarjan(v);                       
            low[u]=min(low[u],low[v]); 
            if (low[v]==dfn[u])
            {  
                ++cnt;     
                for(int x=0;x!=v;--tp)
                {
                    x=stk[tp];
                    T[cnt].push_back(x);
                    T[x].push_back(cnt);
                }
                T[cnt].push_back(u);
                T[u].push_back(cnt);
            }
        }
        else low[u]=min(low[u],dfn[v]); 
    }
}

int siz[600005];
int fa[600005];
int sum[600005];
int ssum[600005];
int sumson[600005];
int dep[600005];

void dfs(int t,int pr)
{
    if(t>n) siz[t]=0;
    else siz[t]=1;
    dep[t]=dep[pr]+1;
    fa[t]=pr;
    for(int to:T[t])
    {
        if(to==pr) continue;
        dfs(to,t);
        siz[t]+=siz[to];
    }
}

void dfs2(int t,int pr)
{
    int d=siz[t];
    if(t<=n)
    {
        sum[t]+=(siz[t]-1)*2;
        d--;
    }
    for(int to:T[t])
    {
        if(to==pr) continue;
        sum[t]+=(d-siz[to])*siz[to];
        dfs2(to,t);
        if(to<=n) ssum[t]+=ssum[to];
        else ssum[t]+=sumson[to];
        sumson[t]+=ssum[to];
    }
    ssum[t]+=sum[t];
}

int Len(int t)
{
    int cnt=0;
    while(t)
    {
        cnt++;
        t/=3;
    }
    return cnt;
}

void work(int t)
{
    int u=n+1-siz[t];
    int p=siz[t]-1;
    int ans=u*p*2+u*2;
    ans+=ssum[t];
    int pr=t;
    int nw=fa[t];
    while(pr!=nw)
    {
        int d1=n+1-siz[nw];
        int d2=siz[nw]-(nw<=n)-siz[pr];
        if(nw<=n) ans+=d1*d2*2;
        if(nw<=n) ans+=d1*2;
        ans+=sumson[nw]-ssum[pr];
        if(nw<=n) ans+=sum[nw]-(siz[nw]-1)*2-(siz[pr]*(siz[nw]-siz[pr]-1))*2;
        if(nw<=n) ans+=(siz[nw]-siz[pr]-1)*2;
        pr=nw;
        nw=fa[nw];
    }
    write(ans);
    putc('\n');
}

signed main()
{
    read(n);
    read(w);
    cnt=n;
    int pre=1;
    for(int i=1;i<=n;i++)
    {
        G[i].push_back(i/3);
        G[i/3].push_back(i);
        if(i<=w)
        {
            int u=i%3;
            int d=i/3;
            int op=Len(i);
            int kl=pow(3,op-1)*u+d;
            if(kl>n) continue;
            if(kl/3==i||i/3==kl) continue;
            if(kl==i) continue;
            G[i].push_back(kl);
            G[kl].push_back(i);
        }
    }
    int opu=0;
    tarjan(opu);
    dfs(opu,opu);
    dfs2(opu,opu);
    for(int i=0;i<=n;i++)
    {
        work(i);
    }
    print_final();
    return 0;
}
```
