## 思路

两个集装箱必须放在不同区域，当且仅当它们的时间区间**部分相交**，即

$$
a_1<a_2<b_1<b_2
$$

这样得到一张冲突图，答案是：

- 如果图不是二分图，答案为 $0$；
- 否则答案为 $2^{\text{连通块数}}$。

难点是在不显式建 $O(n^2)$ 条边的情况下找出所有冲突。原来用 `set` 加区间集合来维护，这部分最复杂。其实只用一个栈就够了。

扫描时间轴，栈里存当前未离开的集装箱，按到达顺序排列，并且把已确定同色的相邻元素合并成**块**。

- **到达时**：自成一块入栈。
- **集装箱 $l$ 离开时**：栈中位于 $l$ 上方的元素都比 $l$ 晚到、晚走，必然与 $l$ 冲突。
  1. 把 $l$ 上方所有块依次弹出，每块的最底元素与 $l$ 连一条“异色”边（并查集带奇偶性）。这些块彼此同色，合并成一块。
  2. 此时 $l$ 所在块的顶必须是 $l$。否则 $l$ 上方还有和它同色的元素，两者又冲突，答案为 $0$。
  3. 把 $l$ 从其块中删掉，再把刚才合并出的块压回栈。

每次合并都会让块数减少，所以总复杂度是 $O(n\alpha(n))$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2000005, mod = 1000000007;
int L[N], bel[N], fa[N], sz[N], d[N], comp;

int find(int x) {
    if (fa[x] == x) return x;
    int r = find(fa[x]);
    d[x] ^= d[fa[x]];
    return fa[x] = r;
}

// 要求 x、y 异色；矛盾返回 false
bool link(int x, int y) {
    int a = find(x), b = find(y);
    if (a == b) return d[x] != d[y];
    if (sz[a] < sz[b]) swap(a, b);
    fa[b] = a, d[b] = d[x] ^ d[y] ^ 1, sz[a] += sz[b], comp--;
    return true;
}

int main() {
    int n;
    scanf("%d", &n);
    for (int i = 1; i <= n; i++) {
        int a, b;
        scanf("%d %d", &a, &b);
        L[b] = a;  // 右端点 b 对应的左端点
    }
    for (int i = 1; i <= 2 * n; i++) fa[i] = i, sz[i] = 1;
    comp = n;

    vector<pair<int, int>> st;  // 每个块: (最底元素, 最顶元素)，元素用左端点位置表示
    for (int t = 1; t <= 2 * n; t++) {
        if (!L[t]) {  // 左端点：自成一块入栈
            bel[t] = st.empty() ? 0 : st.back().second;  // bel[x]: x 下面紧邻的元素
            st.push_back({t, t});
            continue;
        }
        int l = L[t], bot = 0, top = 0;
        while (st.back().first > l) {  // l 上方的块，都与 l 冲突
            auto [b, tp] = st.back();
            st.pop_back();
            if (!link(l, b)) return puts("0"), 0;
            if (!top) top = tp;
            bot = b;
        }
        if (st.back().second != l) return puts("0"), 0;  // l 所在块里 l 上面还有同色元素
        if (st.back().first == l) st.pop_back();
        else st.back().second = bel[l];
        if (top) {  // 弹出的块合并成一块放回
            bel[bot] = st.empty() ? 0 : st.back().second;
            st.push_back({bot, top});
        }
    }
    int ans = 1;
    while (comp--) ans = ans * 2 % mod;
    printf("%d\n", ans);
}
```
