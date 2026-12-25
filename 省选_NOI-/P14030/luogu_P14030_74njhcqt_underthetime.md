被创飞了😭😭😭

## 题意

给定长度为 $n$ 的整数序列 $a$，构造 $1\sim n$ 的排列 $p$，满足以下条件：

- 对于无向图 $G=(\{1,2,\cdots,n\},E)$ 其中 $(i,j)\in E$ 当且仅当 $i<j, p_i>p_j$，$G$ 是连通图；
- 在满足上一条条件的情况下，定义边 $(i,j)$ 的边权为 $a_j$（$i<j$），则 $p$ 对应的 $G$ 边权之和最大。

求最大边权之和，以及对应的任意一个 $p$。

多测，$\sum n\le 2\times 10^5$。重要的两个特殊性质：

- A：$\forall i,a_i\ge0$；
- B：$\forall i,a_i<0$。

## 做法

$G$ 相当于把 $p$ 里所有逆序对进行连边，于是对于一个连通的 $G$，点 $u$ 对答案的贡献就是在排列 $p$ 中，以 $u$ 为第二项的逆序对数量乘上 $a_u$。**之后的论述中，我们认为** $\bold 0$ **属于正数**。

对于特殊性质 A，由于权值全是正的，因此可以构造 $p=(n,n-1,\cdots,1)$，对于每个 $i$，第 $i$ 项的逆序对数量都取到最大值 $i-1$ 个。这说明了，让对于序列 $a$ 中的正数尽可能吃满贡献可以使这些位置上的 $p$ 单调下降。

对于特殊性质 B，权值全是负的，因此我们希望连的边越少越好。不妨考虑树的结构，对于所有 $1\le i<n$ 连恰好一条边 $(i,j)$ 满足 $j>i$，这样一定能连出一棵树；在此基础上由于边权只和 $a_j$ 有关，因此 $i$ 一定尽可能连 $a$ 上 $[i+1,n]$ 的后缀最大值。于是我们得到了一个答案的上界：
$$
\sum_{i=1}^{n-1}\max_{j\in[i+1,n]}a_j
$$

