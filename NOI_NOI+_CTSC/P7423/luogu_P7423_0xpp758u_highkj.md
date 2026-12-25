# 前言
怎么没题解啊，感觉不是很难又多了一个套路。
# 思路
首先我们发现任意一个区间的期望只和长度有关，所以可以将答案简化为 $\sum_{k=1}^n f_k\times (n-k+1)$ 其中 $f_k$ 为区间长度为 $k$ 的期望权值，那么我们考虑如何求 $f_k$，首先还是将期望转为总权值及在答案中乘上 $m^k$，然后考虑构造多项式。

我们考虑每一个元素选择的次数，假设当前元素为 $i$ 假设出现次数为 $c,c\geq 1$ 则有贡献为 $i^c\times c$，那么就有多项式 $F_{i}(x)=1+\sum_{c=1}^n i^c\times c\times x^c$ 由于元素之间还有方案的区分，即对于一个出现次数为 $c_1\sim c_k$ 的总长度为 $len$ 的序列，其方案数为 $\frac{len!}{\prod_{i=1}^{k}c_i!}$ 所以构造 EGF 为 $F_i(x)=1+\sum_{c=1}^{n}\frac{(ix)^cc}{c!}=1+\sum_{c=0}^{n}\frac{(ix)^{c+1}}{c!}=1+ix\cdot e^{ix}$ 那么现在我们需要将每一个多项式乘起来即求 $\prod_{i=1}^{m}(1+ix\cdot e^{ix})$ 然后就是化式子。

累乘转为累加。
$$
\sum_{i=1}^{m}\ln(1+ix\cdot e^{ix})
$$
然后我们发现化不动了，考虑观察一下这个形式我们发现对于每一个 $i$ 的形式都差不多，所以果断猜测将式子展开后 $x^j$ 前的系数一定很一致，所以考虑构造 $\ln(1+x\times e^x)$，假设原式等于 $\sum_{j=0}^{\infin}a_j\times x^j$ 然后将 $x=ix$ 带入可得。
$$
\sum_{i=1}^{m}\sum_{j=0}^{\infin}a_j\times (ix)^j=\sum_{j=0}^{\infin} a_j\times x^j\sum_{i=1}^{m} i^j
$$
现在就变为求 $\sum_{i=1}^mi^j$ 了，这个也是套路，首先转 EGF。

$$
\sum_{i=1}^m\sum_{j=0}^{\infin}\frac{i^j}{j!}=\sum_{i=1}^{m}e^i=\frac{e^{m+1}-e}{e-1}
$$
然后多项式求逆即可（但是这个分母常数项为 $0$ 所以上下同时除以 $x$ 再求就行了）。
# 代码
```cpp
void solve() {
    in(n),in(m);
    jc[0]=inv[0]=1;
    rep(i,1,n+1) jc[i]=jc[i-1]*i%mod;
    inv[n+1]=qmi(jc[n+1],mod-2);
    rep1(i,n,1) inv[i]=inv[i+1]*(i+1)%mod;
    vector<int>f(n+1,0);
    rep(i,1,n) f[i]=inv[i-1];
    f[0]=1;
    f=poly.ln(f);
    vector<int>g(n+2,0),h(n+2,0);
    rep(i,1,n+1) g[i-1]=(qmi(m+1,i)-1+mod)%mod*inv[i]%mod,h[i-1]=inv[i];
    h=poly.inv(h,n+1);
    g=poly.mul(g,h);
    rep(i,1,n) g[i]=g[i]*jc[i]%mod;
    vector<int>s(n+1,0);
    rep(i,1,n) s[i]=(f[i]*g[i])%mod;
    s=poly.exp(s,n+1);
    int res=0,ip=qmi(m,mod-2);
    int iv=ip;
    rep(i,1,n) res=(res+jc[i]*s[i]%mod*(n-i+1)%mod*iv%mod)%mod,iv=iv*ip%mod;
    cout<<res<<endl;
}
```
