[题目传送门](https://www.luogu.com.cn/problem/P17223)

## 题意
给定有向无环图（DAG），定义不可达节点集：集合中任意两个不同节点 $u, v$，$u$ 不能到达 $v$，$v$ 也不能到达 $u$。求这个集合的最大大小。

多组测试数据。
$1 \le T \le 500,\ 1 \le n \le 100,\ m \le \dfrac{n(n-1)}{2}$，所有数据 $m$ 之和小于 $500000$。

## 思路

本题要求 DAG 中**最大不可达节点集**的大小，也就是偏序集上的**最大反链**。

根据 **Dilworth 定理**：

$$\text{最大反链大小} = \text{最小链覆盖数}$$

其中：

- **链**：序列中任意两点可比较，即前面的点可达后面的点；
- **反链**：任意两点不可比较，即本题的不可达节点集。

---

### 最小链覆盖的求法

对于 DAG 的**可相交最小链覆盖**，经典做法是：

1. 先求 DAG 的**传递闭包**，得到所有 $u \to v$ 的可达关系；
2. 构造二分图：左部、右部都是原图 $n$ 个点，若 $u$ 可达 $v$，则连边 $u_{\text{左}} \to v_{\text{右}}$；
3. 设二分图最大匹配为 $M$，则：

$$\text{最小链覆盖数} = n - M$$

因此答案就是：

$$\text{ans} = n - M$$

---

### 具体步骤

- 用 **Floyd–Warshall** 求传递闭包；
- 用传递闭包建二分图；
- 用**匈牙利算法**求最大匹配；
- 输出 $n - M$。

---

### 复杂度

传递闭包 $O(n^3)$，匈牙利算法 $O(n^3)$，总复杂度：

$$O(T \cdot n^3)$$

由于 $n \le 100$，可以通过。

---

## 代码

```cpp
#include <iostream>
#include <cstring>
using namespace std;

const int MX = 105;
bool rc[MX][MX];
bool g[MX][MX];
int mt[MX];
bool vs[MX];
int n, m;

void fw() {
    for (int k = 1; k <= n; ++k)
        for (int i = 1; i <= n; ++i)
            if (rc[i][k])
                for (int j = 1; j <= n; ++j)
                    if (rc[k][j])
                        rc[i][j] = true;
}

bool bp(int u) {
    for (int v = 1; v <= n; ++v) {
        if (g[u][v] && !vs[v]) {
            vs[v] = true;
            if (mt[v] == -1 || bp(mt[v])) {
                mt[v] = u;
                return true;
            }
        }
    }
    return false;
}

int mb() {
    memset(mt, -1, sizeof(mt));
    int r = 0;
    for (int u = 1; u <= n; ++u) {
        memset(vs, 0, sizeof(vs));
        if (bp(u)) r++;
    }
    return r;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;
    while (T--) {
        cin >> n >> m;
        memset(rc, 0, sizeof(rc));
        memset(g, 0, sizeof(g));

        for (int i = 0; i < m; ++i) {
            int u, v;
            cin >> u >> v;
            rc[u][v] = true;
        }

        fw();

        for (int i = 1; i <= n; ++i)
            for (int j = 1; j <= n; ++j)
                if (rc[i][j])
                    g[i][j] = true;

        cout << n - mb() << '\n';
    }
    return 0;//完结撒花！！！
}
点个赞吧