> ### 为什么这是答案的上界
>
> 对于任意一个排列 $p$ 得到的**连通**图 $G$，取 $G$ 的一个生成树 $T=(\{1,2,\cdots,n\},E')$。考察 $p$ 的 $n-1$ 条分界线，第 $i$ 条分界线将 $p$ 分为 $[1,i]$ 和 $[i+1,n]$ 两部分。
>
> - 关键性质：存在一个树边、分界线之间的完美匹配，使得 $\forall (u,v)\in E'$，都跨越其分配到的分界线。证明考虑构造二分图后使用 Hall 定理即可。
>
> 那么对于每条分界线都可以恰好分配到一条跨越它的树边，而这条树边的权值至多是 $a$ 序列以分界线后为开头的后缀最大值。设边 $(u,v)$ 的权值为 $w(u,v)$，因此：
> $$
> \boxed{\forall G=(V,E),\sum_{(u,v)\in E}w(u,v)\le\sum_{(u,v)\in E'\subseteq E}w(u,v)\le \sum_{i=1}^{n-1}\max_{j\in[i+1,n]}a_j}
> $$

接下来考虑这个上界如何达到。考察所有后缀最大值的位置：

![](https://cdn.luogu.com.cn/upload/image_hosting/nnubvq9s.webp)

对于其中的一个后缀最大值 $x_{k+1}$，它会管辖 $[x_k+1,x_{k+1}]$ 这样一个段，对于所有 $j\in(x_k,x_{k+1}]$ 都要有边 $(j,x_{k+1})$。我们考虑这么一个结构：

![](https://cdn.luogu.com.cn/upload/image_hosting/2n744cc1.webp)

也就是说，令 $p_{x_k+1}\sim p_{x_{k+1}-1}$ 单调上升，并且 $p_{x_{k+1}}<p_{x_k+1}$，这样每个 $j$（蓝点）都会连 $(j,x_{k+1})$。以及，为了不让这些蓝点连向 $x_{k+1}$ 以后的位置，我们令靠前的段的蓝点的 $p$ 小于靠后的段的蓝点的 $p$。大概长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/6tgyrhzm.webp)

现在还要解决段与段之间的问题，可以发现按照答案的式子，除了第一个一个红点，每个红点还要向前连一条边。考虑利用一下这条边。对于图中属于不同段的两个点 $x,y$（分别是两个段在 $p$ 上的最大值和最小值），考虑**交换** $\bold{p_x}$ **与** $\bold{p_y}$ **的值**，变成这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/5ds7zc3q.webp)

这样多连了一条权值为 $a_y$ 的橙色边，并且连通了前后两段。我们从右到左（当段长均为 $1$ 的时候从左往右交换会有问题），对每个相邻的段都进行这样的操作即可。至此我们完成了特殊性质 B，也得到了处理连续负数段的方法。

对于原题，不妨先考察 $a_n$。若 $a_n\ge0$ 则令 $p_n=1$ 一定不亏，并且可以直接连通整个图，这样对于 $1\sim n-1$ 就都不用管连通性了。于是可以这样构造：对于 $a_1\sim a_{n-1}$ 中是正数的位置 $f_1,f_2,\cdot,f_k$，令 $p_{f_i}=k-i+2$；对剩余的负数位置 $g_1,g_2,\cdots,g_{n-k-1}$，令 $p_{g_i}=k+i+1$。这样所有正数位置吃满逆序对，所有负数位置无任何逆序对，达到最优解。

若 $a_n<0$，我们找到这个极长负数连续段 $[l,n]$（满足 $a_l\sim a_n$ 都是负数），若 $l=1$ 则退化到特殊性质 B，否则对于 $[1,l-1]$ 的部分仍模仿 $a_n\ge 0$ 的形式构造排列（这部分涉及排列值域 $[1,l-1]$），对于 $[l,n]$ 的部分模仿特殊性质 B（这部分涉及排列值域 $[l,n]$）；最后找到 $[1,l-1]$ 中 $p_i=l-1$ 的 $i$ 和 $[l,n]$ 中 $a_j$ 最大的 $j$，交换 $p_i,p_j$ 就在不影响两部分内部结构的情况下，将两部分连通了。

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
typedef long long ll;
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
const int maxn=1e5+5;
int T,n,a[maxn],p[maxn],q[maxn],x[maxn],k;
bool MemoryED;int main(){
    for(scanf("%d",&T);T--;){
        scanf("%d",&n);for(int i=1;i<=n;i++)scanf("%d",&a[i]);
        int l=0,v;for(int i=n;i;i--)if(a[i]>=0){l=i;break;}
        ll ans=0ll;if(l<n){
            k=0;int mx=-inf;for(int i=n;i>l;i--){
                if(i<n)ans+=mx;
                if(a[i]>mx)mx=a[i],x[++k]=i;
            }if(l)ans+=mx;
            reverse(x+1,x+k+1),x[0]=v=l;
            for(int o=1;o<=k;o++){
                p[x[o]]=++v;
                for(int i=x[o-1]+1;i<x[o];i++)p[i]=++v;
            }for(int o=k-1;o>0;o--)swap(p[x[o]==x[o-1]+1?x[o]:x[o]-1],p[x[o+1]]);
            for(int i=l+1;i<=n;i++)q[p[i]]=i;
        }v=1;for(int i=l;i;i--)if(a[i]>=0)q[p[i]=v++]=i,ans+=1ll*a[i]*(i-1);
        for(int i=1;i<=l;i++)if(a[i]<0)q[p[i]=v++]=i;
        if(l&&l<n)swap(p[q[l]],p[x[1]]);printf("%lld\n",ans);
        for(int i=1;i<=n;i++)printf("%d%c",p[i]," \n"[i==n]);
    }
    return 0;
}
```
