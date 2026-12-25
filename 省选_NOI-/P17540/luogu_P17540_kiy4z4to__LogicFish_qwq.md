计数好题。
### 更新历史
- $2026$ 年 $10$ 月 $3$ 日，修复了一处公式错误。
- $2026$ 年 $10$ 月 $3$ 日，修复了一处公式排版问题。

## 思路
### 求最小权值
给结论：这题的最小权值为 $0,1,n-1$ 中的一个。  
为什么？因为这题的最小权值，本质上是“从 $1$ 开始的最长重复子串的长度”（满足从 $1$ 开始的一个子串，在后面完整地出现过）。  
所以分类讨论，并给出每种情况下序列的构造方式：
- 整个序列只有一种元素（$k=1$），那么就只能是 $n-1$ 了，因为不区分同种元素，所以无论怎么摆都一样，最小权值就是 $n-1$ 了（注意两个重复的子串一个从 $1$ 开始，一个**不能**从 $1$ 开始）。此时答案为 $1$ 种方案，还是因为序列不区分同种元素的相对顺序。
- 整个序列里，存在 $c_{i}=1$，也就是有一种元素**仅出现一次**。我们把这个元素摆在最开头，那么之后整个序列都不会再出现它，最小权值就是 $0$。
- 整个序列所有的 $c_{i}\ge 2$，那么可以如下构造：取出任意一个 $c_{x}$（记它的种类为 $x$），在开头摆放一个，后面先随便接上任意一种元素 $t$（可以相同）；此后的序列里，每出现一个 $x$，就在后面搭配一个**不是** $t$ 的元素。这样一来就能保证，所有的 $x$ 开头的序列里，除了从 $1$ 开始的前缀 $x,t,\dots$ 以外，都不会出现第二个 $x,t,\dots$ 子串。这样一来，一定会从第 $2$ 位失配，于是答案就是 $1$ 了。

对于这三种情况我们一步步来。

### 情况 1：$k=1$
所有重排相同，总数为 $1$。
### 情况 2：$\exists c_{i}=1$
令 $S=\left\{i\ |\ c_{i}=1\right\}$，对于每一个 $i\in S$，把这个唯一的 $i$ 放在开头，得到权值是 $0$。  
接下来，就是“不区分同种元素”的全排列个数了，答案是这个式子：
$$
ans = \frac{(n-1)!}{\displaystyle\prod_{j\ne i}c_{j}!} = \frac{(n-1)!}{\displaystyle\prod_{j}c_{j}!}
$$
其中分子 $(n-1)!$ 代表剩下 $n-1$ 个数的全排列，分母里每个 $c_{j}!$ 用于排除“同一元素的不同排列”，由于 $c_{i}=1$，所以加上一个 $c_{i}!=1!=1$ 不影响答案，甚至还好写一些。  
由于可能存在多个 $c_{i}=1$，每一个 $c_{i}$ 放在开头都是不同的方案，因此再乘上一个 $\left|S\right|$ 即可。
$$
\boxed{ans=\left|S\right|\cdot\frac{(n-1)!}{\displaystyle\prod_{j}{c_{j}!}}}
$$

### 情况 3：所有 $c_{i}\ge 2$
还是按照构造，取两个元素，种类分别是 $i,j$，此后的序列**不能再出现** $(i,j)$ 这样的对。  
所以我们容斥一下：把 $(i,j)$ 绑定成一个元素，然后枚举出现了**至少** $x$ 个这样的 $(i,j)$ 对。  
接下来，**还要分类讨论**：
#### 选取的 $i\ne j$
先固定序列开头是 $i,j$ 两个数，此时：
- 剩下 $n-2$ 个元素可选；
- 剩下 $c_{i}-1$ 个 $i$ 种元素可选；
- 剩下 $c_{j}-1$ 个 $j$ 种元素可选。

由于我们还要选 $x$ 个 $(i,j)$ 对，因此总共剩下“游离的 $i,j$”分别有 $c_{i}-1-x, c_{j}-1-x$ 个。剩下的元素总共能绑定 $\min(c_{i}-1,c_{j}-1)$ 对，这就是 $x$ 的上界。由容斥原理可得：
$$
F(i,j)=\sum_{x=0}^{\min(c_{i}-1,c_{j}-1)}
{(-1)^{x}\frac{(n-2-x)!}{x!(c_{i}-1-x)!(c_{j}-1-x)!\prod_{t\ne i,j}c_{t}!}}
$$


#### 选取的 $i=j$
固定开头是 $i,i$，直接套组合公式插空法：有 $n-c_{i}$ 个其它元素，$c_{i}-2$ 个“游离的 $i$”：
$$
F(i,i)=\frac{(n-c_{i})!}{\prod_{t\ne i}c_{t}!}\cdot\binom{n-c_{i}}{c_{i}-2}
$$

#### 总答案
最终就是枚举每一个 $i,j$，求和：
$$
\boxed{ans=\sum_{i}F(i,i)+\sum_{i\ne j}F(i,j)}
$$
显然这个式子暴力跑一遍复杂度原地爆炸。接下来就全是优化了。

