# 题解：P2582 函数

本文若有纰漏或不妥的地方，请各位指出，我会尽量及时更改。

本文由[洛谷题解格式化工具](https://tj.imken.dev "洛谷题解格式化工具")格式化。

---

题目大意就不写了吧，题面讲的很清楚了。

## 1. 解法

很精妙的一道题！

为方便表示，**本文用 $f^{\circ n}(i)$ 来表示对 $i$ 调用 $n$ 次 $f$ 函数的结果**，即 $f^{\circ n}(i) = \underbrace{f(f(\cdots f(i)\cdots))}_{n\text{次}}$，**用题面条件代指题目中给的 $f(g(i)) = g(f(i))$ 条件**。

---

先证明几个结论：

**结论 1**：只要确定了 $g(i)$，那么就可以确定 $g(f(i))$。

结论 1 其实就是题意的转述，应该不难理解。

**结论 2**：对于任意正整数 $n$，都有 $f^{\circ n}(g(i)) = g(f^{\circ n}(i))$。

:::success[证明]{open}
假设我们已经证明了 $n=k-1$ 时结论成立（即假设证明了 $f^{\circ k-1}(g(i)) = g(f^{\circ k-1}(i))$ 这个式子），那么可以发现：

$$
\begin{align*}
f^{\circ k}(g(i)) &= f^{\circ k-1}(f(g(i))) \\
&= f^{\circ k-1}(g(f(i))) \quad \text{（运用题目条件）} \\
&= g(f^{\circ k-1}(f(i))) \quad \text{（运用假设）} \\
&= g(f^{\circ k}(i))
\end{align*}
$$

说明如果 $n=k-1$ 时结论成立，$n=k$ 时结论就成立。

当 $n=1$ 时结论就变成了题目条件，成立，即可推出对于任意正整数 $n$，这个结论都成立，证毕。
:::

**结论 3**：对于在题目范围内的任意正整数 $i$，总存在一个正整数 $k$，使得 $f^{\circ k}(i) = i$。

因为题目说了 $f$ 是一个排列，所以不难发现就是这样。~~（其实我也不会证明）~~

---

接下来就开始推理了。

如果我们**把 $g(i)$ 的确定关系变成一个有向图**（即一条边 $u \to v$ 就表示确定了 $g(u)$ 就可以确定 $g(v)$），由结论 1 可得，**每个 $i \to f(i)$ 就构成了图的所有边**。

~~所以我们只需要一个拓扑排序从起始点开始赋值就好了！~~\
骗你的，没这么简单：由结论 3，可以得到**这个图实际上就是一个个环构成的，若 $f^{\circ k}(i) = i$，那么 $i$ 所在的环的长度就是 $k$。**\
所以拓扑排序根本就跑不起来！

同时，这也说明了 $g(i)$ 的赋值存在限制，如果赋值不当，一路赋值下去就会出现矛盾。那么，限制是什么呢？

通过结论 2 和结论 3，我们可以发现：**若 $f^{\circ k}(i) = i$，那么就有 $g(i) = g(f^{\circ k}(i)) = f^{\circ k}(g(i))$，所以 $g(i)$ 所在的环的长度必须是 $k$ 的因数**，限制就在这里！

:::warning[特别注意]{open}
**$g(i)$ 所在的环的长度不一定必须是 $k$！**~~（不然喜获 20pts）~~
:::

那么，我们要让 $g$ 的字典序尽量最小，就是要在赋值 $g$ 的过程中，对于最小的还没有赋值 $g(i)$ 的数 $i$，$g(i)$ 就应该赋值为所有所在环是 $i$ 所在的环的长度的因数的数中的最小值，然后沿着边向前赋值其他相关变量直到又遇到 $i$ 本身，然后跳出来继续下一次赋值即可。

我的代码是 $\Theta (n \log n)$ 的，不会超时。

## 2. AC 代码展示

:::success[in C++]
**禁止直接复制！**

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using ull = unsigned long long;
using uint = unsigned int;
#define amin(x, y) x = min(x, y)
#define amax(x, y) x = max(x, y)

constexpr int maxn = 800001;
constexpr int inf = 0x3f3f3f3f;

int n;
int f[maxn];
int g[maxn];
int cirlens[maxn];
int minidxs[maxn]; // minidx[x] : 满足 f^x(g(i)) = g(i) 的最小的 i，即所有所在环是 x 所在的环的长度的因数的数中的最小值
bool vis[maxn];

// 统计环和所在环的长度是指定长度的因数的数中最小的值
// 这个函数暂时不处理因数的问题，放到后面统一处理
// 也就是说此时 minidx[x] 是所在环的长度刚好为 x 的数的最小值
void addcircle(int cur) {
    if (vis[cur]) {
        return;
    }
    int oricur = cur;
    int mini = cur;
    int len = 0;
    vector<int> lst;
    do {
        lst.push_back(cur);
        vis[cur] = true;
        ++len;
        amin(mini, cur);
        cur = f[cur];
    } while (cur != oricur);
    amin(minidxs[len], mini);
    for (int i : lst) {
        cirlens[i] = len;
    }
}

int main() {
    ios::sync_with_stdio(false); cin.tie(nullptr); cout.tie(nullptr);
    
    cin >> n;
    for (int i = 1; i <= n; ++i) {
        cin >> f[i];
        minidxs[i] = inf;
    }

    for (int i = 1; i <= n; ++i) {
        addcircle(i);
    }

    // 处理因数问题
    // 这里绕了个弯，通过枚举倍数来反向保证 minidxs[x] 的正确性
    for (int i = 1; i <= n; ++i) {
        if (minidxs[i] != inf) {
            for (int x = i; x <= n; x += i) {
                amin(minidxs[x], minidxs[i]);
            }
        }
    }

    for (int i = 1; i <= n; ++i) {
        if (g[i] != 0) {
            continue;
        }
        int ci = i;
        g[ci] = minidxs[cirlens[ci]];
        // 给环上的其他数赋值
        while (g[f[ci]] == 0) {
            g[f[ci]] = f[g[ci]];
            ci = f[ci];
        }
    }

    for (int i = 1; i <= n; ++i) {
        cout << g[i] << ' ';
    }
    cout << '\n';

    cout << flush;
    return 0;
}
```
:::
