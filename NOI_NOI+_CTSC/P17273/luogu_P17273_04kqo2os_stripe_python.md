到底是谁在会这种抽象观察性质分讨题？

给排列拍到二维折线图。对于一个单调段，一次操作是让一个点上山 / 下山。对于波峰 / 波谷，点的通行是单向的，这是因为极值点两侧值不同，极值可以跨越但是路径不可逆。

![](https://cdn.luogu.com.cn/upload/image_hosting/d70skse3.webp)

找出所有单向通行的位置，那么问题大体上抽象成，有 $n$ 个点的一条链，有些边被定向，然后询问联动下是否能走到同一点。

不妨考虑 $k=2$。这种题一般是必要条件拼拼乐，观察一些情况：

- $S=T$ 或者 $\to S  \leftrightarrow T$ 或者 $S \leftrightarrow T \gets$ 赢了。
- $S \to \cdots \to T$ 或者 $S \gets \cdots \gets T$ 赢了。
- $S \gets \cdots \to T$ 输了，先判掉这种。
- $\to S \to \cdots \gets T$ 赢了，移动 $T$ 的时候 $S$ 会被卡住。
- $S$ 往右和 $T$ 往左迈的第一步是一样的，将两个点卡在某条边处就赢了。
- $l \gets S \to m \gets T \to r$。我们让 $S$ 跑到 $m$ 并且 $T$ 跑不过 $S$ 就赢了，也就是 $S \to m$ 的距离短于 $T \to r$ 的距离。同理判掉 $T \to m$ 和 $S \to l$ 的比较。

考虑 $k$ 一般的情况，我们总能找到一个分界点，使得左侧的行为和 $S$ 一致，右侧的行为和 $T$ 一致，所以直接给最左最右点拉出来判就是充要的，转化为 $k=2$。

实现可以扫出来每个点两侧最近的有向边，然后把上面条件填进代码里。复杂度 $O(n)-O(1)$。

```cpp line-numbers
const int N = 2e5 + 5;
enum {L, R};
int n, a[N], b[N];  
int pR[N], sL[N], p[N], s[N];

bool exists_program(vector<int> _q) {
    int x = _q[0] + 1, y = _q.back() + 1;
    if (x == y) return true;
    if (sL[x] == sL[y] || pR[x] == pR[y]) return true;
    if (s[x] >= y || p[y] <= x) return true;
    if (sL[x] < pR[y]) return false;
    if ((a[x] < a[x + 1]) == (a[y] < a[y - 1])) return true;
    if (b[p[x]] == R || b[s[y]] == L) return true;
    if (x - p[x] > y - p[y]) return true;
    if (s[y] - y > s[x] - x) return true;
    return false;
}

void initialize(vector<int> _a) {
    copy(all(_a), a + 1), n = _a.size();
    fill(b + 1, b + n + 1, -1); b[1] = R, b[n] = L;
    for (int i = 2; i < n; i++) {
        if (a[i - 1] < a[i] && a[i] > a[i + 1]) {  
            if (a[i - 1] < a[i + 1]) b[i] = L;
            else b[i] = R;  
        } 
        if (a[i - 1] > a[i] && a[i] < a[i + 1]) {
            if (a[i - 1] > a[i + 1]) b[i] = L;  
            else b[i] = R; 
        }
    }
    for (int i = 1; i <= n; i++) {
        pR[i] = (b[i] == R) ? i : pR[i - 1]; 
        p[i] = (b[i] != -1) ? i : p[i - 1];
    }
    for (int i = n; i >= 1; i--) {
        sL[i] = (b[i] == L) ? i : sL[i + 1];
        s[i] = (b[i] != -1) ? i : s[i + 1];
    }
} 
```
