~~miku 很可爱呢~~

### 题意
给定长度为 $n$，**只包含 $0,1,2$** 的序列 $a$，有操作：
- 选择相邻位置 $j,j+1$，删去 $a_j,a_{j+1}$，在原位插入 $\operatorname{popc}(a_j+a_{j+1})$，其中 $\operatorname{popc}(x)$ 为 $x$ 在二进制下 $1$ 的个数。

执行 $n-1$ 次以下操作使 $a$ 中只剩下一个数，记最后剩的数为 $t$，$n-1$ 次操作产生一个操作序列 $p$，$p_i$ 表示第 $i$ 次选的 $j$，求使 $t$ 最小的字典序最小的 $p$。

### 解法

不想分讨，而题解区唯一 DP 解法感觉有点简略，这里给出更详细的 DP 做法。

由于值域极小，先打表得出各个数结合的规律：

| | **0** | **1** | **2** |
|:---:|:---:|:---:|:---:|
| **0** | 0 | 1 | 1 |
| **1** | 1 | 1 | 2 |
| **2** | 1 | 2 | 1 |

可以发现合并后所有数也一定在 $\{0,1,2\}$ 之间。

**重要性质：字典序最小的 $p$ 一定满足操作过程中 $a$ 能表示为“ $\le 3$ 个零散数 + 原序列 $a$ 的部分后缀”的形式。**

:::::info[证明]

求证：存在一个字典序最小的操作序列，它的每个中间剩余序列都满足能表示为“最多 $3$ 个零散数 + 原序列连续后缀”的形式。

设当前剩余序列 $S=w_1,w_2,w_3,a_i,a_{i+1},\dots,a_n$，其中 $w_1,w_2,w_3\in\{0,1,2,\varnothing\}$ 且空位只能在末尾，$i\in[1,n+1]$。\
形如这样的序列称为**合法状态**。

一个 $p$ 为**合法操作序列**要求其能从某个合法状态开始，每次合并后剩余序列仍为合法状态。

注意：由于合法状态要求零散数最多 $3$ 个，因此若 $w_1,w_2,w_3$ 均不为空，则不允许合并 $a_i,a_{i+1}$。此时只能先合并零散数或 $w_3,a_i$，将零散数个数减少。

则此时要证明：存在一个字典序最小的 $p$ 满足其为合法操作序列。

假设当前有五个数为 $a_1,a_2,a_3,a_4,a_5$，则要证明若先合并 $(a_3,(a_4,a_5))$ 能达到 $t$，则先选择合并 $(a_1,a_2),(a_2,a_3),(a_3,a_4)$ 中至少一个仍能达到 $t$。\
证明需要枚举这五个数与所有合并方式，可以打表验证。

::::info[AI 生成验证程序：]

最终输出 `反例数 = 0`
```cpp
#include <bits/stdc++.h>
using namespace std;

int merge_val[3][3] = {{0,1,1},{1,1,2},{1,2,1}};

int solve3(int a, int b, int c) {
    int mask = 0;
    mask |= 1 << merge_val[merge_val[a][b]][c];
    mask |= 1 << merge_val[a][merge_val[b][c]];
    return mask;
}

int solve4(int a, int b, int c, int d) {
    int mask = 0;
    mask |= 1 << merge_val[merge_val[merge_val[a][b]][c]][d];
    mask |= 1 << merge_val[merge_val[a][merge_val[b][c]]][d];
    mask |= 1 << merge_val[merge_val[a][b]][merge_val[c][d]];
    mask |= 1 << merge_val[a][merge_val[merge_val[b][c]][d]];
    mask |= 1 << merge_val[a][merge_val[b][merge_val[c][d]]];
    return mask;
}

int main() {
    int bad = 0;
    for (int w1 = 0; w1 <= 2; w1++)
    for (int w2 = 0; w2 <= 2; w2++)
    for (int w3 = 0; w3 <= 2; w3++)
    for (int ai = 0; ai <= 2; ai++)
    for (int aj = 0; aj <= 2; aj++) {
        int m  = merge_val[ai][aj];
        int mp = merge_val[w3][m];
        int SR = solve3(w1, w2, mp);

        int SL1 = solve4(merge_val[w1][w2], w3, ai, aj);
        int SL2 = solve4(w1, merge_val[w2][w3], ai, aj);
        int SL3 = solve4(w1, w2, merge_val[w3][ai], aj);
        int SL = SL1 | SL2 | SL3;

        if (SR & ~SL) {
            bad++;
            printf("反例: (%d,%d,%d,%d,%d) SR=%d SL=%d\n",
                   w1,w2,w3,ai,aj,SR,SL);
        }
    }
    printf("反例数 = %d\n", bad);
}
```

