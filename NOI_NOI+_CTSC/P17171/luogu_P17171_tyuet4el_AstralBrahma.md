# 题解

首先考虑如何计算一个固定排列 $A$ 的 $cnt(A)$。

我们考虑对冒泡过程进行转化，对于排列 $B$，我们从左到右进行一轮冒泡操作。考虑将整个过程理解为：始终维护一个当前正在向右移动的数。

记最开始 $x_1=B_1$，在处理位置 $i$ 时，我们比较 $x_i$ 与 $B_{i+1}$，较小的数会留在位置 $i$，较大的数会继续向右移动。因此有 $A_i=\min(x_i,B_{i+1})$，以及 $x_{i+1}=\max(x_i,B_{i+1})$，最后有 $A_N=x_N$。

注意到，在这个过程中，最大的数 $N$ 一定会不断向右移动，最终到达最后一个位置。因此，若有 $A_N\ne N$，那么一定不存在任何排列 $B$ 满足 $f(B)=A$，即 $cnt(A)=0$，下面只需要考虑 $A_N=N$ 即可。

我们考虑去计算一个排列的原像数量，考虑从右向左还原整个冒泡过程，假设当前从右侧传回来的数为 $x_{i+1}$，在正向操作中，我们有 $A_i=\min(x_i,B_{i+1})$，$x_{i+1}=\max(x_i,B_{i+1})$，因此，集合 $\{x_i,B_{i+1}\}$ 一定等于 $\{A_i,x_{i+1}\}$，于是有两种可能：

1. $x_i=A_i,\ B_{i+1}=x_{i+1}$
2. $x_i=x_{i+1},\ B_{i+1}=A_i$

很显然第二种情况总是可以选择，因为向左传递的数仍然为原来的 $x_{i+1}$。

考虑第一种情况。

若令 $x_i=A_i$，那么接下来继续向左还原时，必须保证 $A_j<A_i$ 其中 $1\le j<i$，否则，若存在某个 $A_j>A_i$，那么在处理位置 $j$ 时，就不可能满足 $A_j=\min(x_j,B_{j+1})$，因为此时向左传递的数不超过 $A_i$，因此，第一种选择合法当且仅当 $A_i=\max_{1\le j\le i}A_j$，也就是说，$A_i$ 必须是一个前缀最大值。

我们记：

$$\text{rec}(A)=\sum_{i=1}^{N-1}\left[A_i=\max_{1\le j\le i}A_j\right]$$

对于每一个前缀最大值位置，我们都可以独立选择：

* 让 $A_i$ 成为继续向左传递的数；
* 仍然让原来的数继续向左传递。

因此，很显然有：$cnt(A)=2^{\text{rec}(A)}$。

综上，有：

$$
\boxed{
cnt(A)=
\begin{cases}
0&A_N\ne N\\
2^{\text{rec}(A)}&A_N=N
\end{cases}
}
$$

注意到，当 $A_N=N$ 时，前 $N-1$ 个数中至少存在一个前缀最大值，所以正的 $cnt(A)$ 最小为 $2$，不可能等于 $1$。

---

考虑如何转换 $cnt(A)$ 的限制，我们现在要求的是 $L\le cnt(A)\le R$，对于 $cnt(A)>0$ 的情况，需要满足，$L\le 2^{\text{rec}(A)}\le R$，由于 $2^k$ 关于 $k$ 单调递增，所以合法的 $k$ 一定构成一个连续区间。

记这个区间为 $K_L\le k\le K_R$，也就是说 $K_L=\min\{k\ge 1\mid L\le 2^k\le R\}$，$K_R=\max\{k\ge 1\mid L\le 2^k\le R\}$。

由于 $R\le 10^{18}<2^{60}$，所以只需要考虑 $k\le 59$ 即可，因此，正的 $cnt(A)$ 部分转化成了“统计满足 $A_N=N$，且前 $N-1$ 个数中前缀最大值数量位于 $[K_L,K_R]$ 的排列数量”。

下面考虑字典序统计。

假设我们已经确定了排列前面的一部分，并且当前：

