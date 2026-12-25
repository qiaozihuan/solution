提供一种更为简洁的随机方式。

### 思路

考虑局面中只有竖车，那么剩余一些 $2\times x$ 的长方形。对于一个横跨度为 $i$ 的长方形，其内部摆放方案有 $f_i=f_{i-1}+f_{i-2}$ 种（不能放 $\begin{bmatrix}\tt\#\#.\\\tt.\#\#\end{bmatrix}$，每次要么放一个竖条要么并排两个横条）。那么一种局面的方案数为所有连续段长度的 $f$ 之积。

考虑将两个长为 $99$ 的方案通过中间一个竖条合并，那么总方案数就是两边相乘。随机 $x$ 种局面能求得答案的概率为 $\cfrac{x^2}{10^9+7}$，显然 $x$ 不会很大。

现在考虑如何均匀地随机。因为 $f_0=f_1=1$，所以只需要随机长度 $\ge 2$ 的连续段。再取一个概率 $P$，表示在当前连续段长度 $\ge 2$ 时新开一个连续段的概率。

取 $P=\frac{1}{13}$ 时最快，连续四次提交的运行时间分别为：111ms,134ms,118ms,142ms。

### 代码

```cpp
#define lll __int128
const ll N = 105, n = 99, MOD = 1e9 + 7;
ll mod(ll x) {
    return x % MOD;
}
ll qpow(ll bs, ll k) {
    ll ret = 1;
    while (k) {
        if (k & 1)
            ret = mod(ret * bs);
        bs = mod(bs * bs), k >>= 1;
    }
    return ret;
}
ll m, f[N];
mt19937 rd(time(0));
lll rdst() {
    lll ret = 0, bs = 1;
    ll lst = -1;
    for (ll i = 0; i < 100; i++, bs <<= 1)
        if (i - lst > 2 && !(rd() % 13))
            ret |= bs, lst = i;
    return ret;
}
ll calc(lll st) {
    ll ret = 1;
    for (ll i = 0, c = 0; i < n; i++) {
        if (st >> i & 1) {
            c = 0;
            continue;
        }
        c++;
        if (i + 1 == n || st >> i + 1 & 1)
            ret = mod(ret * f[c]);
    }
    return ret;
}
void print(lll st) {
    for (ll i = 0; i < n; i++)
        cout << (st >> i & 1 ? '#' : '.');
}
unordered_map<ll, lll> st;
void write(lll x) {
    if (x > 9)
        write(x / 10);
    cerr << char(x % 10 + '0');
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> m;
    if (!m)
        return cout << "##.\n.##\n", 0;
    f[0] = f[1] = 1;
    for (ll i = 2; i <= n; i++)
        f[i] = mod(f[i - 1] + f[i - 2]);
    while (1) {
        lll t = rdst();
        ll w = calc(t), w1 = mod(m * qpow(w, MOD - 2));
        st[w] = t;
        if (st.count(w1)) {
            lll t1 = st[w1];
            print(t1), cout << '#', print(t), cout << '\n';
            print(t1), cout << '#', print(t), cout << '\n';
            return 0;
        }
    }
    return 0;
}
```
