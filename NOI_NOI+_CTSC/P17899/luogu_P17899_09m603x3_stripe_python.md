> 给定 $1\sim n$ 的排列 $a_i$，$q$ 次询问给出 $l,r$，求
> $$
> \max_{l \le i<j \le r} \varphi(a_i \times a_j)
> $$
> $n,q \le 5\times 10^5$，5.5 秒，1024 MB。

根据 $\varphi$ 的容斥求法，我们有
$$
\varphi(x \times y)=\dfrac{\varphi(x)\varphi(y)\gcd(x,y)}{\varphi(\gcd(x,y))}
$$
枚举 $k\mid \gcd(a_i,a_j)$ 只保留 $k \mid a_i$ 的 $i$。带系数 $\frac{k}{\varphi(k)}$，问题转化为 $\max \limits_{l \le i\ne j \le r} \varphi(a_i)\varphi(a_j)$。

需要说明，若实际上 $\gcd(a_i,a_j)=mk$ 且 $m \ge 2$，前面的系数变为 $\frac{mk}{\varphi(mk)} \ge \frac{mk}{m \times \varphi(k)}=\frac{k}{\varphi(k)}$，从而只限制 $k \mid a_i$ 错解不优。

对每个 $i$ 只保留左右最近 $\ge \varphi(a_i)$ 的 $j$，支配对只有 $O(n)$ 个。拍到 $(l,r)$ 二维平面，转化为 2-side 矩形求 $\min$，扫描线树状数组即可。

枚举 $k$ 并限定 $k \mid a_i$ 是调和型枚举，加上扫描线复杂度 $O(n \log^2 n)$。

```cpp line-numbers
const int N = 5e5 + 5;
int n, q, a[N], f[N], pos[N]; i64 ans[N];
vector<pair<int, i64>> P[N];  // (y, w)
vector<pair<int, int>> Q[N];  // (y, id)

bitset<N> s;
vector<int> p;
void prework() {
    s.set(), s[0] = s[1] = 0, f[1] = 1;
    for (int i = 2; i <= n; i++) {
        if (s[i]) p.pb(i), f[i] = i-1;
        for (int j : p) {
            if (i*j > n) break;
            s[i*j] = 0;
            if (i % j == 0) {
                f[i*j] = f[i] * j; break;
            }
            f[i*j] = f[i] * f[j];
        }
    }
}

struct BIT {
    i64 a[N];
    void add(int x, i64 c) {
        for (; x <= n; x += lowbit(x)) chkmax(a[x], c);
    }
    i64 ask(int x) {
        i64 res = 0;
        for (; x >= 1; x -= lowbit(x)) chkmax(res, a[x]);
        return res;
    }
} T;

void _main() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i], pos[a[i]] = i;
    cin >> q; prework();
    for (int i = 1, l, r; i <= q; i++) 
        cin >> l >> r, Q[l].pb(r, i);
    for (int k = 1; k <= n; k++) {
        vector<int> b;
        for (int i = k; i <= n; i += k) b.pb(pos[i]);
        sort(all(b));
        auto add = [&](int x, int y) -> void {
            P[x].pb(y, 1LL * f[a[x]] * f[a[y]] * k/f[k]);
        };
        vector<int> st;  
        for (int i : b) {
            while (!st.empty() && f[a[st.back()]] < f[a[i]]) st.pop_back();
            if (!st.empty()) add(st.back(), i);
            st.pb(i);
        }
        st.clear(), reverse(all(b));
        for (int i : b) {
            while (!st.empty() && f[a[st.back()]] <= f[a[i]]) st.pop_back();
            if (!st.empty()) add(i, st.back());
            st.pb(i);
        }
    }
    for (int x = n; x >= 1; x--) {
        for (auto [y, w] : P[x]) T.add(y, w);
        for (auto [y, id] : Q[x]) ans[id] = T.ask(y);
    }
    for (int i = 1; i <= q; i++) cout << ans[i] << '\n';
}
```
