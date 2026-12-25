本文同时作为 [P3769](https://www.luogu.com.cn/problem/P3769) 和 [P5621](https://www.luogu.com.cn/problem/P5621) 的题解。

## $0$

四维（带权）LIS（这里，指**不降**子序列）问题是这样的：

> 给定正整数 $n$，给定 $n$ 个五元组 $x_i=(a_i,b_i,c_i,d_i,y_i)$。求一个长度任意的序列 $p$，满足：  
> - $p$ 中的元素均为 $[1,n]$ 中的整数，且互不相同；
> - 对 $i=1,2,\dots,|p|-1$，$a_{p_i}\le a_{p_{i+1}}$，$b_{p_i}\le b_{p_{i+1}}$，$c_{p_i}\le c_{p_{i+1}}$，$d_{p_i}\le d_{p_{i+1}}$；
> - $f(p)=\sum_{i=1}^{|p|}y_{p_i}$ 最小。
> 
> 求出 $f(p)$ 的**最小值**。

对于 P3769，$y_i=-1$；对于 P5621，$y_i\in[-10^9,10^9]$。

本文基于 bitset 给出一个时间 $O(\frac{n^2k}{\omega})$，空间 $O(nk)$ 的算法，其中 $k=4$ 为坐标维数。

bitset 是一种维护 $0/1$ 序列的数据结构，通过将 $\omega=64$ 个 $0/1$ 压入一个 `unsigned long long` 变量中，用整数的位运算快速模拟集合取交、取并、对称差等操作，使时间复杂度除以 $\omega$。

C++ `bitset` 头文件内实现了这个数据结构，不过有时我们也需要手写 bitset 以获得更灵活的功能。以下是一个 `bitset` 的简单实现：

```cpp
template<int n>
struct bitset{
    unsigned long long bit[(n>>6)+4];
    void set(){for(int i=0;i<=(n>>6);++i)bit[i]=(ull)(-1);}
    inline void set(int p){bit[p>>6]|=(1ull<<(p&63));}
    void reset(){for(int i=0;i<=(n>>6);++i)bit[i]=0;}
    inline void reset(int p){bit[p>>6]&=~(1ull<<(p&63));}
    inline int test(int p){return (bit[p>>6]>>(p&63))&1;}
    friend bitset<n> operator&(const bitset<n>&a,const bitset<n>&b){
        bitset<n> c;
        for(int i=0;i<=(n>>6);++i)c.bit[i]=a.bit[i]&b.bit[i];
        return c;
    }
    bitset<n> operator&=(const bitset<n>&o){
        for(int i=0;i<=(n>>6);++i)this->bit[i]&=o.bit[i];
        return *this;
    }
    friend bitset<n> operator|(const bitset<n>&a,const bitset<n>&b){
        bitset<n> c;
        for(int i=0;i<=(n>>6);++i)c.bit[i]=a.bit[i]|b.bit[i];
        return c;
    }
    bitset<n> operator|=(const bitset<n>&o){
        for(int i=0;i<=(n>>6);++i)this->bit[i]|=o.bit[i];
        return *this;
    }
};
```

来到正题。

将 $x_i$ 按 $(a,b,c,d)$ 的字典序排序，那么 LIS 一定可以排序后从前往后取。此时 $a$ 坐标已经有序，考虑 DP，设 $dp_i$ 为仅考虑 $x_1\sim x_i$ 且**必取** $x_i$ 时，$y$ 之和的最小值。转移：

$$
dp_i=\min\{y_i,\min_{1\le j<i,b_j<b_i,c_j<c_i,d_j<d_i}\{dp_j+y_i\}\}
$$

直接做是 $O(n^2k)$。接下来的目标是，给时间复杂度除以一个 $\omega$。

我们要加速 $\min_{1\le j<i,b_j<b_i,c_j<c_i,d_j<d_i}\{dp_j\}$ 的计算，为此，分两步走：

## $1$

求出集合 $\{j\mid j<i,b_j<b_i,c_j<c_i,d_j<d_i\}$，也就是找出所有转移点。

如果可以以 $O(\frac{n}{\omega})$ 的复杂度求出 $\{j\mid j<i\}$、 $\{j\mid b_j<b_i\}$、 $\{j\mid c_j<c_i\}$、 $\{j\mid d_j<d_i\}$，那么再以 $O(\frac{nk}{\omega})$ 的时间复杂度对它们取交，就完成了第一步。

这里以 $\{j\mid j<i\}$ 为例。令 $P_i=\{j\mid j<i\}$，则有递推 $P_i=P_{i-1}\cup\{i-1\}$。然而直接存下来，空间达到 $O(\frac{n^2}{\omega})$，有点大。

为了压缩空间，可以使用分块。设 $B_1$ 为块长，我们只存 $P_{B_1k}$（$k$ 为整数），空间即为 $O(\frac{n^2}{B_1\omega})$。求任意 $P_i$ 时，找到不超过 $i$ 的最大的 $B_1$ 的倍数 $B_1k$，在 $P_{B_1k}$ 的基础上修改 $i-B_1k$ 个单点即可，时间复杂度是：预处理-单次查询 $O(\frac{n^2}{B_1\omega})-O(B_1)$。（以下时间复杂度的书写也采用此格式）

对 $k$ 维坐标尽施此术，加上取交的一步，取 $B_1=\frac{n}{\omega}$，则时间复杂度 $O(nk)-O(\frac{nk}{\omega})$，空间复杂度 $O(nk)$。

## $2$

对任意用 bitset 表示的集合 $S$，求出 $\min_{i\in S}\{dp_i\}$。数组 $dp_i$ 带修。

这是经典题目：[追忆](https://www.luogu.com.cn/problem/P11831)。

在追忆一题中，待求最值的数组 $b$ 是 $1\sim n$ 的排列。此时，为求 $\min_{i\in S} b_i$，我们有如下做法：

> 对值域分块，设块长 $B_2$。预处理 $V_{B_2k}=\{i\mid b_i\le B_2k\}$（$k$ 为整数），时空复杂度 $O(\frac{n^2}{B_2\omega})$；  
> 修改 $b$ 时，对所有 $V_{B_2k}$ 依次作单点修改，复杂度 $O(\frac{n}{B_2})$；  
> 查询 $z=\min_{i\in S}\{b_i\}$ 时，考虑分两步走：
> 1. 求出**小于** $z$ 的最大的 $B_2$ 的倍数，也就是找到最大的 $k$，使 $V_{B_2k}\cap S=\varnothing$。考虑遍历 $S$ 中的元素 $x$，对每个 $x$，找到最大的 $k$ 满足 $x\notin V_{B_2k}$，那么这些 $k$ 的最小值即为所求。  
>    由于 $V_{B_2k}\sube V_{B_2(k+1)}$ 的单调性，这个过程可以写成打擂台式的比较：
>    - 初始令 $k$ 为最大值 $\frac{n}{B_2}$，遍历每个 $x\in S$，不断将 $k$ 减一，直到 $x\notin V_{B_2k}$，最终即得需求的 $k$。
>    
>    可以发现，将单个数 $x$，改为一个子集 $X$，这个打擂台依旧成立：
>    - 将 $S$ 划分为若干个子集 $X_1\sim X_t$。初始令 $k$ 为最大值 $\frac{n}{B_2}$，遍历 $i=1,2,\dots,t$，不断将 $k$ 减一，直到 $X_i\cap V_{B_2k}=\varnothing$，最终即得需求的 $k$。
>
>    可以将 bitset 中的每个 `unsigned long long` 视为一个子集 $X_i$（**需要手写 `bitset`**），检查 $X_i\cap V_{B_2k}=\varnothing$ 就是对应位按位与。这样可以做到本步 $O(\frac{n}{\omega}+\frac{n}{B_2})$。
>  2. 已知 $B_2k\lt z\le B_2(k+1)$，且 $V_{B_2k}\cap S=\varnothing$，求 $z$。$z$ 的含义即为使 $V_z\cap S\neq\varnothing$ 的最小值。  
>   这是容易的，从小到大遍历每个 $z$，第一个满足值 $z$ 在 $b$ 中出现的下标在 $S$ 中出现的 $z$ 即为答案。本步时间复杂度 $O(B_2)$。
>   
> 取 $B_2=\frac{n}{\omega}$，则预处理时空 $O(n)$，单次修改与查询时间复杂度 $O(\frac{n}{\omega})$。

很可惜，这个做法不能直接套用到本题中，原因是

> 第一个满足值 $z$ 在 $b$ 中出现的下标在 $S$ 中出现的 $z$ 即为答案。

在追忆一题中 $b$ 是排列，但本题中 $dp$ 是任意值（P5691 中值域甚至更大），可能出现一个值对应多个下标的情况。这样，P5691 中 $V_i$ 的维护出现困难，而且两题中当同一个值对应过多 $dp$ 中的下标时，时间复杂度失去了保证。

对于时间复杂度的问题，我们采用（类似）带权分块解决。

考虑构建集合序列 $V_i$，当前的 $dp$ 数组排序后为 $(v_i,p_i)$ 的值-下标对（$i=1,2,\dots,t$），其中 $v$ 单调不降。令 $B_2$ 为块长，考虑如下确定分块时值域上的分界线：

- 遍历 $i=1,2,\dots,t$。对于一个 $i$，若 $i=t$，或 $\color{red}v_i\neq v_{i+1}$ 且当前未划分入块的元素个数 $\ge B_2$，则以 $i$ 结尾将当前所有未划分的点分入同一块，此块的值域上界为 $v_i$。

设划分出的值域分块集合为 $V_1,\dots,V_m$，其中元素最大值为 $M_1,M_2,\dots,M_m$。

考虑修改追忆一题的查询过程，以适配本题。只需修改遍历散块的过程（即查询的第二步）：

> 已知 $M_k\lt z\le M_{k+1}$，且 $V_{k}\cap S=\varnothing$，求 $z$。  
> 按 $dp$ 值从小到大遍历满足 $M_k\lt dp_i\le M_{k+1}$ 的**下标** $i$，找到第一个 $i\in S$，则 $z=dp_i$ 即为答案。

然而这么做的时间复杂度是 $O(|V_{k+1}|-|V_k|)$，$V_{k+1}$ 的大小当然可以很大——只要里面有一堆 $dp$ 值为 $M_{k+1}$ 的下标，时间复杂度就不对了。

然而我们其实只需遍历 $M_k\lt dp_i\color{red}\lt\color{normal} M_{k+1}$。这是因为，若遍历完值为 $M_{k+1}-1$ 的下标后仍未找到 $i\in S$ 的下标，那么我们已经知道 $z=M_{k+1}$ 了！

这样，由我们的分块方式，$V_{k+1}$ 中去掉 $dp$ 值为 $M_{k+1}$ 的下标，余下的元素个数是 $O(B_2)$ 的。于是查询的时间复杂度得以保证。

接下来处理修改。由于 $dp$ 值的修改**强制在线**，直接修改 $V_i$ 极为困难。考虑定期重构，设定回合数 $B_3$，每计算 $B_3$ 个 $dp$ 值，我们重新计算所有 $V_i$。查询时，处理完 $V_i$ 的部分，再暴力计算前方邻近 $O(B_3)$ 个 $dp$ 值带来的贡献。

这样带来的时间开销有二，一是 $V_i$ 的预处理复杂度增加，二是暴力算贡献的复杂度为 $O(nB_3)$。

计算重构的代价。每次计算 $V_i$，瓶颈在对 $dp$ 数组排序，排序时间复杂度 $O(n\log n)$，其他部分为 $O(n)$。实际上，考虑相邻两次重构，可以将新增的 $B_3$ 个 $dp$ 值排序，然后与原来的值归并排序，做到排序部分总计 $O(\frac{n^2}{B_3}+n\log B_3)$。重构次数为 $\frac{n}{B_3}$，那么排序与求 $V_i$ 总共只有 $O(\frac{n^2}{B_3}+n\log B_3)$ 的时间。取 $B_3=\sqrt n$，则额外时间开销为 $O(n\sqrt n)$。

综上我们以时间 $O(\frac{n^2k}{\omega})$，空间 $O(nk)$ 解决了问题。实际上，由于空间一般不要求严格线性，$B_1,B_2,B_3$ 还有很大的调整空间。

::::info[Code P5621]

```cpp
#include<cstdio>
#include<vector>
#include<algorithm>
#include<cmath>
using namespace std;
#define ll long long
#define ull unsigned ll
template<int n>
struct bitset{
    unsigned long long bit[(n>>6)+4];
    void set(){for(int i=0;i<=(n>>6);++i)bit[i]=(ull)(-1);}
    inline void set(int p){bit[p>>6]|=(1ull<<(p&63));}
    void reset(){for(int i=0;i<=(n>>6);++i)bit[i]=0;}
    inline void reset(int p){bit[p>>6]&=~(1ull<<(p&63));}
    inline int test(int p){return (bit[p>>6]>>(p&63))&1;}
    friend bitset<n> operator&(const bitset<n>&a,const bitset<n>&b){
        bitset<n> c;
        for(int i=0;i<=(n>>6);++i)c.bit[i]=a.bit[i]&b.bit[i];
        return c;
    }
    bitset<n> operator&=(const bitset<n>&o){
        for(int i=0;i<=(n>>6);++i)this->bit[i]&=o.bit[i];
        return *this;
    }
    friend bitset<n> operator|(const bitset<n>&a,const bitset<n>&b){
        bitset<n> c;
        for(int i=0;i<=(n>>6);++i)c.bit[i]=a.bit[i]|b.bit[i];
        return c;
    }
    bitset<n> operator|=(const bitset<n>&o){
        for(int i=0;i<=(n>>6);++i)this->bit[i]|=o.bit[i];
        return *this;
    }
};
#define N 50004
#define M 228
#define INF 0x3f3f3f3f3f3f3f3fll
int n,a[N],b[N],c[N],d[N],A,B,C,D,X;
ll dp[N];
struct s{int a,b,c,d;ll y;}x[N];
inline bool cmp(const s&x,const s&y){
    if(x.a!=y.a)return x.a<y.a;
    if(x.b!=y.b)return x.b<y.b;
    if(x.c!=y.c)return x.c<y.c;
    return x.d<y.d;
}
bitset<N> bs[M],cs[M],ds[M],bt,ct,dt,qq;
vector<int> bv[M],cv[M],dv[M];
int bc,cc,dc,bm[M],cm[M],dm[M],bl[N],cl[N],dl[N];
void initb(){
    for(int i=1;i<=n;++i)b[i]=x[i].b;
    sort(b+1,b+n+1);
    int cnt=0;
    bc=0,bm[0]=0;
    for(int i=1;i<=n;++i){
        ++cnt;
        if(i==n||(cnt>=X&&b[i]!=b[i+1]))bm[++bc]=b[i],cnt=0;
    }
    for(int i=1;i<=bc;++i)for(int j=bm[i-1]+1;j<=bm[i];++j)bl[j]=i;
    for(int i=1;i<=bc;++i)bs[i].reset();
    for(int i=1;i<=n;++i){
        bs[bl[x[i].b]].set(i);
        if(x[i].b!=bm[bl[x[i].b]])bv[bl[x[i].b]].push_back(i);
    }
    for(int i=1;i<bc;++i)bs[i+1]|=bs[i];
}
void queryb(int r){
    int p=0;
    while(p<bc&&bm[p+1]<=r)++p;
    bt=bs[p];
    for(int i:bv[p+1])if(x[i].b<=r)bt.set(i);
}
void initc(){
    for(int i=1;i<=n;++i)c[i]=x[i].c;
    sort(c+1,c+n+1);
    int cnt=0;
    cc=0,cm[0]=0;
    for(int i=1;i<=n;++i){
        ++cnt;
        if(i==n||(cnt>=X&&c[i]!=c[i+1]))cm[++cc]=c[i],cnt=0;
    }
    for(int i=1;i<=cc;++i)for(int j=cm[i-1]+1;j<=cm[i];++j)cl[j]=i;
    for(int i=1;i<=cc;++i)cs[i].reset();
    for(int i=1;i<=n;++i){
        cs[cl[x[i].c]].set(i);
        if(x[i].c!=cm[cl[x[i].c]])cv[cl[x[i].c]].push_back(i);
    }
    for(int i=1;i<cc;++i)cs[i+1]|=cs[i];
}
void queryc(int r){
    int p=0;
    while(p<cc&&cm[p+1]<=r)++p;
    ct=cs[p];
    for(int i:cv[p+1])if(x[i].c<=r)ct.set(i);
}
void initd(){
    for(int i=1;i<=n;++i)d[i]=x[i].d;
    sort(d+1,d+n+1);
    int cnt=0;
    dc=0,dm[0]=0;
    for(int i=1;i<=n;++i){
        ++cnt;
        if(i==n||(cnt>=X&&d[i]!=d[i+1]))dm[++dc]=d[i],cnt=0;
    }
    for(int i=1;i<=dc;++i)for(int j=dm[i-1]+1;j<=dm[i];++j)dl[j]=i;
    for(int i=1;i<=dc;++i)ds[i].reset();
    for(int i=1;i<=n;++i){
        ds[dl[x[i].d]].set(i);
        if(x[i].d!=dm[dl[x[i].d]])dv[dl[x[i].d]].push_back(i);
    }
    for(int i=1;i<dc;++i)ds[i+1]|=ds[i];
}
void queryd(int r){
    int p=0;
    while(p<dc&&dm[p+1]<=r)++p;
    dt=ds[p];
    for(int i:dv[p+1])if(x[i].d<=r)dt.set(i);
}
bitset<N> as[M];
pair<ll,int> ka[N];int len;
int ac;ll am[N];int ap[N];
void add(vector<pair<ll,int> > v){
    sort(v.begin(),v.end());
    int l=len,r=v.size()-1;
    len+=v.size();
    for(int i=len;i>=1;--i){
        if(r==-1||(l>0&&ka[l]>v[r]))ka[i]=ka[l--];
        else ka[i]=v[r--];
    }
}
void construct(){
    int cnt=0;
    ac=0,am[0]=0,ap[0]=0;
    for(int i=1;i<=len;++i){
        ++cnt;
        if(i==len||(cnt>=X&&ka[i].first!=ka[i+1].first)){
            ++ac;
            ap[ac]=i;
            am[ac]=ka[i].first;
            cnt=0;
        }
    }
    for(int i=1;i<=ac;++i){
        as[i].reset();
        for(int j=ap[i-1]+1;j<=ap[i];++j)as[i].set(ka[j].second);
    }
    for(int i=1;i<ac;++i)as[i+1]|=as[i];
}
int main(){
    scanf("%d",&n);X=sqrt(n);
    for(int i=1;i<=n;++i){
        scanf("%d%d%d%d%lld",&x[i].a,&x[i].b,&x[i].c,&x[i].d,&x[i].y);
        a[i]=x[i].a,b[i]=x[i].b,c[i]=x[i].c,d[i]=x[i].d;
    }
    sort(a+1,a+n+1),A=unique(a+1,a+n+1)-a-1;
    sort(b+1,b+n+1),B=unique(b+1,b+n+1)-b-1;
    sort(c+1,c+n+1),C=unique(c+1,c+n+1)-c-1;
    sort(d+1,d+n+1),D=unique(d+1,d+n+1)-d-1;
    for(int i=1;i<=n;++i){
        x[i].a=lower_bound(a+1,a+A+1,x[i].a)-a;
        x[i].b=lower_bound(b+1,b+B+1,x[i].b)-b;
        x[i].c=lower_bound(c+1,c+C+1,x[i].c)-c;
        x[i].d=lower_bound(d+1,d+D+1,x[i].d)-d;
    }
    sort(x+1,x+n+1,cmp);
    for(int i=1;i<=n;++i)x[i].y=-x[i].y;
    initb(),initc(),initd();
    int lst=0;
    for(int i=1;i<=n;++i){
        dp[i]=x[i].y;
        queryb(x[i].b),queryc(x[i].c),queryd(x[i].d);
        qq=bt&ct&dt;
        int al=ac;
        for(int j=0;j<=(n>>6);++j)while(al&&(as[al].bit[j]&qq.bit[j]))--al;
        if(al<ac){
            dp[i]=min(dp[i],am[al+1]+x[i].y);
            for(int j=ap[al]+1;j<=ap[al+1]&&ka[j].first<am[al+1];++j)
                if(qq.test(ka[j].second)){dp[i]=min(dp[i],ka[j].first+x[i].y);break;}
        }
        for(int j=lst+1;j<i;++j)if(x[j].b<=x[i].b&&x[j].c<=x[i].c&&x[j].d<=x[i].d)
            dp[i]=min(dp[i],dp[j]+x[i].y);
        if(i%X==0){
            vector<pair<ll,int> > v;
            for(int j=lst+1;j<=i;++j)v.push_back({dp[j],j});
            add(v),construct();
            lst=i;
        }
    }
    printf("%lld\n",-*min_element(dp+1,dp+n+1));
    return 0;
}
```

::::
