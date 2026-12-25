## 分析

推式子题。

由拉格朗日插值，我们有：

$$\begin{aligned}
f(m+i)&=\sum\limits_{j=0}^nf(j)\prod\limits_{k\ne j} \frac{m+i-k}{j-k}\\
&=\sum\limits_{j=0}^nf(j)\times\frac{(m+i)!\times(-1)^{n-j}}{j!\times(n-j)!\times(m+i-n-1)!\times (m+i-j)}\\
\frac{f(m+i)\times(m+i-n-1)!}{(m+i)!}&=\sum\limits_{j=0}^n\frac{f(j)\times(-1)^{n-j}}{j!\times(n-j)!}\times \frac{1}{m+i-j}
\end{aligned}$$

令
$$\begin{aligned}
F(x)&=\frac{f(x)\times(-1)^{n-x}}{x!\times(n-x)!}\\
G(x)&=\frac{1}{m-n+x}
\end{aligned}$$

则有：

$$
\frac{f(m+i)\times(m+i-n-1)!}{(m+i)!}=\sum\limits_{j=0}^nF(j)\times G(n+i-j)
$$

发现这是个卷积的式子，时间复杂度 $O(n\log n)$。

## 代码

```cpp
/*你的多项式板子*/
const int maxn=16e4+5,P=998244353;
int inv[maxn],fac[maxn];
inline void init(int n) {
    inv[0]=inv[1]=fac[0]=fac[1]=1;
    for(int i=2;i<=n;++i) inv[i]=1ll*(P-P/i)*inv[P%i]%P;
    for(int i=2;i<=n;++i) fac[i]=1ll*fac[i-1]*i%P,inv[i]=1ll*inv[i]*inv[i-1]%P;
}
int main() {
    ios::sync_with_stdio(0);
    int n,m; cin>>n>>m;
    Poly a,b; a.resize(n+1),b.resize(2*n+1);
    for(int i=0;i<=n;++i) cin>>a[i];
    init(n+1);
    for(int i=0;i<=n;++i) {
        a[i]=1ll*a[i]*inv[i]%P*inv[n-i]%P;
        if((n-i)&1) a[i]=P-a[i];
    }
    for(int i=0;i<=2*n;++i) b[i]=fp(m-n+i,P-2);
    a*=b; 
    int num=1;
    for(int i=0;i<=n;++i) num=1ll*num*(m-i)%P;
    a[n]=1ll*a[n]*num%P;
    for(int i=1;i<=n;++i) {
        num=1ll*num*(m+i)%P*fp(m-n-1+i,P-2)%P;
        a[n+i]=1ll*a[n+i]*num%P;
    }
    for(int i=0;i<=n;++i) cout<<a[n+i]<<" ";
    return 0;
}
```
