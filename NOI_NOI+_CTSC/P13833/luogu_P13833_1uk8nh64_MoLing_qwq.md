很不错的题，需要深入剖析题目的性质。

## $1$

要算的是 $f(a)$ 之和，然而由 $f(a)=\min_{1\le i<j\le n}\{a_i\operatorname{xor} a_j\}$，若存在 $i<j$ 且 $a_i=a_j$，那么 $f(a)=0$ 没有贡献。因此以下可以设 $a_i$ 两两不同。

先来做一些观察。

> 引理 1：若 $a>b>c$，则 $a\operatorname{xor}c>\min\{a\operatorname{xor}b,b\operatorname{xor}c\}$。

设 $a$ 写成二进制为 $\overline{a_na_{n-1}\dots a_1a_0}$，$b,c$ 类似。

去掉 $a,b,c$ 完全相同的前几位不改变 $a\operatorname{xor}c,a\operatorname{xor}b,b\operatorname{xor}c$。因此可以不妨设 $a_n,b_n,c_n$ 不全相同。由 $a\gt b\gt c$ 知 $a_n=1,c_n=0$。

因此当 $b_n=1$ 时 $a\operatorname{xor}b$ 的第 $n$ 位为 $0$，当 $b_n=0$ 时 $b\operatorname{xor}c$ 的第 $n$ 位为 $0$。故 $\min\{a\operatorname{xor}b,b\operatorname{xor}c\}$ 的第 $n$ 位必为 $0$。但 $a\operatorname{xor}c$ 的第 $n$ 位为 $(a_n+c_n)\bmod 2=1$，故 $a\operatorname{xor}c\gt\min\{a\operatorname{xor}b,b\operatorname{xor}c\}$。证毕。

> 推论 1：对于长为 $n$ 的序列 $a$，设 $a$ **从小到大排序**后为 $a'$，则 $\min_{1\le i<j\le n}\{a_i\operatorname{xor} a_j\}=\min_{i=1}^{n-1}\{a'_i\operatorname{xor} a'_{i+1}\}$。

这个推论有助于计算 $f(a)$。

> 性质 2：对于长为 $n$ 的序列 $a$，若 $\max\{a_i\}<2^k$，且 $n>2^{l}$，其中 $k>l$ 为自然数，则 $\min_{1\le i<j\le n}\{a_i\operatorname{xor} a_j\}<2^{k-l}$。

考虑将 $[0,2^k)$ 分成 $2^l$ 段：$[2^{k-l}t,2^{k-l}(t+1))$，其中 $t=0,1,\dots,2^l-1$。由抽屉原理，$a_1,a_2,\dots,a_n$ 中，必有两个元素落在同一个区间中，设为 $a_i,a_j$（$i<j$）。

那么，这两个数在二进制表示下，$2^{k-l}$ 位以及更高位均相同。因此 $a_i\operatorname{xor}a_j\le 2^{k-l-1}+2^{k-l-2}+\dots+2^1+2^0=2^{k-l}-1<2^{k-l}$。证毕。

取最小的 $k$ 和最大的 $l$，结合推论 1 可知本题中 $f(a)$ 是 $O(\dfrac{V}{n})$ 量级的。这促使我们去枚举 $f(a)$ 的值，并对序列 $a$ 计数。

然而钦定 $f(a)$ 并不好——更好的计数方式，当然是，枚举 $k$，求序列 $a$ 的数量，满足 $f(a)\ge k$。

## $2$

设 $a$ 排序后为 $a'$，则 $f(a)=\min_{1\le i<j\le n}\{a'_i\operatorname{xor} a'_j\}$。

对于这种 $\min_{1\le i<j\le n}\{a'_i\operatorname{xor} a'_j\}\ge k$ 的条件，对 $a$ 计数大多采用从小到大枚举 $a_i$，进行**计数 DP**，状态的两个维度一般是当前枚举到第几个元素，以及这个元素的值。不过现在只有 $0\le a_i\le l_i$ 的限制，$a_i$ 的大小关系并不明确。

于是考虑先刻画 $a'$，对它 DP。这时发现固定 $a'$ 时，其对应的 $a$ 的数量是可以计算的。这里为了方便，我们让 $a'$ **从大到小**排序。

