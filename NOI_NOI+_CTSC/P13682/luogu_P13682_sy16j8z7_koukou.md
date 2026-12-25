最优解第二，代码长度是第一的一半。

显然开阀方案数为 $2^{n-1}$，所以只需要计算总和即可，最后再乘上 $\frac 1{2^{n-1}}$。

假设一些阀门已被要求打开，剩下 $m$ 个阀门自由选择。若有 $j$ 个关闭，连通块数量就是 $j+1$。因此可以设

$$
F_m=\sum_{j=0}^m\binom mj\frac 1{j+1}
$$

你暴力拆开会有 

$$
\frac 1{j+1}\binom mj=\frac 1{m+1}\binom {m+1}{j+1}
$$

带回去就有

$$
F_m=\frac {2^{m+1}-1}{m+1}
$$

规定 $F_{-1}=F_{-2}=0$，记一阶差分 $G_m=F_m-F_{m-1},G_{-1}=0$，那么 $F,G$ 都能线性预处理。

接下来你考虑对同一个长度的区间一起算，设 $B_L$ 表示所有长度为 $L$ 的区间和之和，$E_L$ 表示长度为 $L$ 的前缀和与后缀和之和。

你取一个长度为 $L$ 的区间，令 $m=n-L$，对于两侧的阀门容斥一下，就是不限制的减去左侧打开和右侧打开再加上两侧都打开的，也就是 $F_m-2F_{m-1}+F_{m-2}$。

汇总一下所有这样的长度为 $L$ 的区间的贡献，也就是平均数，注意讨论一下区间是否贴到了边界，就是

$$
\frac {F_mB_L-F_{m-1}(2B_L-E_L)+F_{m-2}(B_L-E_L)}L
$$

整理一下可得

$$
\frac {(G_{n-L}-G_{n-L-1})B_L+G_{n-L-1}E_L}L
$$

化简一下这个式子，设前缀和 $p_i$，显然 $E_L=p_L+p_n-p_{n-L},B_L=\sum_{r=L}^n(p_r-p_{r-L})$。

所以

$$
B_{L+1}-B_L=p_{n-L}-p_L=p_n-E_L
$$

即

$$
E_L=p_n+B_L-B_{L+1}
$$

答案就是

$$
\sum_{L=1}^n\frac {G_{n-L}B_L-G_{n-L-1}B_{L+1}+G_{n-L-1}p_n}L
$$

第一项单独拎出来一个，化简得

$$
p_nG_{n-1}+\sum_{L=2}^nG_{n-L}\frac {Lp_n-B_L}{L(L-1)}
$$

然后这个 $B$ 也是可以递推的，最后乘上一个 $\frac 1{2^{n-1}}$ 就可以了。

非常好写，而且跑得也很快。

:::success[Code]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
const int mod = 998244353;
int n, p[N];
ll ans, g[N], inv[N];
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    auto qpow = [&](ll x, ll y)
    {
        ll res = 1;
        while(y)
        {
            if(y & 1) res = res * x % mod;
            x = x * x % mod;
            y >>= 1;
        }
        return res;
    };
    cin >> n;
    for(int i = 1, x; i <= n; i++) cin >> x, p[i] = (p[i - 1] + x) % mod;
    inv[1] = 1;
    for(int i = 2; i <= n; inv[i] = mod - (mod / i) * inv[mod % i] % mod, i++);
    ll f, pw = 1, lst = 0;
    for(int i = 0; i < n; pw = pw * 2 % mod, f = (pw - 1) * inv[i + 1] % mod, g[i] = (f - lst + mod) % mod, lst = f, i++);
    f = 0, ans = p[n] * g[n - 1] % mod;
    for(int i = 1; i < n; f = (f + p[i] + p[n] - p[n - i] + mod) % mod, ans = (ans + f * g[n - i - 1] % mod * inv[i] % mod * inv[i + 1]) % mod, i++);
    cout << ans * qpow((mod + 1) / 2, n - 1) % mod;
    return 0;
}
```
:::
