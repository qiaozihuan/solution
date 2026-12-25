## 前言

借鉴了 xyzfrozen 题解的思路，想在这里详细讲一讲。

还有大家好像都不爱画图，看得挺费劲。

LaTeX 公式中的 $u, v$ 很像，请注意甄别。

## 思路

首先设 $f_{i, j, k}$ 在以 $i$ 为根的子树中，对于每一种割边的方法，点 $i$ 所在连通块异或出来的值在二进制表示下的第 $j$ 位为 $k$ 的情况下，其他连通块的异或的乘积之和。

比如下图的割边方式：

![](https://cdn.luogu.com.cn/upload/image_hosting/eyzbtxev.png)

$f_{i, j, k}$ 就记录着所有割边情况的乘积之和。

介绍好了状态，我们想一想怎么转移，对于每一条边 $(u, v)$，假设 $u$ 是 $v$ 的父亲节点。

因为我们要从上一个状态递推到这个状态，所以先将 $f_{u}$ 拷贝到一个临时数组 $g$，即 $g_{i, j} = f_{u, i, j}$，每次枚举新边的时候重新拷贝。

转移要分类讨论：

1. 首先，我们可以让 $v$ 所在连通块并入 $u$ 所在的连通块：

![](https://cdn.luogu.com.cn/upload/image_hosting/2x0n6yew.png)

对于将 $v$ 并入 $u$ 的部分，并且 $v$ 所在连通块的异或和为 $l$，$u$ 所在连通块的异或和为 $k$：

$$f_{u, j, k\oplus l} = \sum g_{j, k}\cdot f_{v, j, l}$$

2. 然后，我们也可以让 $v$ 还是一个独立的连通块，不要并入 $u$。

![](https://cdn.luogu.com.cn/upload/image_hosting/ypj9ysqa.png)

我们可以计算出 $v$ 的贡献：$t = \sum\limits_{i = 0}^{63}2^if_{v,i,1}$。

然后：

$$f_{u, j, k} = \sum g_{j, k}\cdot t$$

我认为我讲的比较详细了，如果还不懂，建议先做一做[P2015 二叉苹果树](https://www.luogu.com.cn/problem/P2015)。

## 代码

非常详细的注释，大家可以慢慢看。

```cpp
/*******************************
| Author:  SunnyYuan
| Problem: P9745 「KDOI-06-S」树上异或
| OJ:      Luogu
| URL:     https://www.luogu.com.cn/problem/P9745
| When:    2023-10-20 12:10:24
| 
| Memory:  512 MB
| Time:    2000 ms
*******************************/

#include <bits/stdc++.h>

using namespace std;
using i64 = long long;

const int N = 500010, mod = 998244353;

vector<int> e[N];           // 建图
i64 n, x[N];                // 存储信息
int f[N][64][2];            // DP
int pow2[64];               // pow2[i] 保存 2 的 i 次幂

void dfs(int u, int fa) {
    int tmp[64][2];         // 保存当前状态
    for (int to : e[u]) {   // 遍历每一条边
        if (to == fa) continue;// 是父节点，不退回去
        dfs(to, u);         // 走到子节点
        memcpy(tmp, f[u], sizeof(tmp));// 保存当前状态
        memset(f[u], 0, sizeof(f[u]));// 清空重新计算

        int ans_v = 0;      // 计算 to 所在子树可以给的贡献

        for (int j = 0; j < 64; j++) {// 对于每一位计算贡献（ans_v）
            (ans_v += 1ll * f[to][j][1] * pow2[j] % mod) %= mod;
        }

        for (int j = 0; j < 64; j++) {// 现在正在计算第 j 位的贡献
            for (int k = 0; k < 2; k++) {// 枚举 u 的第 j 位是 0 还是 1
                (f[u][j][k] += 1ll * ans_v * tmp[j][k] % mod) %= mod;// u 不让 to 所在连通块并进来
                for (int x = 0; x < 2; x++) {
                    (f[u][j][k ^ x] += 1ll * tmp[j][k] * f[to][j][x] % mod) %= mod;// u 让 to 所在连通块并进来，所以我们要枚举 to 的第 j 位是 0 还是 1
                }
            }
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    pow2[0] = 1;            // 2 的 0 次幂是 1
    for (int i = 1; i < 64; i++) (pow2[i] = pow2[i - 1] + pow2[i - 1]) %= mod; // 初始化 2 的 i 次幂

    cin >> n;               // 点数
    for (int i = 1; i <= n; i++) cin >> x[i];// 输入点权
    for (int i = 2; i <= n; i++) {// 输入每一条边
        int to;
        cin >> to;
        e[to].push_back(i); // 建立双向边
        e[i].push_back(to);
    }

    for (int i = 1; i <= n; i++)// 第 i 个数字
        for (int j = 0; j < 64; j++)// 第 j 位
            f[i][j][x[i] >> j & 1] = 1;// 初始化 x[i]

    dfs(1, 0);              // 树形 dp

    i64 ans = 0;            // 答案
    for (int j = 0; j < 64; j++) {// 统计答案
        (ans += 1ll * f[1][j][1] * pow2[j] % mod) %= mod;
    }
    cout << ans << '\n';    // 输出答案
    return 0;
}
```
