教练只需要讲题的时候上去口胡两句就行了，而学生们补题时考虑的就多了。

# 思路分析

我们考虑一个原树上的无根完美二叉树，设其深度最小的节点为 $r$，重心（即能让无根完美二叉树变为完美二叉树的根）为 $u$。

1. $u=r$

2. $u$ 在 $r$ 子树内部。

对于第一种考虑直接从二个儿子处求出，对于第二种考虑一个类似延后计算的，把 $u$ 需要构成完美二叉树，但是在子树外的部分记录在状态中传上去，然后再 $r$ 中结算。

设 $h_u$ 为将子树 $u$ 分为若干完美二叉树的方案数。

设 $f_{u,j}$ 表示 $u$ 子树内有一个以 $u$ 为重心的完美二叉树，深度为 $j$ 将子树 $u$ 分为若干完美二叉树的方案数。

设 $g_{u,j}$ 表示 $u$ 为一个完美二叉树的重心，但是完美二叉树在 $u$ 子树外的部分需要 $u$ 的父亲给 $u$ 一个深度为 $j$ 的完美二叉树，这个时候子树 $u$ 分为若干完美二叉树的方案数。

考虑转移，对于 $f_{u,i}$，考虑枚举两个儿子 $s_1,s_2$ 进行转移。

$$f_{u,j}=f_{s_1,j-1}f_{s_2,j-1}\prod_{s\in son(u),s\ne s_1,s\ne s_2}h_s$$

初始状态为 $f_{u,0}=1$，注意这种状态不需要枚举两个儿子，但需要乘 $\prod h_s$ 来计算子树的可能性。

对于 $g_{u,j}$，考虑这个对子树外部分需求的来源，如果是 $u$ 本身，则枚举一个儿子 $v$，有转移：

$$g_{u,j}\gets f_{v,j}\prod_{s\in son(u),s\ne v}h_s$$

若个这个需求来自某个儿子 $s_1$，则需要再 $u$ 下面额外拼一个深度为 $j$ 的子树 $s_2$，剩下一个深度为 $j$ 的子树传递给父亲，有转移：

$$g_{u,j}\gets g_{s_1,j+1}f_{s_2,j}\prod_{s\in son(u),s\ne s_1,s\ne s_2}h_s$$

$g_{u,0}$ 则表示 $u$ 的父亲为 $u$ 所属完美二叉树的叶子节点，不需要继续传递了。

好的，考虑计算答案 $h_u$。考虑 $u$ 最后所属的完美二叉树连通块的重心 $r$。

若 $u=r$，即可以直接从 $f$ 来计算，有 $h_u\gets \sum f_{u,i}$。

若 $r$ 在 $u$ 子树内，再考虑分情况，如果 $u$ 为完美二叉树的叶子，或者不是：

对于前者，情况等同于枚举儿子 $v$，然后计算：

$$h_u\gets g_{v,0}\prod_{s\in son(u),s\ne v}h_s$$

对于后者，则需要枚举三个儿子 $s_{1/2/3}$，分别表示对 $u$ 需要子树的来源，和 $u$ 子树为了“交差”所选择接上的两个子树。

$$h_u\gets \sum g_{s_1,j}f_{s_2,j-1}f_{s_3,j-1}\prod_{s\in son(u),son\ne s_{1/2/3}}h_s$$

至此，我们就把所有情况讨论完啦，考虑优化转移：

显然是不能直接枚举的，如果先计算 $\prod h_s$ 然后撤销，但是时间复杂度不优且需要处理 $h_u=0$ 的情况。

其实可以设计简单的 dp。以第一种情况为例，设  $p_{i,j}$ 表示 $u$ 前 $i$ 个儿子选择了 $j$ 个 $f$ 剩下的选择 $h$ 乘起来的所有方案之和，可以简单讨论，转移中同时设计 $f,g$ 的需要区分开，这一部分比较麻烦，当然也有很多不同的写法。

