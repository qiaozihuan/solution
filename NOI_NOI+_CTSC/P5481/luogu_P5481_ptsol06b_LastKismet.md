# Sol
组合数学部分是简单的。

首先显然各行独立，我们可以先解决使用 $k$ 种数排出 $m$ 个数使得序列不降的方案数。

由于序列不降，因此我们只需要知道每种数用了几个即可，这等价于 $m$ 个球放入 $k$ 个盒子中，盒子可空。经典组合数学问题，略去证明。
$$
\binom{m+k-1}{k-1}=\binom{m+k-1}{m}
$$
然后回到原答案，就是这么多种序列选 $n$ 个组成的排列，答案即为：
$$
\binom{m+k-1}{m}^{\underline{n}}
$$
然后才是本题的重点，由于任意模数，不能用逆元了，怎么办？

不难发现 $n,m$ 均不大，暴力拆式子即可：
$$
\begin{aligned}
\binom{m+k-1}{m}&=\frac{(m+k-1)!}{m!(k-1)!}\\
&=\frac{k(k+1)(k+1)\dots(k+m-1)}{m!}
\end{aligned}
$$
上下均只有 $m$ 项。考虑将 $m!$ 分解质因数，然后对于每一个质因数，去消分子。

具体地，对于每个质因子，由于分子是连乘，算出在区间内的第一个倍数，然后能消就消，消不动就换下一个倍数接着消。这样只会消质因子数次，大致为 $O(m\log m)$ 的复杂度。

$n$ 也很小，因此得到组合数后 $O(n)$ 暴力求 $n$ 次下降幂即可。

# Code
```cpp
int n,m,k;

int pcnt;
int pr[N];
bool st[N];
void euler(int n){
    rep(i,2,n){
        if(!st[i])pr[++pcnt]=i;
        for(int j=1;pr[j]<=n/i;j++){
            st[i*pr[j]]=true;
            if(i%pr[j]==0)break;
        }
    }
}

int cnt[N];
inline mint C(int n,int m){
    rep(i,1,m){int t=i;rep(j,1,pcnt){
        if(t==1)break;
        while(!(t%pr[j]))t/=pr[j],++cnt[j];
    }}
    vec<int> fz;
    per(i,m,1)fz.pub(n-i+1);
    rep(i,1,pcnt)if(cnt[i]){
        int p=(n-m+1+pr[i]-1)/pr[i]*pr[i]-(n-m+1);
        while(cnt[i]){
            while(fz[p]%pr[i])p+=pr[i];
            fz[p]/=pr[i];--cnt[i];
        }
    }
    mint res=1;
    for(auto i:fz)res*=i;
    return res;
}

inline void Main(){
    read(n,m,k,mod);
    euler(m);
    mint c=C(m+k-1,m);
    mint ans=1;
    rep(i,1,n)ans*=c-i+1;
    put(ans);
}
```
