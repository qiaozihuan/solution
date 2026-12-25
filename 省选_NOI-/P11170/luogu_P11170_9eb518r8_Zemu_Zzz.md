赛时思路想的没那么复杂，就把这个问题转换成一个图上的最短路径问题，但这里的“最短路径”用的是异或运算，而不是常规的加法运算。

先构建一棵最小生成树，尝试确定边权，并使得每条边的路径代价等于给定的 $f(u_i, v_i)$。对于一个图的两点 $x$ 和 $y$，如果 $x$ 到 $y$ 的某条路径的异或代价是某个值，那么图中所有 $x$ 到 $y$ 的路径的异或值都具有相同的模 2 和相同的特征。因此，路径之间的异或值构成了一个线性方程组。

往细来说大概是这样，对于每条边 $(u_i,v_i)$，我们有：

$$f(u_i, v_i) = a_i$$

对于任意一条从 $u$ 到 $v$ 的路径，由路径上每条边的边权 $a_{e_i}$ 构成的异或和，必须等于给定的 $f(u,v)$。这可以表示为：

$$f(u, v) = a_{e_1} \oplus a_{e_2} \oplus \cdots \oplus a_{e_k}$$

其中 $(𝑒_1,𝑒_2,\cdots,𝑒_𝑘)$是从 $u$ 到 $𝑣$ 的路径上的边。

对于图中的每对节点，我们可以基于其路径建立一个方程。对于 $m$ 条边，我们可以写出如下方程组：

$$\begin{aligned}
f(u_1, v_1) &= a_1 \\
f(u_2, v_2) &= a_2 \\
&\vdots \\
f(u_k, v_k) &= a_{e_1} \oplus a_{e_2} \oplus \cdots \oplus a_{e_k}
\end{aligned}$$

将上述方程组转化为矩阵形式：

$$A \cdot x = b$$

其中 $A$ 是基于图的结构生成的系数矩阵，每一行代表一条路径上的边；$x$ 是包含所有边权 $a_i$ 的向量；$b$ 是包含所有已知的 $f(u_i, v_i)$ 的向量。

此时就可以通过高斯消元处理。在异或运算下，该方程组实际上是一个线性方程组，只不过运算是基于模 2 的加法运算：

$$\text{Gaus} \Rightarrow x = A^{-1} \cdot b$$

如果该方程组有解，则可以求出所有边权 $a_i$；如果无解，则表示不存在满足条件的边权分配。

那其实就很好办了，用并查集来维护每个点所在的连通分量，以及当前点到其祖先节点的异或值。对于每条边 $(u_i, v_i, f(u_i, v_i))$，首先检查 $u_i$ 和 $v_i$ 是否已经连通。如果不连通，则将其合并，并记录边的异或值。如果已经连通，则检查路径的异或值是否与 $f(u_i, v_i)$ 相符。如果不符，则说明无解。

时间复杂度为 $O(\alpha(n))$，其中 $\alpha(n)$ 是反阿克曼函数。但好像实际应用里跟常数差不多。空间复杂度很明显就是 $O(n)$ 了，存并查集结构。

赛时代码：

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct UF {
    vector<int> p, r, x;
    UF(int n) : p(n), r(n, 0), x(n, 0) {
        for (int i = 0; i < n; ++i) p[i] = i;
    }
    int fnd(int a) {
        if (p[a] != a) {
            int rt = fnd(p[a]);
            x[a] ^= x[p[a]];
            p[a] = rt;
        }
        return p[a];
    }
    bool uni(int a, int b, int v) {
        int ra = fnd(a), rb = fnd(b);
        if (ra == rb) return false;
        if (r[ra] > r[rb]) {
            p[rb] = ra;
            x[rb] = v ^ x[a] ^ x[b];
        } else if (r[ra] < r[rb]) {
            p[ra] = rb;
            x[ra] = v ^ x[a] ^ x[b];
        } else {
            p[rb] = ra;
            x[rb] = v ^ x[a] ^ x[b];
            r[ra]++;
        }
        return true;
    }
    bool con(int a, int b) {
        return fnd(a) == fnd(b);
    }
    int get(int a, int b) {
        return x[a] ^ x[b];
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    
    int n, m;
    cin >> n >> m;
    UF uf(n);
    vector<tuple<int, int, int>> e(m);
    for (int i = 0; i < m; ++i) {
        int u, v, f;
        cin >> u >> v >> f;
        e[i] = {u - 1, v - 1, f};
    }
    for (auto &[u, v, f] : e) {
        if (uf.con(u, v)) {
            if (uf.get(u, v) != f) {
                cout << "No\n";
                return 0;
            }
        } else {
            uf.uni(u, v, f);
        }
    }
    cout << "Yes\n";
    for (auto &[u, v, f] : e) {
        cout << f << " ";
    }
    cout << "\n";
    return 0;
}
```
