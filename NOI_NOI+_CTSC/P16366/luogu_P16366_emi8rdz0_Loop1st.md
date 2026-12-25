假设最终聊了 $k$ 个人，我们强制结束时间为 $k$，如果多了直接等就行。

令 $A_k = \sum\limits_{i=1}^k a_i, S_k=\sum\limits_{i=1}^k b_i, q_t$ 表示 $t$ 时刻结束后一共聊了多少人 ，那么 $k$ 的答案显然为 $A_k + kS_k - \sum\limits_{t}S_{q_t}$。那么目标变为最小化 $\sum S_{q_t}$。

若 $p_x = u, u \neq -1$，则强制要求 $q_{x - 1} = u$。设上一个强制要求的点是 $q_{y-1}=v$，对于 $t \in [y, x - 1)$，有 $q_t \in [\max(v, t + 1), u]$。这一段的贡献就是 $\min\limits_{i\in[\max(v,t+1),u]}S_i$。这些贡献都和 $k$ 无关，容易预处理。

设最后一次固定了 $q_{x-1}=u$，那么枚举最终人数 $k = u, u + 1, \dots, n$，贡献为 $\min\limits_{i\in [u, k]}S_i \times (u - x) + \sum\limits_{i=u+1}^k\min\limits_{j\in[i,k]}S_j$。容易单调栈维护。

时间复杂度 $\mathcal{O}(n)$。
```cpp
namespace Loop1st {
int n, p[N], top;
ll a[N], b[N], A[N], S[N], suf[N], ans = -inf, s1, s2;
struct Node {
    ll v;
    int cnt;
} stk[N];
void Main(int tc) {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i] >> b[i], A[i] = A[i - 1] + a[i], S[i] = S[i - 1] + b[i];
    int x = 0, u = 0;
    for (int i = 1; i <= n; i++) {
        cin >> p[i];
        if (p[i] != -1) {
            suf[p[i]] = S[p[i]];
            for (int j = p[i] - 1; j >= u; j--) suf[j] = min(S[j], suf[j + 1]);
            for (int t = x; t < i - 1; t++) s1 += suf[max(u, t + 1)];
            s1 += S[p[i]];
            x = i; u = p[i];
        }
    }
    if (!x) ans = 0;
    for (int i = 1; i <= u - x; i++) {
        int cnt = 1;
        while (top && stk[top].v >= S[u]) {
            cnt += stk[top].cnt;
            s2 -= stk[top].v * stk[top].cnt;
            top--;
        }
        stk[++top] = {S[u], cnt};
        s2 += S[u] * cnt;
    }
    ans = max(ans, A[u] + S[u] * u - s1 - s2);
    for (int k = u + 1; k <= n; k++) {
        int cnt = 1;
        while (top && stk[top].v >= S[k]) {
            cnt += stk[top].cnt;
            s2 -= stk[top].v * stk[top].cnt;
            top--;
        }
        stk[++top] = {S[k], cnt};
        s2 += S[k] * cnt;
        ans = max(ans, A[k] + S[k] * k - s1 - s2);
    }
    cout << ans << '\n';
}

}
```
