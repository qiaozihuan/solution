赛时做法线段树，但是被卡了（原因是线性基的 `MAXBIT` 没必要设为64，27位足够，当然后来线段树也过了）。这里给出一个更优的做法。

# 思路

题目要求：

$$ K \operatorname{or} X $$

其中 $X$ 是**区间内任意若干个数的一个异或和**。

我们知道，如果直接求 $X_{max}$，就可以使用线性基，我们先把它转换为这个问题。

::::info[如何转换为这个问题]
考虑最后答案的每一位二进制，如果 $K$ 该位是 $1$，那就直接取 $1$，我们先不考虑这一位，等最后再或上 $K$ 即可；否则，$K$ 无法对这一位造成影响，我们直接求该位即可。

所以我们可以把**每一个 $a_i$ 在 $K$ 是 $1$ 的位置取 $0$** 然后再考虑这个问题，显然，按位运算当前位不会对其他位有影响。即**让 $a_i$ 按位与 $K$ 的按位取反**即可。
::::

接着来考虑线性基。

一个线性基可以包含一组数据关于异或运算的所有信息，我们对线性基考虑。

## 区间线性基

我们要在区间 $[l,r]$ 内求线性基，我们可以在记录基底是什么时，顺便记录这个基底是**在哪个位置被记录的**，这个基底是在哪里产生的。贪心地想，在 $r$ 固定的情况下，如果**多个基底都可以使该位为 $1$，我们肯定保留位置最右那个**，因为它可以让最多的 $l$ 使得区间 $[l,r]$ 都可以通过它来使该位结果为 $1$。那原来的基底所包含的信息怎么处理呢？可以把原来的基底交换过来往后插入就好了。

根据这个思路，我们可以从左往右固定 $r$，计算当前区间内的前缀线性基，而且线性基的总是保留最右的基底，然后在计算最大值时直接判断基底位置是否在 $l$ 右侧，如果不在，说明 $l$ 无法使用在这一位使用任何基底使这一位变为 $1$，否则异或上这个基底即可。

代码就很简单了，如果该位不存在基底，则直接记录，否则如果更晚加进来（位置更右边）则使用它，跟原来的基底进行交换即可。

## 时间复杂度

$B$ 表示线性基维护的 `MAXBIT`。

### 线段树

单次合并 $O(B^2)$，预处理建树 $O(N\cdot B^2)$，单次查询 $O(B^2\log n)$，单组数据总复杂度 $O((N+Q\log n)B^2)$。

### 区间线性基

维护了 $n$ 个线性基，单次插入复杂度 $O(B)$，预处理复杂度 $O(N\cdot B)$，单次查询 $O(B)$，单组数据时间复杂度达到惊人的 $O((N+Q)B)$，远高于线段树的 $O((N+Q\log n)B^2)$，赛时最优解第六。

# 代码

```cpp
#include <bits/stdc++.h>
constexpr int MAXBIT = 28, N = 1e4 + 5;

int n, q, k, A[N];

struct B {
    int p[MAXBIT], pos[MAXBIT];

    B () { memset (p, 0, sizeof p); memset (pos, 0, sizeof pos); }

    void insert (int x, int idx) {
        for (int i = MAXBIT - 1; i >= 0; i --) {
            if (!((x >> i) & 1)) continue;
            if (!p[i]) {
                p[i] = x, pos[i] = idx; break;
            }
            if (idx > pos[i]) {
                std :: swap (x, p[i]);
                std :: swap (idx, pos[i]);
            }
            x ^= p[i];
        }
    }

    int Get_max (int l) {
        int res = k;
        for (int i = MAXBIT - 1; i >= 0; i --) {
            if (pos[i] >= l && (p[i] ^ res) > res) res = p[i] ^ res;
        }
        return res;
    }
};

namespace RunCode {
    void solve () {
        std :: cin >> n >> q >> k;
        std :: vector <B> pre;
        pre.resize (n + 5);
        for (int i = 1; i <= n; i ++) {
            std :: cin >> A[i];
            A[i] &= (~k);
            pre[i] = pre[i - 1];
            pre[i].insert (A[i], i);
        }
        while (q --) {
            int l, r;
            std :: cin >> l >> r;
            std :: cout << pre[r].Get_max (l) << '\n';
        }
    }
}

signed main () {
    std :: ios :: sync_with_stdio (false), std :: cin.tie (0), std :: cout.tie (0);
    int TTT; std :: cin >> TTT; while (TTT --)
    RunCode :: solve ();

    return 0;
}
```