总而言之最后优化到了仅和状态有关。$f,g$ 的第二维不超过 $O(\log n)$ 级别。所以总复杂度为 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10;
const int mod = 1e9 + 7;
typedef long long ll;
vector<int>G[N];
void add(int x, int y) {
    G[x].push_back(y);
}
int n;
ll f[N][20], g[N][20], ans[N], tmp[8];
void clear() {
    for (int i = 1; i <= n; i++) {
        ans[i] = 0;
        G[i].clear();
        for (int j = 0; j <= 19; j++) {
            f[i][j] = g[i][j] = 0;
        }
    }
    return;
}
void dfs(int x, int fa) {
    f[x][0] = 1;
    for (auto y : G[x]) {
        if (y == fa) {
            continue;
        }
        dfs(y, x);
        f[x][0] = (f[x][0] * ans[y]) % mod;
    }
    for (int i = 1; i <= 19; i++) {
        tmp[0] = 1;
        tmp[1] = tmp[2] = 0;
        for (auto y : G[x]) {
            if (y == fa) {
                continue;
            }
            for (int j = 2; j >= 0; j--) {
                tmp[j] = tmp[j] * ans[y] % mod;
                if (j) {
                    tmp[j] = (tmp[j] + tmp[j - 1] * f[y][i - 1] % mod) % mod;
                }
            }
        }
        f[x][i] = tmp[2];
    }
    for (int i = 0; i <= 19; i++) {
        tmp[0] = 1, tmp[1] = 0;
        for (auto y : G[x]) {
            if (y == fa) {
                continue;
            }
            for (int j = 1; j >= 0; j--) {
                tmp[j] = tmp[j] * ans[y] % mod;
                if (j) {
                    tmp[j] = (tmp[j] + tmp[j - 1] * f[y][i] % mod) % mod;
                }
            }
        }
        g[x][i] = tmp[1];
    }
    for (int i = 0; i <= 19; i++) {
        tmp[0] = 1, tmp[1] = tmp[2] = tmp[3] = 0;
        for (auto y : G[x]) {
            if (y == fa) {
                continue;
            }
            for (int j = 3; j >= 0; j--) {
                tmp[j] = tmp[j] * ans[y] % mod;
                if ((j & 1)) {
                    tmp[j] = (tmp[j] + tmp[j - 1] * f[y][i] % mod) % mod;
                }
                if (((j >> 1) & 1) && i < 19) {
                    tmp[j] = (tmp[j] + tmp[j - 2] * g[y][i + 1] % mod) % mod;
                }
            }
        }
        g[x][i] = (g[x][i] + tmp[3]) % mod;
    }
    for (int i = 0; i <= 19; i++) {
        ans[x] = (ans[x] + f[x][i]) % mod, tmp[0] = 1;
        for (int j = 1; j <= 7; j++) {
            tmp[j] = 0;
        }
        for (auto y : G[x]) {
            if (y == fa) {
                continue;
            }
            for (int j = 7; j >= 0; j--) {
                if (j == 4 || j == 5) {
                    continue;
                }
                tmp[j] = tmp[j] * ans[y] % mod;

                if ((j & 1)) {
                    tmp[j] = (tmp[j] + tmp[j - 1] * g[y][i] % mod) % mod;
                }

                if (((j >> 1) & 1) && i) {
                    tmp[j] = (tmp[j] + tmp[j - 2] * f[y][i - 1] % mod) % mod;
                }

                if (((j >> 2) & 1) && i) {
                    tmp[j] = (tmp[j] + tmp[j - 4] * f[y][i - 1] % mod) % mod;
                }
            }
        }
        if (i == 0) {
            ans[x] = (ans[x] + tmp[1]) % mod;
        }
        ans[x] = (ans[x] + tmp[7]) % mod;
    }
    return;
}
void work() {
    scanf("%d", &n);
    for (int i = 1, u, v; i < n; i++) {
        scanf("%d %d", &u, &v);
        add(u, v), add(v, u);
    }
    dfs(1, 0);
    printf("%lld\n", ans[1]);
    return;
}
int main() {
    int T;
    scanf("%d", &T);
    while (T--) {
        work(), clear();
    }
    return 0;
}
```