* 已经出现的最大值为 $m$；
* 已经出现了 $c$ 个前缀最大值；
* 前 $N-1$ 个位置中还有 $s$ 个位置没有填写；
* 剩余数字中有 $b$ 个数字大于 $m$。

注意到，剩余数字中所有不大于 $m$ 的数字，都不可能成为新的前缀最大值，因此，后续新增的前缀最大值只与这 $b$ 个大于 $m$ 的数字的相对顺序有关，考虑将这 $b$ 个数字单独取出，若它们的相对排列中恰好有 $t$ 个前缀最大值，那么整个后缀中也恰好会新增 $t$ 个前缀最大值。

记第一类无符号斯特林数为 $\left[{n\atop k}\right]$，它还有一个等价的组合意义 $\left[{n\atop k}\right]$，表示长度为 $n$ 的排列中，恰好有 $k$ 个前缀最大值的排列数量，其递推式为：$\left[{n\atop k}\right]=\left[{n-1\atop k-1}\right]+(n-1)\left[{n-1\atop k}\right]$。

考虑在一个长度为 $n-1$ 的排列中插入最小值，若插在第一个位置，它会新增一个前缀最大值；否则它不会成为前缀最大值，也不会影响原有的前缀最大值，因此上述递推成立。

回到原问题，我们先选择这 $b$ 个较大数字在后缀 $s$ 个位置中的位置，方案数为 $\binom{s}{b}$，较小的 $s-b$ 个数字可以任意排列，方案数为 $(s-b)!$，较大的 $b$ 个数字恰好产生 $t$ 个前缀最大值的方案数为 $\left[{b\atop t}\right]$，因此总方案数为 $\binom{s}{b}(s-b)!\left[{b\atop t}\right]$，化简得到 $\binom{s}{b}(s-b)!=\frac{s!}{b!}$，所以有：

$$\boxed{G(s,b,t)=\frac{s!}{b!}\left[{b\atop t}\right]}$$

表示固定当前前缀后，后续恰好新增 $t$ 个前缀最大值的方案数，于是，若当前已经有 $c$ 个前缀最大值，后续合法方案数为：

$$
\frac{s!}{b!}
\sum_{t=K_L-c}^{K_R-c}
\left[{b\atop t}\right]
$$

然后考虑如何处理字符串的上界，定义 $F(X)$，表示满足以下条件的排列 $A$ 的数量：

1. $A\le_{\mathrm{lex}}X$
2. $A_N=N$
3. $K_L\le\text{rec}(A)\le K_R$

那么正的 $cnt(A)$ 对答案的贡献为 $F(Q)-F(P)+[\text{P}]$，其中 $[\text{P}]$ 表示若 $P$ 满足条件，则为 $1$，反之则为 $0$。

考虑从左到右扫描排列 $X$，假设前 $i-1$ 个位置都与 $X$ 相同，现在考虑第一个不同的位置 $i$，我们需要选择一个未使用的数 $x$，满足 $x<X_i$。

我们设在选择 $x$ 之前：

* 当前最大值为 $m$；
* 已经出现了 $c$ 个前缀最大值；
* 剩余未使用数字中，大于 $m$ 的数字数量为 $B$；
* 选择 $x$ 后还有 $s=N-1-i$ 个位置。

分两种情况讨论。

> **情况一：$x\le m$**
> 
> 此时 $x$ 不会成为新的前缀最大值。
> 
> 选择 $x$ 后：
> 
> * 当前最大值仍然为 $m$；
> * 前缀最大值数量仍然为 $c$；
> * 剩余数字中大于 $m$ 的数字数量仍然为 $B$。
> 
> 因此所有满足 $x<X_i$ 且 $x\le m$ 的候选数，其后缀方案数完全相同。
> 
> 设这样的候选数数量为 $d$，那么这一部分的贡献为：
> 
> $$
> d\cdot s!
> \sum_{t=K_L-c}^{K_R-c}
> \frac{1}{B!}
> \left[{B\atop t}\right]
> $$
> 
> 很显然候选数数量可以使用 BIT 查询。

