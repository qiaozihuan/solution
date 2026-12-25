[题目链接](/problem/P10584)

给出一种时间复杂度 $O(n^{4/9})$，空间复杂度 $O(n^{1/3})$ 的做法。

---

待求值的式子是

$$\sum_{i=1}^n\sum_{j=1}^m[i\cdot j~\rm is~square]$$

设 $i',j'$ 分别为 $i,j$ 的最大平方因子，那么

$$[i\cdot j~{\rm is~square}]=\left[\dfrac i{i'}\cdot\frac j{j'}~{\rm is~square}\right]$$

其中 $\dfrac i{i'}$ 和 $\dfrac j{j'}$ 均不含平方因子。其乘积为完全平方数，当且仅当 $\dfrac i{i'}=\dfrac j{j'}$。

考虑枚举 $d=\dfrac i{i'}=\dfrac j{j'}$，可将所求改写为

$$\sum_{d=1}^n\mu^2(d)\sum_{i'=1}^{n/d}[i'~{\rm is~square}]\sum_{j=1}^{m/d}[j'~{\rm is~square}]$$

也即

$$\sum_{d=1}^n\mu^2(d)\left\lfloor\sqrt{\dfrac nd}\right\rfloor\left\lfloor\sqrt{\dfrac md}\right\rfloor$$

------

考虑用整除分块优化计算。

设某个块的左端点为 $l$，记 $t_n=\left\lfloor\sqrt{\dfrac nl}\right\rfloor,t_m=\left\lfloor\sqrt{\dfrac ml}\right\rfloor$。

令 $\left\lfloor\sqrt{\dfrac nd}\right\rfloor=t_n,$ $\left\lfloor\sqrt{\dfrac md}\right\rfloor=t_m$，可得 $d\le\dfrac n{t_n^2},d\le\dfrac m{t_m^2}$。

因此这个块的右端点为 $r=\min\left\{\dfrac n{t_n^2},\dfrac m{t_m^2}\right\}$。

这个块对答案的贡献为

$$({\rm S}\mu^2(r)-{\rm S}\mu^2(l-1))\cdot t_n\cdot t_m$$

注意到 $l-1$ 即为上一个块的 $r$，也就是我们只需再求出所有的 ${\rm S}\mu^2(r)$。

-----

我们希望求出所有 ${\rm S}\mu^2(n/t^2)~(t\le\sqrt n)$ 的值。（对 $m$ 也同理）

用线性筛预处理 ${\rm S}\mu^2(1)\sim {\rm S}\mu^2(\sqrt[3]n)$，接下来只需计算 $t\le\sqrt[3]n$ 的部分。

为此，给出一个恒等式：

对于 $k=1,2,\cdots,n$，设 $k$ 的最大平方因子为 $i^2$，按照 $i$ 分类计数可得

$$n=\sum_{k\le n}1=\sum_{i\le\sqrt n}{\rm S}\mu^2(n/i^2)$$

由此式易得

$${\rm S}\mu^2(n/t^2)=(n/t^2)-\sum_{i\ge 2}{\rm S}\mu^2\left(\dfrac{n/t^2}{i^2}\right)$$

从大到小枚举 $t$，递推求解即可。

此递推式可以用整除分块优化计算，求 ${\rm S}\mu^2(n/t^2)$ 的复杂度是 $O\left(\sqrt[3]{n/t^2}\right)$。

算法的总时间复杂度是

$$\begin{aligned}
T(n)&=\sum_{t\le\sqrt[3]n}\sqrt[3]{n/t^2}\\
&=n^{\frac13}\sum_{t\le\sqrt[3]n}t^{-\frac23}\\
&=O(n^{\frac49})
\end{aligned}$$

空间复杂度显然为 $O(\sqrt[3]n)$。

---

```cpp
#include<bits/stdc++.h>
typedef unsigned long long u64;

const int N=250000;
u64 n,m; int n3,m3,g[N],sg[N]; u64 S1[N],S2[N];

void init(int n) {
    for (int i=1; i<=n; ++i) g[i]=1;
    for (int i=2,t; (t=i*i)<=n; ++i) if (g[i])
        for (int j=t; j<=n; j+=t) g[j]=0;
    for (int i=1; i<=n; ++i) sg[i]=sg[i-1]+g[i];
}

void calc(u64 *Sg,u64 n,int n3) {
    for (int i=n3; i; --i) {
        u64 m=n/i/i,s=0;
        int m3=cbrtl(m);
        for (int j=2; j<=m3; ++j)
            s+=(1ll*i*j<=n3?Sg[i*j]:sg[m/j/j]);
        for (u64 l=m3+1,r,t=m/l/l+1; t>1; l=r+1) {
            r=sqrtl(m/(--t));
            s+=u64(r-l+1)*sg[t];
        }
        Sg[i]=m-s;
    }
}

void solve() {
    u64 s=0;
    for (int i=1; i<=m3; ++i) if (g[i])
        s+=u64(sqrtl(n/i))*int(sqrtl(m/i));
    u64 tn=sqrtl(n/m3),rn=n/(tn*tn);
    u64 tm=sqrtl(m/m3),rm=m/(tm*tm);
    for (u64 l=m3+1,r,lst=sg[m3],cur; l<=n; l=r+1,lst=cur) {
        if (l>rn) --tn,rn=n/(tn*tn);
        if (l>rm) --tm,rm=m/(tm*tm);
        if (rn<rm) r=rn,cur=S1[tn];
        else r=rm,cur=S2[tm];
        s+=(cur-lst)*tn*tm;
    }
    printf("%llu\n",s);
}

int main() {
    scanf("%llu%llu",&n,&m);
    if (n>m) std::swap(n,m);
    n3=cbrtl(n),m3=cbrtl(m);
    init(m3);
    calc(S1,n,n3);
    calc(S2,m,m3);
    solve();
    return 0;
}
```
