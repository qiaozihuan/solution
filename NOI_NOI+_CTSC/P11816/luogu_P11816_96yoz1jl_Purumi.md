我们考虑每次操作：

```cpp
(i,j,k) -> (i+1,j,k)
(i,j,k) -> (i,j+1,k)
(i,j,k) -> (i,j,k+1)
```

也就是说，一个数字只能往坐标更大的地方走。比如 `(3,2,5)` 的数，永远不可能跑到 `(2,2,5)`，因为第一维变小了。

我们考虑一个点 $I$ ,定义集合 $S(I)$：只要一个点在 $S(I)$ 里面，那么它左下前方所有点也都在 $S(I)$ 里面，且点 $I$ 是最右上后的点。显然，外面的棋子不能移动至这个区域。

所以，对于任意一个这样的 $S$，它最终拥有的总数不能比初始更多：

```cpp
sum_b(S) <= sum_a(S)
```

我们可以用最大流最小割定理证明，这个条件不仅必要，而且充分。

后面的思路就很一目了然了： $A$ 很大，$B,\ C$ 很小，所以可以根据 $A$ 一维一维 dp。每层的状态数只有 $C_{12}^6=924$。

思路就是记 `w[i][s]` 为第 $i$ 层选择状态 $s$ 时，这一层的 $d$ 总和 (定义 `d[i][j][k] = a[i][j][k] - b[i][j][k]`)。然后定义`dp[s]` 为处理到当前层，并且当前层状态为 $s$ 时，前面所有层的最小 $d$ 总和，则：

```cpp
new_dp[s] = w[i][s] + min(dp[t])，其中 t >= s
```

这里 $t$ 和 $s$ 的大小比较是优超关系。

最后的判断：跑完整个 A 层之后，取所有状态的最小值 `MIN = min(dp[s])`，若 `MIN<0` 则为 `NIE`，否则 `TAK`。

核心代码：

```cpp
struct Solver {
    int A, B, C;
    int M;
    int base;
    vector<vector<int> > prof;
    vector<int> id;
    vector<int> area;
    vector<int> order;
    vector<vector<int> > bigger;
    int encode(const vector<int>& h) {
        int res = 0;
        int mul = 1;
        for (int x: h) {
            res += x * mul;
            mul *= base;
        }
        return res;
    }
    void gen_profiles_dfs(int pos, int last, vector<int>& h) {
        if (pos == B) {
            prof.push_back(h);
            return;
        }
        for (int x = last; x >= 0; x--) {
            h[pos] = x;
            gen_profiles_dfs(pos + 1, x, h);
        }
    }
    void build_profiles() {
        base = C + 1;
        int total_code = 1;
        for (int i = 0; i < B; i++)
            total_code *= base;

        id.assign(total_code, -1);
        prof.clear();
        vector<int> h(B);
        gen_profiles_dfs(0, C, h);
        M = (int)prof.size();
        area.assign(M, 0);
        for (int i = 0; i < M; i++) {
            int code = encode(prof[i]);
            id[code] = i;
            for (int x: prof[i])
                area[i] += x;
        }

        order.resize(M);
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int x, int y) {
            return area[x] > area[y];
        });

        bigger.assign(M, {});

        for (int idx = 0; idx < M; idx++) {
            vector<int> h = prof[idx];
            for (int j = 0; j < B; j++) {
                if (h[j] == C)  continue;
                h[j]++;
                bool ok = true;
                if (j > 0 && h[j - 1] < h[j])
                    ok = false;
                if (j + 1 < B && h[j] < h[j + 1])
                    ok = false;
                if (ok) {
                    int code = encode(h);
                    int nxt = id[code];
                    bigger[idx].push_back(nxt);
                }
                h[j]--;
            }
        }
    }

    vector<ll> get_layer_weight(const vector<ll>& d) {
        vector<vector<ll> > row_pref(B, vector<ll>(C + 1, 0));
        for (int j = 0; j < B; j++) {
            for (int k = 1; k <= C; k++)
                row_pref[j][k] = row_pref[j][k - 1] + d[j * C + (k - 1)];
        }
        vector<ll> w(M, 0);
        for (int s = 0; s < M; s++) {
            ll sum = 0;
            for (int j = 0; j < B; j++)
                sum += row_pref[j][prof[s][j]];
            w[s] = sum;
        }
        return w;
    }

    vector<ll> get_best_superset_min(const vector<ll>& dp) {
        vector<ll> best = dp;
        for (int idx: order) {
            for (int nxt: bigger[idx])
                best[idx] = min(best[idx], best[nxt]);
        }
        return best;
    }

    bool solve_one() {
        cin >> A >> B >> C;
        build_profiles();
        vector<vector<ll> > diff(A, vector<ll>(B * C, 0));
        for (int i = 0; i < A; i++)
            for (int j = 0; j < B; j++)
                for (int k = 0; k < C; k++)
                    cin >> diff[i][j * C + k];
        for (int i = 0; i < A; i++)
            for (int j = 0; j < B; j++)
                for (int k = 0; k < C; k++) {
                    ll x;
                    cin >> x;
                    diff[i][j * C + k] -= x;
                }
        vector<ll> dp(M, INF);
        for (int i = 0; i < A; i++) {
            vector<ll> w = get_layer_weight(diff[i]);
            if (i == 0)
                dp = w;
            else {
                vector<ll> best = get_best_superset_min(dp);
                vector<ll> ndp(M, INF);
                for (int s = 0; s < M; s++) {
                    ndp[s] = best[s] + w[s];
                }
                dp.swap(ndp);
            }
        }
        ll mn = *min_element(dp.begin(), dp.end());
        return mn >= 0;
    }
};
```