> **情况二：$x>m$**
> 
> 此时 $x$ 会成为一个新的前缀最大值，于是前缀最大值数量变为 $c+1$。
> 
> 设所有满足 $m<x<X_i$ 的未使用数字共有 $d$ 个，并按照从小到大的顺序记为 $x_1<x_2<\cdots<x_d$，选择 $x_j$ 后，剩余数字中大于 $x_j$ 的数字数量为 $B-j$。
> 
> 因此，这些候选数对应的 $b$ 构成连续区间 $B-d,B-d+1,\cdots,B-1$。
> 
> 这一部分的贡献为：
> 
> $$
> s!
> \sum_{b=B-d}^{B-1}
> \sum_{t=K_L-c-1}^{K_R-c-1}
> \frac{1}{b!}
> \left[{b\atop t}\right]
> $$
> 
> 于是我们需要快速计算一个二维矩形和。

考虑这个二维矩阵和怎么处理，很显然我们可以二维前缀和优化，考虑预处理 $S_{b,k}=\sum_{i=0}^{b}\sum_{j=0}^{k}\frac{1}{i!}\left[{i\atop j}\right]$，那么对于任意区间 $l\le b\le r$，$x\le t\le y$，很显然可以通过二维前缀和在 $\cal O(1)$ 的时间内计算 $\sum_{b=l}^{r}\sum_{t=x}^{y}\frac{1}{b!}\left[{b\atop t}\right]$，每一个位置只需要进行常数次二维前缀和查询，以及常数次树状数组查询。

因此计算一次 $F(X)$ 的复杂度为 $\mathcal O(N\log N)$，预处理第一类无符号斯特林数及二维前缀和的复杂度为 $\mathcal O(N\log R)$。

---

注意到一个问题，上面的统计只处理了 $cnt(A)>0$ 的情况，若 $L=0$，那么所有满足 $A_N\ne N$ 的排列也需要计入答案，因为它们的 $cnt(A)=0$。

定义 $H(X)$ 表示所有满足 $A\le_{\mathrm{lex}}X$ 的排列数量，

这个值可以直接使用康托展开计算，有：

$$H(X)=1+\sum_{i=1}^{N}d_i(N-i)!$$

其中 $d_i$ 表示位置 $i$ 时，尚未使用且小于 $X_i$ 的数字数量。

再定义 $E(X)$ 表示满足 $A\le_{\mathrm{lex}}X$ 且 $A_N=N$ 的排列数量。计算 $E(X)$ 时，只需要扫描前 $N-1$ 个位置。若在位置 $i$ 选择一个小于 $X_i$ 的未使用数字，那么剩余前 $N-1$ 个位置可以任意排列，方案数为 $(N-1-i)!$，因此，有 $Z(X)=H(X)-E(X)$ 就是满足 $A\le_{\mathrm{lex}}X$ 且 $A_N\ne N$ 的排列数量。

当 $L=0$ 时，零原像部分的答案为 $Z(Q)-Z(P)+[P_N\ne N]$。

将其与正原像部分相加即可。

---

注意到上述的有些部分，并没有详细的证明，其实手玩一下，也可以玩出来，下面针对每一个引理，做出简短的证明。

:::info[引理一]

若 $A_N\ne N$，则 $cnt(A)=0$。

**证明**

在一轮从左到右的冒泡过程中，最大值 $N$ 每次与右侧数字比较时，都会向右移动，因此操作结束后，$N$ 一定出现在最后一个位置，即 $f(B)_N=N$，所以当 $A_N\ne N$ 时，不存在满足 $f(B)=A$ 的排列 $B$。

引理得证。
:::

:::info[引理二]

当 $A_N=N$ 时，有 $cnt(A)=2^{\text{rec}(A)}$

**证明**

我们考虑从右向左还原冒泡过程，在位置 $i$，总可以选择令原来的传递值继续向左传递。另一种选择是令 $A_i$ 成为新的传递值，这要求 $A_j<A_i$ 其中 $1\le j<i$。也就是说，只有当前缀位置 $i$ 是前缀最大值时，才可以进行这种选择。所以说，每一个前缀最大值位置都有两种独立选择，其他位置只有一种选择。所以原像数量为 $2^{\text{rec}(A)}$