## 重头戏：各种优化
注意到，无论是 $F(i,i)$ 还是 $F(i,j)$，分母都出现了 $\prod_{t}c_{t}!$，先把这个分母提取出来（由于会多乘上 $c_{i}!$ 与 $c_{j}!$，这个就补在分子），令 $D=\prod_{t}c_{t}!$，有：
$$
F(i,j)=\frac{1}{D}\sum_{x=0}^{\min(c_{i}-1,c_{j}-1)}
{(-1)^{x}\frac{(n-2-x)!c_{i}!c_{j}!}{x!(c_{i}-1-x)!(c_{j}-1-x)!}}\\
F(i,i)=\frac{1}{D}(n-c_{i})!c_{i}!\binom{n-c_{i}}{c_{i}-2}
$$
这个 $D$ 是一个定值，所以 $F(i,i)$ 这一部分直接枚举每个 $i$ 求出来就行。  
我们需要优化 $F(i,j)$。  
先带回到 $ans$ 求值看看：
$$
\begin{align*}
ans &= \sum_{i}F(i,i) + \sum_{i\ne j}F(i,j)\\
&=\sum_{i}\frac{1}{D}(n-c_{i})!c_{i}!\binom{n-c_{i}}{c_{i}-2}\\
&\phantom{{}={}}+\sum_{i\ne j}\frac{1}{D}\sum_{x=0}^{\min(c_{i}-1,c_{j}-1)}
(-1)^{x}\frac{(n-2-x)!c_{i}!c_{j}!}{x!(c_{i}-1-x)!(c_{j}-1-x)!}\\
&= \frac{1}{D}\sum_{i}(n-c_{i})!c_{i}!\binom{n-c_{i}}{c_{i}-2}\\
&\phantom{{}={}}+\frac{1}{D}\sum_{x}(-1)^{x}\frac{(n-2-x)!}{x!}\sum_{i\ne j}\frac{c_{i}!c_{j}!}{(c_{i}-1-x)!(c_{j}-1-x)!}
\end{align*}
$$
左边的 $\sum_{i}(n-c_{i})!c_{i}!\binom{n-c_{i}}{c_{i}-2}$ 这个暂且不管，毕竟能预处理阶乘之后能 $\operatorname{O}(1)$ 求出每一项。看右边那一大坨东西。  
当我们提出 $\dfrac{1}{D}$ 之后，出现了一个神秘结构 $\dfrac{c_{i}!}{(c_{i}-1-x)!}$，把它记作 $A_{x}(c_{i})$，改写式子：
$$
ans = \frac{1}{D}\left(\dots+\sum_{x}(-1)^{x}\frac{(n-2-x)!}{x!}\sum_{i\ne j}A_{x}(c_{i})A_{x}(c_{j})\right)
$$
而右边这个 $\sum_{i\ne j}A_{x}(c_{i})A_{x}(c_{j})$ 是个二次项各种求和。我们~~发动传统艺能~~使用平方和化简一下：
$$
\sum_{i\ne j}A_{x}(c_{i})A_{x}(c_{j})=\left(\sum_{i}A_{x}(c_{i})\right)^{2}-\sum_{i}A_{x}(c_{i})^{2}
$$
令 $S_{1,x}=\sum_{i}A_{x}(c_{i}), S_{2,x}=\sum_{i}A_{x}(c_{i})^{2}$，于是：
$$
\sum_{i\ne j}A_{x}(c_{i})A_{x}(c_{j})=S_{1,x}^{2}-S_{2,x}
$$
这两项直接对每一个 $c_{i}$ 暴力求和（对每一个 $c_{i}$，枚举 $x$ 从 $0$ 到 $c_{i}-1$，每个 $c_{i}$ 的复杂度是 $\operatorname{O}(c_{i})$），复杂度不会爆掉。  
最后得到了一个~~更加丑陋但是~~求起来复杂度比较低的式子：
$$
\boxed{ans = \frac{1}{D}\left(\sum_{i}(n-c_{i})!c_{i}!\binom{n-c_{i}}{c_{i}-2}+\sum_{x}(-1)^{x}\frac{(n-2-x)!}{x!}\left(S_{1,x}^{2}-S_{2,x}\right)\right)}
$$

## 代码
### 复杂度分析
::cute-table{tuack}
|代码任务|（单组测试点）复杂度|备注|
|:-:|:-:|:-|
|预处理阶乘|$\operatorname{O}(n)$|求阶乘和其逆元，最多会用到 $n!$。|
|输入|$\operatorname{O}(k)$|因为有 $k$ 种元素。|
|计算答案|$\operatorname{O}(1)$|当 $k=1$，只有一种元素。|
|^|$\operatorname{O}(n)$|当 $\exist c_{i}=1$，使用某些方法计算 $c_{i}=1$ 的 $i$ 的个数，比如扫描每一个 $c_{i}$。|
|^|$\operatorname{O}(n+k)$|当 $\forall c_{i}\ge 2$，那么根据公式，枚举 $F(i,i)$ 的复杂度为 $\operatorname{O}(k)$，计算 $S_{1,x},S_{2,x}$ 的复杂度为 $\operatorname{O}(\sum c_{i})=\operatorname{O}(n)$。不过 $k\le n$，所以 $k$ 可以忽略。|
|^|最高复杂度是 $\operatorname{O}(n)$。|<|
|总复杂度|$\operatorname{O}(n)$|<|

