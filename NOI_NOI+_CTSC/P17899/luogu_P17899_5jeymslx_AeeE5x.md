## 前言

好题啊。

## Solution

根据数论基础，有：

$$
\varphi(x\cdot y) = \frac{\varphi(x)\varphi(y)\gcd(x, y)}{\varphi(\gcd(x, y))}.
$$

我们发现这相当于 $\varphi(x)\varphi(y)$ 带了一个 $\frac{\gcd(x, y)}{\varphi(\gcd(x, y))}$ 的系数。

$\gcd$ 的限制不是很好枚举，我们考虑枚举 $k$ 使得 $k\mid x, k\mid y$，设 $\gcd(x, y) = w\cdot k$，有下面的关系：

$$
\frac{\gcd(x, y)}{\varphi(\gcd(x, y))} = \frac{wk}{\varphi(wk)}\ge \frac{wk}{w\cdot \varphi(k)} = \frac{k}{\varphi(k)}
$$

换句话说，我们其实不需要真的枚举两个数的 $\gcd $，而是枚举他们的所有公因数。

上式相当于保证了枚举到错误的最大公因数时，取到的答案不会更大；且恰好在 $k=\gcd(x, y)$，即 $w = 1$ 的时候取到正确答案。

---

枚举 $k$，将原序列所有 $k$ 的倍数提出来，现在的问题变成了从区间中选两个不同的数，使得他们 $\varphi$ 值的乘积最大。

但是这个问题在不同的 $k$ 上有不同的系数，$O(n)$ 个 $k$ 的情况仍然很棘手。

让我们首先考虑只有一个序列，且系数为 $1$ 的情况。

---

这个问题是：给出正整数序列 $a$，$q$ 次询问 $[l, r]$，从中选出两个数 $a_p, a_q$（$p\ne q$）使得 $a_p\cdot a_q$ 最大。

显然，我们可以直接维护区间最大和次大，但这个做法没办法继续扩展，所以我们考虑一些别的方法：

> 取每个位置 $i$ 两侧最近的 $\ge a_i$ 的数的位置 $l_i, r_i$。
>
> 对于一个询问 $[l, r]$，若它完全包含了 $[l_i, i]$，则把这两个数的乘积记入答案。另一侧同理。

这就是支配对，实际上我们可以证明这 $2n$ 个对能覆盖所有情况，在这个问题里，区间里的次大值总有一个方向是区间里的最大值。

---

用到原问题上，对每个 $k$ 拿出来的序列求支配对，长度为 $h$ 的序列会得到 $2h$ 个支配对，而枚举 $k$ 有调和级数的结论，总支配对数量是 $O(n\log n)$。

离线询问，扫描线扫过去就能求出所有答案了，这步是最简单的。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

template <typename Tp> static inline void cmax(Tp &x,Tp y){x=max(x,y);}
template <typename Tp> static inline void cmin(Tp &x,Tp y){x=min(x,y);}

bool isprime[500010];
vector<int> primes;
int phi[500010];

void sieve(int n){
    phi[1]=1;
    for(int i=2;i<=n;i++) isprime[i]=true;
    for(int i=2;i<=n;i++){
        if(isprime[i]) primes.push_back(i),phi[i]=i-1;
        for(int p:primes){
            if(i*p>n) break;
            isprime[i*p]=false;
            if(i%p==0){
                phi[i*p]=phi[i]*p;
                break;
            }else phi[i*p]=phi[i]*phi[p];
        }
    }
}

int n,m;
int a[500010],rnk[500010];
int b[500010],bcnt;

int stk[500010],stk_top;

vector<pair<int,long long> > nds[500010];
vector<pair<int,int> > vec[500010];

long long bit[500010];
static inline void modify(int x,long long v){while(x<=n) cmax(bit[x],v),x+=(x&-x);}
static inline long long query(int x){long long r=0;while(x) cmax(r,bit[x]),x-=(x&-x);return r;}

long long Ans[500010];

int main(){
    cin.tie(0)->sync_with_stdio(false);

    sieve(500000);
    
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i],rnk[a[i]]=i;

    for(int k=1;k<=n;k++){
        for(int c=k;c<=n;c+=k) b[++bcnt]=rnk[c];
        sort(b+1,b+1+bcnt);

        for(int i=1;i<=bcnt;i++){
            while(stk_top&&phi[a[b[stk[stk_top]]]]<phi[a[b[i]]]) nds[b[i]].push_back({b[stk[stk_top]],1ll*phi[a[b[stk[stk_top]]]]*phi[a[b[i]]]*k/phi[k]}),stk_top--;
            if(stk_top) nds[b[i]].push_back({b[stk[stk_top]],1ll*phi[a[b[stk[stk_top]]]]*phi[a[b[i]]]*k/phi[k]});
            stk[++stk_top]=i;
        }stk_top=bcnt=0;
    }

    cin>>m;
    for(int i=1;i<=m;i++){
        int l,r;cin>>l>>r;
        vec[r].push_back({l,i});
    }
    
    for(int i=1;i<=n;i++){
        for(auto [l,v]:nds[i]) modify(n-l+1,v);
        for(auto [l,id]:vec[i]) Ans[id]=query(n-l+1);
    }
    for(int i=1;i<=m;i++) cout<<Ans[i]<<"\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