> 性质 3：设 $c_i=\sum_{k=1}^n[l_k\ge i]$，则 $a'$ 对应的 $a$ 的数量为 $\prod_{i=1}^n (c_{a'_i}-i+1)$。

考虑按值从大到小依次确定 $a'_i$ 对应哪个 $a_i$。确定到 $a'_i$ 时，有 $c_{a'_i}$ 个位置 $p$，满足 $a_p=a'_i$ 符合 $0\le a_p\le l_p$ 的限制。但是由于 $a'_i$ 是从大到小的，有 $i-1$ 个符合限制的位置已被占用，因此给 $a'_i$ 定位的方案数为 $a'_i-i+1$。

于是由乘法原理，即得性质 3。现在我们可以把 $\prod_{i=1}^n (c_{a'_i}-i+1)$ 设计进 DP 的状态中了。设 $dp_{i,j}$ 为确定 $a'_1,a'_2,\dots,a'_{i}$ 且 $a'_i=j$ 时，所有这样的 $a'$ 的前 $i$ 项 $c_{a'_i}-i+1$ 的乘积之和。

$f(a)\ge k$ 的条件在这里就变成了简单的 $a'_{i-1}\operatorname{xor}a'_i\ge k$。转移时考虑枚举 $a'_i$，注意 $a'$ 从大到小排序，有

$$
dp_{i,j}=(c_j-i+1)\sum_{\color{red}j'>j}[j\operatorname{xor}j'\ge k]dp_{i-1,j'}
$$

边界是 $dp_{1,j}=c_j$。

直接转移状态数是 $O(nV)$，转移数是 $O(nV^2)$。由于枚举了 $k$，而 $f(a)$ 在 $O(\dfrac{V}{n})$ 量级，$k$ 只需枚举到这个量级，因此总复杂度为 $O(V^3)$，期望得分 67。

## $3$

考虑优化。瓶颈在于转移，因此常用的套路是，把 $dp_i$ 这个数组**视为整体**，对所有 $j$ 一起转移，以此加速。如果直接上 01-Trie，对每个 $j$ 以 $O(\log V)$ 进行查询，那么 DP 复杂度变为 $O(nV\log V)$，总复杂度 $O(V^2\log V)$，实现的不太丑则期望得分 86，卡常大师也许可以获得 100。

希望去掉 $\log$。问题变为：给定 $m$ 与 $k$，有长为 $2^m$ 的序列 $x_0,x_1,\dots,x_{2^m-1}$，求 $y_0,y_1,\dots,y_{2^m-1}$，其中 $y_i=\sum_{\color{red}j>i}[i\operatorname{xor} j\ge k]x_j$。要求时间复杂度 $O(2^m)$。

发现直接在 01-Trie 上统计答案，还是会有一些重合的贡献。让我们设计一个巧妙的递归：

- 设问题为 $(m,k,a_{0\dots 2^m-1},b_{0\dots 2^m-1})$。
- 如果 $m=0$ 直接做。
- 如果 $m>0$，考虑折半成 $L=[0,2^{m-1}),R=[2^{m-1},2^m)$ 两段。
- 若 $k<2^{m-1}$，那么 $x$ 的 $L/R$ 段一定可以贡献到 $y$ 的 $R/L$ 段。令 $\forall i\in L/R,y_i\gets y_i+\sum_{j\in R/L}x_j$。接下来只需计算 $x$ 的 $L/R$ 段对 $y$ 的 $L/R$ 段的贡献，递归到 $(m-1,k,a_{0\dots 2^{m-1}-1},b_{0\dots 2^{m-1}-1})$ 以及 $(m-1,k,a_{2^{m-1}\dots 2^m-1},b_{2^{m-1}\dots 2^m-1})$；
- 若 $k\ge 2^{m-1}$，那么 $x$ 的 $L/R$ 段一定**不**可以贡献到 $y$ 的 $L/R$ 段。接下来只需计算 $x$ 的 $L/R$ 段对 $y$ 的 $R/L$ 段的贡献，递归到 $(m-1,k-2^{m-1},a_{0\dots 2^{m-1}-1},b_{2^{m-1}\dots 2^m-1})$ 以及 $(m-1,k-2^{m-1},a_{2^{m-1}\dots 2^m-1},b_{0\dots 2^{m-1}-1})$。

然而有个问题：这样做**没有考虑到 $j>i$ 的限制**。不过可以发现：$\forall i\in L/R,y_i\gets y_i+\sum_{j\in R/L}x_j$ 这一步中，由于 $|L|=|R|$，不难发现 $i$ 的范围和 $j$ 的范围一定是不交的，于是 $j>i$ 恒真或恒假，只需在恒真时计算贡献即可。

计算贡献可以对 $x$ 前缀和，对 $y$ 差分，做到单次 $O(1)$。因此这个递归有复杂度 $T(m)=2T(m-1)+1$，$T(0)=1$，于是 $T(m)=2^{m+1}-1=O(2^m)$，达到了目标。

这样，DP 复杂度为 $O(nV)$，总复杂度 $O(V^2)$，期望得分 100。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 8196
#define V 8192
#define ll long long
#define mod 998244353
int n,ans,mx,k,l,m,c[N],t[N];
int f[N],g[N],sf[N],dg[N];
inline int sumf(int l,int r){
    int s=sf[r];
    if(l){s-=sf[l-1];if(s<0)s+=mod;}
    return s;
}
inline void addg(int l,int r,int d){
    dg[l]+=d;if(dg[l]>=mod)dg[l]-=mod;
    dg[r+1]-=d;if(dg[r+1]<0)dg[r+1]+=mod;
}
void purify(int m,int k,int l1,int l2){
	if(m==0){if(l1>l2)addg(l2,l2,sumf(l1,l1));return;}
    int lf=(1<<(m-1)),lm=l1+lf;
    if(k<lf){
        if(l1+lf>l2)addg(l2,l2+lf-1,sumf(l1+lf,l1+lf+lf-1));
        if(l1>l2+lf)addg(l2+lf,l2+lf+lf-1,sumf(l1,l1+lf-1));
        purify(m-1,k,l1,l2);
        purify(m-1,k,l1+lf,l2+lf);
    }
    else{
        purify(m-1,k-lf,l1,l2+lf);
        purify(m-1,k-lf,l1+lf,l2);
    }
}
void blue(int k){
    sf[0]=f[0];dg[0]=0;
    for(int i=1;i<V;++i){
        sf[i]=sf[i-1]+f[i];
        if(sf[i]>=mod)sf[i]-=mod;
        dg[i]=0;
    }
    purify(13,k,0,0);
    g[0]=dg[0];
    for(int i=1;i<V;++i){
        g[i]=g[i-1]+dg[i];
        if(g[i]>=mod)g[i]-=mod;
    }
}
int calc(int k){
    for(int j=0;j<V;++j)f[j]=c[j];
    for(int i=1;i<n;++i){
        blue(k);
        for(int j=0;j<V;++j)f[j]=((ll)max(c[j]-i,0))*g[j]%mod;
    }
    int res=0;
    for(int j=0;j<V;++j){
        res+=f[j];
        if(res>=mod)res-=mod;
    }
    return res;
}
int main(){
    scanf("%d",&n);
    for(int i=1;i<=n;++i)scanf("%d",&l),++c[l],mx=max(mx,l);
    for(int i=V;i>=1;--i)c[i-1]+=c[i];
    k=0;
    while((1<<k)<=mx)++k;
    l=0;
    while((1<<(l+1))<n)++l;
    if(k<=l)return puts("0"),0;
    m=(1<<(k-l));
    for(int i=0;i<m;++i)t[i]=calc(i);
    for(ll i=0;i<m;++i){
        t[i]-=t[i+1];
        if(t[i]<0)t[i]+=mod;
        ans=(ans+i*t[i])%mod;
    }
    printf("%d\n",ans);
    return 0;
}
```

> 「……  
> 至少此刻我们的心意相连  
> 愿那片纯蓝天空一般高远  
> 因为你是我的骄傲  
> 因为这些话被嘲笑  
> 炽热的心渐渐被失望浇灭  
> 冰凉的脸渐渐拂去融雪  
> 厌恶也好喜欢也好  
> 你什么都无法知道  
> 是多么的幸福又多么遗憾」  
> 我怎会不知你挚爱纯蓝