引理得证。

:::

:::info[引理三]

固定一个前缀后，若剩余 $s$ 个数字中有 $b$ 个大于当前最大值，那么后续恰好新增 $t$ 个前缀最大值的方案数为 $\frac{s!}{b!}\left[{b\atop t}\right]$。

**证明**

很显然，后续新增的前缀最大值只由这 $b$ 个较大数字决定，所以说选择它们所在的位置有 $\binom{s}{b}$ 种方案。较小数字任意排列有 $(s-b)!$ 种方案。较大数字恰好有 $t$ 个前缀最大值的排列数量为 $\left[{b\atop t}\right]$，因此总方案数为 $\binom{s}{b}(s-b)!\left[{b\atop t}\right]=\frac{s!}{b!}
\left[{b\atop t}\right]$

引理得证。

:::
简单说明一下为什么这样做是正确的。

根据引理一和引理二，所有排列被分为两类：

1. $A_N\ne N$，此时 $cnt(A)=0$；
2. $A_N=N$，此时 $cnt(A)=2^{\text{rec}(A)}$。

对于第二类排列，我们按照字典序第一次与上界不同的位置分类，在每一个位置，又按照选择的数字是否大于当前最大值分类。根据引理三，我们正确计算了每一种前缀对应的后缀方案数。因此所有排列都存在唯一的第一个不同位置，因此不会重复计算或遗漏。

对于第一类排列，算法通过所有排列数量减去末尾为 $N$ 的排列数量得到，并且仅在 $L=0$ 时加入答案。所以说算法恰好统计了所有满足 $P\le_{\mathrm{lex}}A\le_{\mathrm{lex}}Q$ 以及 $L\le cnt(A)\le R$ 的排列。

综上，算法正确。

时间复杂度显然是 $\mathcal O(N\log R+N\log N)$ 的。

