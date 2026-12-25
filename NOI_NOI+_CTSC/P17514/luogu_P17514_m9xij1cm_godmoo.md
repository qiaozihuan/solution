数据范围一眼网络流。来化简这个限制，注意到：

$$\begin{align*}
c_P + c_Q + D &= c_P + c_Q + (x_P - x_Q) ^ 2 + (y_P - y_Q) ^ 2 + (z_P - z_Q) ^ 2 \\
&\equiv (c_P + x_P + y_P + z_P) + (c_Q + x_Q + y_Q + z_Q) \\
&= (c_P + s_P) + (c_Q + s_Q) \pmod 2.
\end{align*}$$

其中 $s_P = x_P + y_P + z_p$。设 $t_P = (s_P + c_P) \bmod 2$，故原限制等价于 $P \cup \{Q \mid d ^ 2(P, Q) = D\}$ 内的所有点的 $t$ 值相同。

这是一个关于 $t$ 值的集合划分模型：

- 需要将所有元素划分到两个点集 $T_0, T_1$，
- 将元素 $P$ 划分入 $T_x$ 有贡献 $f(P, x)$，
- 存在若干元素集 $S$，将 $S$ 中元素**全部**划入 $T_x$ 有贡献 $g(S, x)$，
- 需要最大化总贡献。

具体建模参考 [P1361](https://www.luogu.com.cn/problem/P1361)。点数大概是 $3n$，边数是点数的 $32$ 倍左右（以固定点 $P$ 为中心只需考虑周围的 $3 ^ 3 - 1 = 26$ 个点），Dinic 求最小割可以通过。

::::success[Code]
```cpp
#define eb emplace_back
const int V = 105; const ll INF = 1e18;
int n, m, h, vol, sx[V], sy[V], sz[V], s[V];
ll A[8][V];

int main() {
    // file(...);
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> n >> m >> h, vol = n * m * h;
    auto id = [&](int x, int y, int z) { return (x - 1) * m * h + (y - 1) * h + (z - 1); };
    for(int k = 0; k < 8; k++) for(int x = 1; x <= n; x++) for(int y = 1; y <= m; y++) for(int z = 1; z <= h; z++) cin >> A[k][id(x, y, z)];
    for(int x = 1; x <= n; x++) for(int y = 1; y <= m; y++) for(int z = 1; z <= h; z++) {
        int t = id(x, y, z);
        sx[t] = x, sy[t] = y, sz[t] = z, s[t] = (x ^ y ^ z) & 1;
    } vector<array<vector<int>, 4>> vec(vol);
    for(int P = 0; P < vol; P++) for(int Q = 0; Q < P; Q++) {
        int d = (sx[P] - sx[Q]) * (sx[P] - sx[Q]) + (sy[P] - sy[Q]) * (sy[P] - sy[Q]) + (sz[P] - sz[Q]) * (sz[P] - sz[Q]);
        if(d >= 1 && d <= 3) vec[P][d].eb(Q), vec[Q][d].eb(P);
    } int cnt = 0;
    for(int P = 0; P < vol; P++) for(int d = 1; d <= 3; d++) if(!vec[P][d].empty()) cnt++;
    mf_graph<ll> G(vol + 2 * cnt + 2);
    int S = vol + 2 * cnt, T = S + 1, cur = vol;
    ll sum = 0;
    for(int P = 0; P < vol; P++) {
        ll u = A[s[P]][P], v = A[s[P] ^ 1][P];
        for(int d = 1; d <= 3; d++) if(vec[P][d].empty()) u += A[2 * d + s[P]][P], v += A[2 * d + (1 - s[P])][P];
        sum += u + v, G.add(S, P, u), G.add(P, T, v);
    } for(int P = 0; P < vol; P++) for(int d = 1; d <= 3; d++) if(!vec[P][d].empty()) {
        ll u = A[2 * d + s[P]][P], v = A[2 * d + (s[P] ^ 1)][P];
        sum += u + v;
        int X = cur++, Y = cur++;
        G.add(S, X, u), G.add(Y, T, v), G.add(X, P, INF), G.add(P, Y, INF);
        for(int Q : vec[P][d]) G.add(X, Q, INF), G.add(Q, Y, INF);
    } cout << sum - G.flow(S, T) << endl;
    return 0;
}
```
::::
