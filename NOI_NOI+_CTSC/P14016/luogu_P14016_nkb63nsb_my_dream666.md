## 前言

[题目传送门](https://www.luogu.com.cn/problem/P14016)。

比较难且复杂的一道计数题。

## 题意简述

一棵以 $1$ 为根的有 $n$ 个点的树，保证子节点的编号比父节点小。求出有多少个 $1\sim n$ 的排列 $p_i$，满足 $p_i$ 是树的拓扑序之一。求出对于所有的 $j$，有多少个合法的 $p$ 满足 $p_j=j$。

$2\le n\le 5\times 10^3$。

:::info{open}
拓扑序为从根节点开始 BFS 得到的序列。
:::

## 前置知识

一棵 $n$ 个节点的树的拓扑序为：

$$
\frac{n!}{\prod_{u}siz_u}
$$

下文令：

$$
w_{u}=\prod_{v\in subtree_{u}}siz_u
$$

## 做法

由于拓扑序从上往下决定，因此考虑自上往下 DP。

令 $f_{u,i}$ 为考虑了除 $u$ 子树外的所有点并考虑了 $u$ 本身，$p_i=u$ 的方案数。

考虑转移到 $u$ 的子节点 $v$。我们需要将 $u$ 子树中除了 $v$ 子树和 $u$ 自身的部分加入到 $p$ 中，即向 $p_i$ 后面插入 $a=siz_u-siz_v-1$ 个点。

---

**先考虑 $a$ 在 $p$ 中的位置。**

转移到 $u$ 时，$p$ 中已经有 $n-siz_u-1$ 个点了，所以 $p_i$ 后面有 $b=n-siz_u-1-i$ 个点。

根据拓扑序的定义，$a$ 个点只能插入到 $p_i$ 后面，所以就是将 $a$ 个点插入到 $b$ 个点中，方案数是：

$$
\begin{aligned}
\binom{a+b}{a}&=\binom{(siz_u-siz_v-1)+(n-siz_u-1-i)}{siz_u-siz_v-1}\\
&=\binom{n-siz_v-i}{siz_u-siz_v-1}
\end{aligned}
$$

---

**再考虑 $a$ 自身的顺序。**

根据前置知识，相当于一棵大小为 $siz_u-siz_v$ 的树的拓扑序，所以方案数是：

$$
\frac{(siz_u-siz_v)!}{w_u}\times w_v\times \frac{siz_u}{siz_u-siz_v}
$$

前面一部分好理解，$\frac{siz_u}{siz_u-siz_v}$ 还是为了补偿公式。

因为 $w_u$ 不仅包含了 $w_v$，还包含了 $siz_u$，但是这里的树的大小是 $siz_u-siz_v$，所以应乘上 $siz_u$ 再除以 $siz_u-siz_v$。

---

因此可以得到完整的转移方程：

$$
\begin{aligned}
f_{v,j}&=\sum_{i=1}^{j-1}f_{u,i}\times \binom{n-siz_v-i}{siz_u-siz_v-1}\times \frac{(siz_u-siz_v)!}{w_u}\times w_v\times \frac{siz_u}{siz_u-siz_v}\\
&=\frac{(siz_u-siz_v-1)!}{w_u}\times w_v\times siz_u\times \sum_{i=1}^{j-1}f_{u,i}\times \binom{n-siz_v-i}{siz_u-siz_v-1}
\end{aligned}
$$

发现 $j$ 和转移方程的内容无关，所以可以用前缀和优化，即：

$$
f_{v,j}=f_{v,j-1}+\frac{(siz_u-siz_v-1)!}{w_u}\times w_v\times siz_u\times f_{u,j-1}\times \binom{n-siz_v-j+1}{siz_u-siz_v-1}
$$

答案就是 $f_{u,u}$ 乘上 $u$ 子树的拓扑序，再乘上在 $p$ 的位置，还是套用前置知识和前面分析的结论得：

$$
ans_u=f_{u,u}\times \frac{siz_u!}{w_u}\times \binom{n-u}{siz_u-1}
$$

时间复杂度为 $\mathcal O(n^2)$。

注意 $\frac{(siz_u-siz_v-1)!}{w_u}\times w_v\times siz_u$ 一定要在计算 $f_{v,j}$ 前存下来，不然会退化成 $\mathcal O(n^2\log p)$，$p$ 为模数。

:::info[code]
```cpp
#include<cstdio>
using namespace std;
const int N=5e3+10;
const int MAXN=5e3;
const int mod=998244353;

struct bian
{
    int data;
    int nex;
}e[N];
int n;
int head[N],fa[N],cnt;
int factorial[N],inv[N];
int prod[N],siz[N],f[N][N];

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

void add(int x,int y)
{
    e[++cnt].data=y;  e[cnt].nex=head[x];  head[x]=cnt;
}

int quick(int x)
{
    int b=mod-2,ans=1;
    while(b)
    {
        if(b&1) ans=1ll*ans*x%mod;
        x=1ll*x*x%mod;
        b>>=1;
    }
    return ans;
}

void init()
{
    factorial[0]=1;
    for(int i=1;i<=MAXN;i++) factorial[i]=1ll*factorial[i-1]*i%mod;
    inv[MAXN]=quick(factorial[MAXN]);
    for(int i=MAXN;i>=1;i--) inv[i-1]=1ll*inv[i]*i%mod;
}

inline int C(int n,int m)
{
    if(n<m) return 0;
    return 1ll*factorial[n]*inv[n-m]%mod*inv[m]%mod;
}

void dfs2(int x)
{
    int v,s,INV=1ll*quick(prod[x])*siz[x]%mod;
    for(int i=head[x];i;i=e[i].nex)
    {
        v=e[i].data;
        s=1ll*factorial[siz[x]-siz[v]-1]*INV%mod*prod[v]%mod;
        for(int j=1;j<=n-siz[v]+1;j++)
            f[v][j]=(1ll*s*f[x][j-1]%mod*C(n-j-siz[v]+1,siz[x]-siz[v]-1)+f[v][j-1])%mod;
        dfs2(e[i].data);
    }
}

int main()
{
    init();
    read(n);
    for(int i=2;i<=n;i++) read(fa[i]),add(fa[i],i);
    int x;
    for(int i=1;i<=n;i++) siz[i]=prod[i]=1;
    for(int i=n;i>=1;i--)
    {
        x=fa[i];
        siz[x]+=siz[i];
        prod[i]=1ll*prod[i]*siz[i]%mod;
        prod[x]=1ll*prod[x]*prod[i]%mod;
    }
    f[1][1]=1;
    dfs2(1);
    for(int i=1;i<=n;i++)
        printf("%d ",1ll*f[i][i]*factorial[siz[i]]%mod*quick(prod[i])%mod*C(n-i,siz[i]-1)%mod);
    return 0;
}
```
:::

## 后记

参考资料：

[P14016 [ICPC 2024 Nanjing R] 拓扑 题解](https://www.luogu.com.cn/article/87xex4uo)。