:::info[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int Mod=998244353;
const int MAXN=1e6+10;
const int MAXK=61;
int n,Kl,Kr,K;
int P[MAXN],Q[MAXN];
int preSt[MAXK],curSt[MAXK];
int sum2[MAXN][MAXK];
ll L,R,fac[MAXN],ifac[MAXN];

namespace Tool{
    inline ll quick_pow(ll a,ll b){
        ll res=1;
        while (b){
            if (b&1)res=res*a%Mod;
            a=a*a%Mod;
            b>>=1;
        }
        return res;
    }
}

struct BIT{
    int tree[MAXN];
    inline void clear(){memset(tree,0,sizeof(tree));}
    inline void add(int x,int v){for (;x<=n;x+=(x&(-x)))tree[x]+=v;}
    inline int query(int x){
        if (x<=0)return 0;
        if (x>n)x=n;
        int res=0;
        for (;x;x-=(x&-x))res+=tree[x];
        return res;
    }
    inline int range_query(int l,int r){
        if (l>r)return 0;
        return query(r)-query(l-1);
    }
}bit;

namespace yixing{
    inline int &S(int b,int k){return sum2[b][k];}
    inline int getS(int b,int k){
        if (b<0||k<0)return 0;
        if (b>n)b=n;
        if (k>K)k=K;
        return S(b,k);
    }
    inline int rectangle(int l,int r,int x,int y){
        if (l>r||x>y||r<0||y<0||l>n||x>K)return 0;
        l=max(l,0),r=min(r,n);
        x=max(x,0),y=min(y,K);
        if (l>r||x>y)return 0;
        ll res=getS(r,y);
        res-=getS(l-1,y),res-=getS(r,x-1),res+=getS(l-1,x-1);
        res%=Mod;
        if (res<0)res+=Mod;
        return res;
    }
    inline void init_K(){
        Kl=K+1,Kr=-1;
        __int128 pw=1;
        for (int k=0;k<=K;k++){
            if ((__int128)L<=pw&&pw<=(__int128)R)Kl=min(Kl,k),Kr=max(Kr,k);
            pw*=2;
        }
    }
    inline void init(){
        K=min(n-1,60);
        init_K();
        fac[0]=1;
        for (int i=1;i<=n;i++)fac[i]=fac[i-1]*i%Mod;
        ifac[n]=Tool::quick_pow(fac[n],Mod-2);
        for (int i=n;i>=1;i--)ifac[i-1]=ifac[i]*i%Mod;
        memset(sum2,0,sizeof(sum2));
        memset(preSt,0,sizeof(preSt));
        preSt[0]=1;
        for (int b=0;b<=n;b++){
            if (b){
                memset(curSt,0,sizeof(curSt));
                for (int k=1;k<=K;k++)curSt[k]=(preSt[k-1]+1ll*(b-1)*preSt[k])%Mod;
                for (int k=0;k<=K;k++)preSt[k]=curSt[k];
            }
            ll row=0;
            for (int k=0;k<=K;k++){
                row=(row+preSt[k]*ifac[b])%Mod;
                S(b,k)=row;
                if (b)S(b,k)=(S(b,k)+S(b-1,k))%Mod;
            }
        }
    }
    inline ll calc(int *A){
        if (Kr==-1)return 0;
        bit.clear();
        for (int i=1;i<=n-1;i++)bit.add(i,1);
        int mx=0,cnt=0;
        ll ans=0;
        for (int i=1;i<=n-1;i++){
            int x=A[i];
            int s=n-1-i;
            int tot=bit.query(n-1)- bit.query(mx);
            int lowR=min(mx,x-1);
            int lowCnt=bit.query(lowR);
            if (lowCnt){
                int ways=rectangle(tot,tot,Kl-cnt,Kr-cnt);
                ans=(ans+1ll*lowCnt*fac[s]%Mod*ways)%Mod;
            }
            int highL=mx+1;
            int highR=min(x-1,n-1);
            int highCnt=bit.range_query(highL,highR);
            if (highCnt){
                int bl=tot-highCnt;
                int br=tot-1;
                int ways=rectangle(bl,br,Kl-cnt-1,Kr-cnt-1);
                ans=(ans+fac[s]*ways)%Mod;
            }
            if (x<1||x>n-1||bit.range_query(x,x)==0)return ans;
            bit.add(x,-1);
            if (x>mx)mx=x,cnt++;
            if (cnt>Kr)return ans;
        }
        if (Kl<=cnt&&cnt<=Kr){
            ans++;
            if (ans>=Mod)ans-=Mod;
        }
        return ans;
    }

    inline bool valid(int *A){
        if (A[n]!=n)return 0;
        int mx=0,cnt=0;
        for (int i=1;i<=n-1;i++)if (A[i]>mx)mx=A[i],cnt++;  
        return (Kl<=cnt&&cnt<=Kr);
    }
    inline ll rank_all(int *A){
        bit.clear();
        for (int i=1;i<=n;i++)bit.add(i,1);
        ll res=0;
        for (int i=1;i<=n;i++){
            res=(res+1ll*bit.query(A[i]-1)*fac[n-i])%Mod;
            bit.add(A[i],-1);
        }
        return (res+1)%Mod;
    }
    inline ll rank_end_n(int *A){
        bit.clear();
        for (int i=1;i<=n-1;i++)bit.add(i,1);
        ll res=0;
        for (int i=1;i<=n-1;i++){
            res=(res+1ll*bit.query(A[i]-1)*fac[n-i-1])%Mod;
            if (A[i]==n||bit.range_query(A[i],A[i])==0)return res;
            bit.add(A[i],-1);
        }
        return (res+1)%Mod;
    }
    inline void Main(){
        cin>>n>>L>>R;
        for (int i=1;i<=n;i++)cin>>P[i];
        for (int i=1;i<=n;i++)cin>>Q[i];
        init();
        ll ans=(calc(Q)-calc(P)+valid(P))%Mod;
        if (L==0){
            ll all=(rank_all(Q)-rank_all(P)+1)%Mod;
            ll ending=(rank_end_n(Q)-rank_end_n(P)+(P[n]==n))%Mod;
            ans=(ans+all-ending)%Mod;
        }
        if (ans<0)ans+=Mod;
        cout<<ans<<"\n";
    }
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    yixing::Main();
    return 0;
}
```
:::
