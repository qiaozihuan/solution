## Sol

不看题解补完了这题。

---

一开始看操作次数发现是线性的，考虑直接比较相邻两数判定父子关系，但相邻数字不一定直接相连，所以 ban 了这个想法。

考虑到这个题的中序遍历性质、雷霆整除要求很像笛卡尔树的构造（只在“雷霆整除要求上”不大一致），于是乱猜猜，把构造笛卡尔树时限制堆性质的条件改成了加入点整除右链目前 back 的点时排除（其他约束条件、换儿子方法不改），然后模一下样例，之后就过了（？）。

---

考虑这种构造为什么是对的。由笛卡尔树的构造，不难想到如果能“在右链上找到一个合法点使其整除加入点 / 冒成最上面的点后可以整除下面的儿子”，那么这个树的合法性绝对保障。

如果能“在右链上找到一个合法点使其整除加入点”，那么这个的正确性是 trivial 的，不过多考虑；如果冒到了顶端就有点难想了，不过也还好。

设当前右链顶端为 $u$。由于 $u$ 是区间 $[u,i-1]$ 的根，所以这一段 $\gcd$ 就是 $S_u$。加入 $i$ 后，区间 $[u,i]$ 的 $\gcd$ 也必须等于其中某个数。如果这个数是 $S_i$，就有 $S_i\mid S_u$，此时可以让 $i$ 冒到 $u$ 上面，也就是弹栈；否则，这个数一定是前面某个点的值。但 $S_u$ 本来就整除 $[u,i-1]$ 内所有数，而区间 $\gcd$ 又整除 $S_u$，所以它只能恰好等于 $S_u$。于是有 $S_u\mid S_i$，可以停止弹栈，把 $i$ 接到 $u$ 下面；如果一路弹到了最上面，同理就说明 $S_i$ 整除原来的根；而原来的根整除整棵树，所以直接让 $i$ 成为新根也是合法的。

每个点只会入栈、出栈各一次，查询次数对，时间复杂度线性。

---

```cpp line-numbers
// #include "popa.h"
#include <bits/stdc++.h>
#define sfr return cerr << "safe\n", 0;
#define sf_void return cerr << "safe\n", void();
using namespace std;
using ll = long long;
using i128 = __int128;
using pr = pair<int, int>;
using prt = tuple<int, int>;
using tpt = tuple<int, int, int>;

auto query(int a, int b, int c, int d) -> int;

auto solve(int n, int *Left, int *Right) -> int {
    // ios::sync_with_stdio(false);
    // cin.tie(nullptr), cout.tie(nullptr);
    // cin >> n;
    vector<int> l(n + 5), r(n + 5);
    vector<int> stk; stk.reserve(n + 5);
    // for (int i = 1; i <= n; ++i) cin >> a[i];
    stk.emplace_back(0); r[0] = 1;
    stk.emplace_back(1);
    for (int i = 2; i <= n; ++i) {
        while (!stk.empty() && ((stk.back() != 0) && (query(stk.back() - 1,i - 1, i - 1, i - 1)))) {
            int u = stk.back(); stk.pop_back();
            int f = stk.back();
            r[f] = i;
            r[u] = l[i];
            l[i] = u;
        }
        r[stk.back()] = i;
        stk.emplace_back(i);
    }
    for (int i = 1; i <= n; ++i) {
        Left[i - 1] = (l[i] == 0 ? -1 : l[i] - 1), Right[i - 1] = (r[i] == 0 ? -1 : r[i] - 1);
    }
    return r[0] - 1;
}
```
