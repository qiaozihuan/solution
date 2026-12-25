考虑先刻画三角形合法的条件。容易发现三个点按 $x$ 排序后，若 $y$ 单调递增或单调递减是无法画出矩形的，否则，让矩形上下边界分别为 $y$ 的最大值和最小值即可。

我们不妨称 $y$ 先下降在上升的三角形为 `v` 型，先上升再下界的为 `^` 型。考虑从中间的那个点入手，我们发现一个点只能作为至多一个 `v` 型的中间点，以及至多一个 `^` 型的中间点，否则必然有交。

然后我们对于每个点取其左边和右边其它最近的合法点构成 `v` 型和 `^` 型，就肯定不会有交，具体可以自己手玩一下。

那么用单调栈扫一下即可，时间复杂度 $\mathcal{O}(n\log n)$。
```cpp
namespace Loop1st {
int n, stk[N], top, L[N], R[N];
struct Node {
    int x, y, id;
    bool operator < (const Node &A) const {
        return x < A.x;
    }
} a[N];
void Main(int tc) {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i].x >> a[i].y, a[i].id = i;
    sort(a + 1, a + n + 1);
    vector<array<int, 3>>ans;
    top = 0;
    for (int i = 1; i <= n; i++) {
        L[i] = R[i] = 0;
        while (top && a[stk[top]].y < a[i].y) R[stk[top--]] = i;
        if (top) L[i] = stk[top];
        stk[++top] = i;
    }
    for (int i = 1; i <= n; i++) if (L[i] && R[i]) ans.push_back({L[i], i, R[i]});
    top = 0;
    for (int i = 1; i <= n; i++) {
        L[i] = R[i] = 0;
        while (top && a[stk[top]].y > a[i].y) R[stk[top--]] = i;
        if (top) L[i] = stk[top];
        stk[++top] = i;
    }
    for (int i = 1; i <= n; i++) if (L[i] && R[i]) ans.push_back({L[i], i, R[i]});
    cout << (int)ans.size() << '\n';
    for (auto [u, v, w] : ans) cout << a[u].id << ' ' << a[v].id << ' ' << a[w].id << '\n';
}

}
```
