刚刚补完了这道模拟赛的题，正好对卷积有了更深刻的理解，就来写一篇题解了。我觉得思路应该稍微比第一篇题解会简单一点。

首先，我们如果每次暴力去计算贡献的话，时间复杂度是 $O(n^2)$ 的，肯定吃不消。这个时候我们发现，对于某个数字 $a_i=0$ 和与其相邻的两数 $a_{i-1}$ 和 $a_{i+1}$，它们很少会被拆到两个不同的行上去。

具体地，$a_i=0$ 和 $a_{i+1}$ 两个数不能产生贡献，当且仅当 $w|i$，所以我们利用容斥，提前算好把 $S$ 铺成一行时所有数字的贡献 $C$，然后对于每个 $w\in[1,n]$，暴力跳所有 $i=kw$ 然后减去 $[a_i=0\ \text{OR}\ a_{i+1}=0]\times (a_i+a_{i+1})$ 的贡献就可以了。

接下来我们只需要考虑每个 $w$ 其竖直方向产生的贡献即可。用式子表示出来就是这样的：
$$
\sum_{i=1}^n S_i\times([S_{i+w}=0]+[S_{i-w}=0])
$$
，其中若 $i-w$ 或 $i+w$ 越界，视为 $\neq0$。

我们需要对于每个 $w$ 都计算出上述的贡献，那么考虑用 NTT 做卷积来加速。

作为一个初学数学的蒟蒻，各种直接瞪出来怎么构造 $F(x),G(x)$ 的方法对于我毫无疑问是困难的。因此，我在这里介绍一下怎么待定系数法构造卷积来帮助一下和我同样拥有~~匮乏的思维~~的选手们。

令 $Z_j=[S_j=0]$，则原式改写为：
$$
\sum_{i=1}^n S_i\times(Z_{i+w}+Z_{i-w})
$$
我们先考虑式子的前半部分，即：
$$
\sum_{i=1}^n S_i\times Z_{i+w}
$$
我们希望在做完卷积后，$S_i$ 的次数+ $Z_{i+w}$ 的次数是一个只与 $w$ 线性相关的常量。我们设 $S_i$ 在 $f(x)$ 中对应的次数是 $a_i$，$Z_j$ 在 $g(x)$ 中对应的次数是 $b_j$，那么：
$$
a_i+b_{i+w}=kw+b
$$
注意这里的 $b$ 是常数，请与上面 $Z$ 的次数数组 $\{b\}$ 区分开来。不妨设 $a_i=i$，那么我们得到
$$
b_{i+w}=(k+1)w+b-(i+w)
$$
我们选取合适的 $k,b$ 值，

当 $k=-1,b=n+1$ 时，式子变为：
$$
b_j=n-j+1
$$
现在就能轻松地根据 $b$ 构造出
$$
g(x)=\sum_{i=1}^nZ_{n-i+1}\cdot x^i
$$
，与
$$
f(x)=\sum_{i=1}^nS_i\cdot x^i
$$
相乘后，所求即为 $(f\cdot g)(x)$ 的 $kw+b=n-w+1$ 次项。

而式子的后半部分同理，这里就不再赘述了。推导后可得所求即为 $(f\cdot g)(x)$ 的 $n+w+1$ 次项。
# AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MOD = 998244353;
const int yg = 3, invyg = 332748118;
const int LG = 20;
const int N = 1 << LG;
const int Q = 998243401;
int n, k;
string s;
int a[N], start;
int cur_ans;
vector<int> FUN;
int rev[N];
ll qpow(ll a, ll b) {
    ll ret = 1;
    while (b) {
        if (b & 1) ret = ret * a % MOD;
        a = a * a % MOD;
        b >>= 1;
    }
    return ret;
}
ll f[N], g[N];
ll h[N]; // 存储 两条式子之和
void NTT(ll f[], ll n, int type) {
    for (int i = 1; i < n; ++i)
        if (i < rev[i]) swap(f[i], f[rev[i]]);
    for (int mid = 1; mid < n; mid <<= 1) {
        ll Wn = qpow(type == 1 ? yg :invyg, (MOD - 1) / (mid << 1));
        for (int l = 0; l < n; l += mid << 1) {
            ll w = 1;
            for (int i = 0; i < mid; ++i) {
                ll tmp = f[l + i + mid] * w;
                f[l + i + mid] = (f[l + i] - tmp) % MOD;
                if (f[l + i + mid] < 0) f[l + i + mid] += MOD;
                f[l + i] = (f[l + i] + tmp) % MOD;
                w = w * Wn % MOD;
            }
        }
    }
}
void mul(ll f[], ll g[]) {
    NTT(f, N, 1);
    NTT(g, N, 1);
    for (int i = 0; i < N; ++i) f[i] = f[i] * g[i] % MOD;
    NTT(f, N, -1);
    for (int i = 0; i < N; ++i) f[i] = f[i] * Q % MOD;
}
void solve0(int w) { // 先处理每一列的末尾与下一列的开头多算了多少
    for (int i = w; i <= n; i += w) {
        if (i + 1 > n) break;
        if (!a[i] || !a[i + 1]) {
            cur_ans -= a[i] + a[i + 1];
        }
    }
}
void solve(int w) { // 加上两列之间现在产生的贡献
    cur_ans += h[w];
}
void init_rev() {
    for (int i = 1; i < N; ++i)
        rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << (LG - 1));
}
void init_h() { // 计算h数组
    for (int i = 1; i <= n; ++i) g[i] = a[i];
    for (int i = 1; i <= n; ++i) {
        if (a[n - i + 1] == 0) f[i] = 1;
        else f[i] = 0;
    }
    mul(f, g);
    for (int i = 1; i <= n; ++i) {
        h[i] += f[n - i + 1];
    }
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> k >> s;
    init_rev();
    for (int i = 1; i <= n; ++i) {
        a[i] = s[i - 1] - '0';
    }
    for (int i = 1; i <= n; ++i) {
        if (a[i] == 0) start += a[i - 1] + a[i + 1];
    }
    init_h();
    for (int i = 1; i <= n; ++i) {
        cur_ans = start;
        solve0(i);
        solve(i);
        FUN.push_back(cur_ans);
    }
    sort(FUN.begin(), FUN.end(), greater<int>());
    cout << FUN[k - 1] << '\n';
    return 0;
}
```
