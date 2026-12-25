前置知识：

$$[x=1] = \sum\limits_{d \mid x} \mu (d)$$

[但我就喜欢插入♂我的博客](https://www.luogu.com.cn/article/5hahixhh)

---

经典套路是先枚举 $\gcd$ 取值，我们来试试。

$$\begin{aligned}=& \sum\limits_{v=1}^n \sum\limits_{i=1}^n \sum\limits_{j=1}^n v^{i+j}[\gcd(i,j)=v]\\=&\sum\limits_{v=1}^n \sum\limits_{i=1}^{\lfloor \frac{n}{v} \rfloor} \sum\limits_{j=1}^{\lfloor \frac{n}{v} \rfloor} v^{v(i+j)} [\gcd(i,j)=1]\end{aligned}$$

用一下前置知识可得

$$\begin{aligned}=&\sum\limits_{v=1}^n \sum\limits_{i=1}^{\lfloor \frac{n}{v} \rfloor} \sum\limits_{j=1}^{\lfloor \frac{n}{v} \rfloor} v^{v(i+j)} \sum\limits_{d|i \land d|j} \mu(d)\\=&\sum\limits_{v=1}^n \sum\limits_{d=1}^{\lfloor \frac{n}{v} \rfloor}\mu(d)\sum\limits_{i=1}^{\lfloor \frac{n}{vd} \rfloor} \sum\limits_{j=1}^{\lfloor \frac{n}{vd} \rfloor} v^{vd(i+j)}\end{aligned}$$

这些都很套路，令 $T=vd$ 即求

$$\begin{aligned}=&\sum\limits_{T=1}^n \sum\limits_{d|T}\mu(d)\sum\limits_{i=1}^{\lfloor \frac{n}{T} \rfloor} \sum\limits_{j=1}^{\lfloor \frac{n}{T} \rfloor} (\dfrac{T}{d})^{T(i+j)}\\=&\sum\limits_{T=1}^n \sum\limits_{d|T}\mu(d)\sum\limits_{i=1}^{\lfloor \frac{n}{T} \rfloor} (\dfrac{T}{d})^{Ti}\sum\limits_{j=1}^{\lfloor \frac{n}{T} \rfloor} (\dfrac{T}{d})^{Tj}\end{aligned}$$

后面两个等比数列用公式法暴力算即可。复杂度 $\mathcal O(n \log n \log p)$，因为前两个求和是调和级数，后面瓶颈在公式中的逆元。

:::info[如果你对逆元存在性有疑惑]
你是对的，逆元不一定存在，那怎么办？

考虑公式 $\dfrac{a_1(q^n-1)}{q-1}$ 中我们实际要求 $q-1$ 逆元，其中 $q = (\dfrac{T}{d})^T$。

如果 $n<p$ 的话，那其实只有 $T=d$ 的时候，分母为 $0$ 不存在，特判即可。但是 $n>p$ 有可能 $p \mid (q-1)$。

冷静一下发现等价于 $(\dfrac{T}{d})^T \equiv 1 \pmod p$。~~那是不是也能特判啊~~
:::

那我们其实可以把 $\mathcal O(n \log n)$ 个要求逆元的数离线下来，做到 $\mathcal O(n \log n + \log p)$ 求逆元。

---

方法就是，考虑数组 $\{ a_N \}$，设 $S_k \equiv \prod\limits_{i=1}^k a_i \pmod p$，先 $\mathcal O(N)$ 求出所有 $S_i$，再搞出 $S_N$ 逆元。然后我们有

$$S_{i-1}^{-1} = S_i^{-1} \times a_i$$

这样 $\mathcal O(N)$ 递推出所有 $S_i^{-1}$。用两个数组可以拼出来 $a_i^{-1}$，就做完了。本题中 $O(N) \sim \mathcal O(n \log n)$。

但是卡空间，那就需要分批离线求逆元了。

---

理论复杂度 $\mathcal O(n \log^2 n + \log p)$，但是有神人证出来是单 $\log$ 了，在此不表。

贴一下支持负数的取模优化。

```cpp
struct Mod{
    ull m;
    int p;
    void init(int pp){
        p=pp;
        m=(__int128(1)<<64)/pp;
    }
    int red(ull x){
        ull q=(__int128(x)*m)>>64;
        ull r=x-q*p;
        return r>=p?r-p:r;
    }
    int operator()(long long x){
        if(x<0){
            long long y=-x;
            ull q=(__int128(y)*m)>>64;
            ull r=y-q*p;
            r=r>=p?r-p:r;
            return !r?0:p-r;
        }else return red(x);
    }
}mmod;
```

要是这个代码加进去后还不能 AC，那就是你的问题了qaq

以下是主体部分，为本人 AC 代码切片。

```cpp
void gets(int n){
    S[0]=Si[0]=1;
    for(int i=1;i<=n;i++)S[i]=mul(S[i-1],f[i]);
    Si[n]=qp(S[n],p-2);
    for(int i=n-1;i;i--)Si[i]=mul(Si[i+1],f[i+1]);
    for(int i=1;i<=n;i++)ans=add(ans,mul(mul(Si[i],S[i-1]),g[i]));
}

void solve(){
    cin>>n>>p;
    mmod.init(p);
    int cnt=0;
    ans=0;
    for(int d=1;d<=n;d++){
        for(int T=d;T<=n;T+=d){
            int v=qp(T/d,T);
            if(v==1){
                ans=add(ans,mul(mu[d],mul(n/T,n/T)));
                continue;
            }
            f[++cnt]=v-1;
            g[cnt]=mul(qp(v,n/T)-1,v);
            g[cnt]=mul(mu[d],mul(g[cnt],g[cnt]));
            f[cnt]=mul(f[cnt],f[cnt]);
            if(cnt==1500000){gets(cnt);cnt=0;}
        }
    }
    if(cnt)gets(cnt);
    cout<<ans<<'\n';
}
```