那么 $T$ 组总共就是 $\operatorname{O}(Tn)$ 了，足够通过。

### Talk is cheap, show me the code!
:::success[AC Code]
```cpp
//Someone tell Vedal there is a problem with my AI.
#include<iostream>
#include<cstdio>
#include<algorithm>
#define ll long long
#define rep(v, s, e) for(int v=(s);v<=(e);v++)
#define dec(v, e, s) for(int v=(e);v>=(s);v--)
const int MAXN = 1e7, MAXK = 2e5, MOD = 998244353;
int n, k, c[MAXK + 5];
ll ans;
int cnt_c1;
int fac[MAXN + 5], inv_fac[MAXN + 5];
int S_1[MAXN + 5], S_2[MAXN + 5];
inline ll Qpow(ll base, int exp);
inline ll Inv(ll x);
void Init(), PreSolve(), Input(), Solve(), Answer(), AC();
signed main(){
    AC();
    return 0;
}
void Init(){
    std::ios::sync_with_stdio(false),
    std::cin.tie(0),std::cout.tie(0);
    #ifndef ONLINE_JUDGE
    std::freopen("FILE.in" , "r", stdin );
    std::freopen("FILE.out", "w", stdout);
    #endif
    fac[0] = 1;
    rep(i, 1, MAXN) fac[i] = 1ll * fac[i - 1] * i % MOD;
    inv_fac[MAXN] = Inv(fac[MAXN]);
    dec(i, MAXN, 1) inv_fac[i - 1] = 1ll * inv_fac[i] * i % MOD;
}
void AC(){
    Init();
    int T = 1;
    std::cin >> T;
    while(T--){
        PreSolve();
        Input();
        Solve();
        Answer();
    }
}
void PreSolve(){
    ans = 0, n = 0, cnt_c1 = 0;
}
void Input(){
    std::cin >> k;
    rep(i, 1, k){
        std::cin >> c[i];
        cnt_c1 += (c[i] == 1), n += c[i];
    }
}
void Solve(){
    std::sort(c + 1, c + k + 1);
    if(k == 1) return (void)(ans = 1);
    if(cnt_c1){
        ll den = 1;
        rep(i, 1, k) den = 1ll * den * inv_fac[c[i]] % MOD;
        ans = 1ll * fac[n - 1] * den % MOD;
        ans = 1ll * ans * cnt_c1 % MOD;
    }else{
        ll den = 1;
        rep(i, 1, k) den = 1ll * den * inv_fac[c[i]] % MOD;
        rep(i, 0, c[k]) S_1[i] = S_2[i] = 0;
        rep(i, 1, k){
            rep(x, 0, c[i] - 1){
                ll A = 1ll * inv_fac[c[i] - 1 - x] * fac[c[i]] % MOD;
                S_1[x] = (1ll * S_1[x] + A) % MOD;
                S_2[x] = (1ll * S_2[x] + 1ll * A * A % MOD) % MOD;
            }
        }
        //i != j
        rep(x, 0, c[k] - 1){
            ll tmp = 1ll * fac[n - 2 - x] * inv_fac[x] % MOD;
            ll SS = (1ll * S_1[x] * S_1[x] % MOD - S_2[x] + MOD ) % MOD;
            if(x & 1) tmp = (MOD - tmp) % MOD;
            ans = (1ll * ans + tmp * SS % MOD) % MOD;
        }
        //i = j
        rep(i, 1, k){
            if(c[i] < 2) continue;
            int mm = c[i] - 2, nn = n - c[i];
            if(nn < mm || mm < 0) continue;
            ll chs = 1ll * fac[nn] * inv_fac[mm] % MOD * inv_fac[nn - mm] % MOD;
            ll G = 1ll * fac[n - c[i]] * fac[c[i]] % MOD;
            ans = (1ll * ans + 1ll * chs * G % MOD) % MOD;
        }
        ans = (1ll * ans * den) % MOD;
    }
}
void Answer(){
    std::cout << ans << "\n";
}
inline ll Qpow(ll base, int exp){
    ll res = 1;
    while(exp){
        if(exp & 1) res = 1ll * res * base % MOD;
        base = 1ll * base * base % MOD, exp >>= 1;
    }
    return res;
}
inline ll Inv(ll x){
    return Qpow(x, MOD - 2);
}
```
:::
### 注意事项
多测清空，开 `long long`，记得多取模。
:::info[闲话]
笔者先提交再写的，写了一半就关机睡觉去了，结果第二天一看竟然被打回了，这就是审核的速度吗！太负责了！
:::