::::

则对于一个合法状态 $S$，要证：若先合并 $(a_j,a_{j+1})$ 可达 $t$，则存在先合并 $w_1,w_2,w_3,a_i$ 至 $a_{j-1}$ 的方案也可达 $t$。\
若将 $(a_j,a_{j+1})$ 合并后合并 $w_1,w_2,w_3,a_i$ 至 $a_{j-1}$ 的数，那先合并前面也一定可行，因此考虑将 $(a_j,a_{j+1})$ 合并后，新 $a_j$ 向前合并。\
显然，合并到 $a_{i+1}$ 后成为连续五个数合并情况，必然可以先合并左边，因此结论成立。

证毕。

:::::

因此可以定义 DP 状态：$dp_{w_1,w_2,w_3,i}$ 为剩余序列为 $w_1,w_2,w_3,a_i,a_{i+1},\dots,a_n$ 时，最终可达哪些 $t$。由于 $t\in\{0,1,2\}$，故 $dp$ 值可用三位二进制掩码表示。$w\in\{0,1,2,\varnothing\}$，在 $dp$ 中取 $\{0,1,2,3\}$，有效组合有 $(3,3,3),(w_1,3,3),(w_1,w_2,3),(w_1,w_2,w_3)$，总计 $40$ 种，所以总状态数为 $40(n+1)$。\
转移：以下用 $(w_1,w_2,w_3,i)$ 简称 $dp_{w_1,w_2,w_3,i}$。注意：一个序列可以对应多个状态描述，因此用于转移的状态要求：若零散数能补齐 $3$ 个，则 $w$ 必须非空。
1. 后缀非空，即 $i\le n$。
    - 合并 $(w_1,w_2)$，令 $m=\operatorname{popc}(w_1+w_2)$，则新状态：$(m,w_3,a_i,i+1)$。

    - 合并 $(w_2,w_3)$，令 $m=\operatorname{popc}(w_2+w_3)$，则新状态：$(w_1,m,a_i,i+1)$。

    - 合并 $(w_3,a_i)$，令 $m=\operatorname{popc}(w_3+a_i)$，则新状态：$(w_1,w_2,m,i+1)$。

2. 后缀为空，即 $i=n+1$。
    - 合并 $(w_1,w_2)$，要求 $w_1,w_2\not=3$，令 $m=\operatorname{popc}(w_1+w_2)$，则新状态：$(m,w_3,3,n+1)$。

    - 合并 $(w_2,w_3)$，要求 $w_2,w_3\not=3$，令 $m=\operatorname{popc}(w_2+w_3)$，则新状态：$(w_1,m,3,n+1)$。

终止状态：$(v,3,3,n+1)=2^v$。\
初始状态：
- 若 $n\ge 3$，为 $(a_1,a_2,a_3,4)$；
- 若 $n=2$，为 $(a_1,a_2,3,3)$。

注意，得到可达 $t$ 是从终止状态到初始状态的倒序 DP。

得到字典序最小的 $p$：从初始状态选择最小合并位置，要求转移后状态仍满足可达 $t$。
