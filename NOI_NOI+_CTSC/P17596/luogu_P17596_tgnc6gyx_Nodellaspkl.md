# 题解：P17596 「CZOI-R8」蝎虎天体 -Lacertid-

> **观前提示**：本篇题解思路和其余几篇差距不大，主要侧重于**贪心部分的原理讲解**。

## 一、题意简述

给定一个长度为 $n$ 的数组 $a$，定义函数 $f(x) = \bigvee_{i=1}^{n} (a_i + x)$（其中 $\bigvee$ 表示按位或运算）。
现在有 $q$ 次询问，每次给定一个目标值 $t$，你需要求出使得 $f(x) \ge t$ 的**最小非负整数** $x$。

## 二、算法思路

本题采用**从高位到低位的二进制贪心**策略。

具体的，设当前考虑到第 $i$ 位时，贪心得到的当前答案为 $now$（即 $x$ 的当前构造值）。我们从第 $60$ 位向下遍历到第 $0$ 位，对于每一位，根据目标 $t$ 的第 $i$ 位是 $0$ 还是 $1$，分为两种情况讨论：

### 1. 预处理极值

为了方便在 $O(1)$ 时间内判断进位情况，我们预处理以下四个数组（下标 $i$ 代表考虑低 $i+1$ 位）：

*   $mx[i][0]$：第 $i$ 位为 $0$ 的 $\max\{a_j \ \text{and}\ (2^{i+1} - 1)\}$
*   $mx[i][1]$：第 $i$ 位为 $1$ 的 $\max\{a_j \ \text{and}\ (2^{i+1} - 1)\}$
*   $mn[i][0]$：第 $i$ 位为 $0$ 的 $\min\{a_j \ \text{and}\ (2^{i+1} - 1)\}$
*   $mn[i][1]$：第 $i$ 位为 $1$ 的 $\min\{a_j \ \text{and}\ (2^{i+1} - 1)\}$

下文中的 $now$ 统一代表当前答案的低 $i+1$ 位（即 `now & msk[i]`）。

### 2. 分类讨论

#### 情况 A：目标 $t$ 的第 $i$ 位为 $0$
此时我们**不强制要求**结果的第 $i$ 位为 $1$。如果此时已经能让结果大于 $t$（即结果的第 $i$ 位为 $1$，而 $t$ 的这一位为 $0$），那么直接跳出循环，输出当前答案即可。

*   **若当前 $now$ 的第 $i$ 位已经为 $1$**：
    想要使得 $a_x + now$ 的第 $i$ 位为 $1$，要么使用 $mn[i][0] + now$ 来尽可能**不进位**（从而保住第 $i$ 位的 $1$），要么使用 $mx[i][1] + now$ 来尽可能**进位到 $2^i + 2^{i+1}$**（绕一圈回来第 $i$ 位仍是 $1$）。
*   **若当前 $now$ 的第 $i$ 位为 $0$**：
    想要使得 $a_x + now$ 的第 $i$ 位为 $1$，要么使用 $mx[i][0] + now$ 来尽可能**进位到 $2^i$**，要么使用 $mn[i][1] + now$ 来尽可能**不进位到 $2^{i+1}$**（保持第 $i$ 位为 $1$）。

**处理方式**：如果上述两种情况中有任意一种存在，说明此时的 $f(now)$ 已经大于 $t$ 了，直接 `break` 输出答案。

#### 情况 B：目标 $t$ 的第 $i$ 位为 $1$
此时我们**必须保证**最终结果的第 $i$ 位为 $1$。我们需要计算最小的增量 $\Delta$，使得 $now + \Delta$ 能满足条件。

*   **若当前 $now$ 的第 $i$ 位为 $1$**：
    *   **策略一（代价为 0）**：通过 $now + mn[i][0]$ 尝试使 $now$ 不进位，此时 $\Delta = 0$。
    *   **策略二（强行进位）**：通过 $mx[i][1]$（以防 $mx[i][1]$ 不存在，可用 $mx[i][0]$ 兜底）来尽可能进到 $2^i + 2^{i+1}$。此时付出的代价是 $\Delta = 2^i + 2^{i+1} - mx - now$。
*   **若当前 $now$ 的第 $i$ 位为 $0$**：
    *   **策略一（进位到 $2^i$）**：通过 $mx[i][0]$ 加到 $2^i$，付出的代价是 $\Delta = 2^i - mx[i][0] - now$。
    *   **策略二（代价为 0）**：有可能在 $mn[i][1]$ 加完后不超过 $2^{i+1}$（即刚好停在第 $i$ 位为 $1$），此时代价为 $\Delta = 0$。
    *   **策略三（强行进位）**：通过 $mx[i][1]$ 进位到 $2^i + 2^{i+1}$，付出的代价是 $\Delta = 2^i + 2^{i+1} - mx[i][1] - now$。

**处理方式**：在所有可行的 $\Delta$ 中取最小值，然后令 $now \to now + \max(\Delta, 0)$。
*注：取 $\max$ 是因为算出的 $\Delta$ 可能为负数，这意味着当前已经满足条件，无需额外增加代价。*

## 三、代码实现（Code）

```cpp
#include <bits/stdc++.h>
#define rep(i, a, b) for(int i = a; i <= b; i++)
#define per(i, a, b) for(int i = b; i >= a; i--)
#define lll __int128
#define int long long
#define pii pair<int, int>
#define mkp(a, b) make_pair(a, b);
using namespace std;

const int N = 3e5 + 5;
const int M = 105;
const int inf = 0x3f3f3f3f3f3f3f3fll;

int T, o;
int lastans;
int a[N], msk[M];
int mx[M][2], mn[M][2];

void Solve() {
    lastans = 0;
    // 初始化极值
    for(int i = 0; i <= 60; i++) mx[i][0] = mx[i][1] = -inf, mn[i][0] = mn[i][1] = inf;
    
    int n, q;
    int mxa = -1;
    cin >> n >> q;
    for(int i = 1; i <= n; i++) {
        cin >> a[i];
        mxa = max(mxa, a[i]);
    }
    
    // 预处理 mx 和 mn 数组
    for(int k = 0; k <= 60; k++) {
        for(int i = 1; i <= n; i++) {
            int val = a[i] & msk[k]; // 取低 k+1 位
            if (val & (1ll << k)) {  // 第 k 位为 1
                mx[k][1] = max(mx[k][1], val);
                mn[k][1] = min(mn[k][1], val);
            } else {                 // 第 k 位为 0
                mx[k][0] = max(mx[k][0], val);
                mn[k][0] = min(mn[k][0], val);
            }
        }
    }
    
    while(q--) {
        int k, now = 0;
        cin >> k;
        k ^= o * lastans; // 强制在线解密
        
        // 剪枝：如果目标 k 小于等于原数组最大值，无需增加代价
        if(k <= mxa) {
            lastans = 0;
            cout << 0 << " ";
            continue;
        }
        
        // 从高位到低位贪心
        for(int i = 60; i >= 0; i--) {
            if(k & (1ll << i)) { // 目标 t 的第 i 位为 1
                if(now & (1ll << i)) { // 当前 now 的第 i 位已经为 1
                    int dif = inf;
                    int noww = now & msk[i]; // 提取 now 的低 i+1 位
                    
                    // Case 1: 约束在 (1 << i) 以内（利用 mn[i][0] 尝试进位到第 i 位）
                    if(mn[i][0] != inf) {
                        if((mn[i][0] + noww) & (1ll << i)) {
                            dif = 0;
                        }
                    }
                    // Case 2: 超过了 (1 << i)，且 mx[i][1] 有值（强行进位到 2^i + 2^{i+1}）
                    if(mx[i][1] != -inf) {
                        dif = min(dif, (1ll << i) + (1ll << (i + 1)) - mx[i][1] - noww);
                    }
                    // Case 3: 超过了 (1 << i)，且 mx[i][1] 无值（用 mx[i][0] 强行进位兜底）
                    if(mx[i][0] != -inf) {
                        dif = min(dif, (1ll << i) + (1ll << (i + 1)) - mx[i][0] - noww);
                    }
                    now += max(dif, 0ll); // 更新 now，保证增量非负
                } else { // 当前 now 的第 i 位为 0
                    int dif = inf;
                    int noww = now & msk[i];
                    
                    // Case 1: 通过进位到 (1 << i) 以内（利用 mx[i][0] 进位到第 i 位）
                    if(mx[i][0] != -inf) {
                        dif = min(dif, (1ll << i) - mx[i][0] - noww);
                    }
                    // Case 2: 考虑是否存在原本就不超过 (1 << i) 的（利用 mn[i][1] 保持第 i 位为 1）
                    if(mn[i][1] != inf) {
                        if((mn[i][1] + noww) & (1ll << i)) {
                            dif = 0;
                        }
                    }
                    // Case 3: 通过 mx[i][1] 进位出 (1 << i) + (1 << (i + 1))
                    if(mx[i][1] != -inf) {
                        dif = min(dif, (1ll << i) + (1ll << (i + 1)) - mx[i][1] - noww);
                    }
                    now += max(dif, 0ll);
                }
            } else { // 目标 t 的第 i 位为 0
                bool flag = 0;
                int cur = now & msk[i];
                if(cur >= (1ll << i)) { // 当前 now 第 i 位已经是 1
                    if(((mn[i][0] !=  inf) && ((cur + mn[i][0]) & (1ll << i))) || 
                       ((mx[i][1] != -inf) && ((cur + mx[i][1]) & (1ll << i)))) flag = 1;
                } else { // 当前 now 第 i 位是 0
                    if(((mx[i][0] != -inf) && ((cur + mx[i][0]) & (1ll << i))) || 
                       ((mn[i][1] !=  inf) && ((cur + mn[i][1]) & (1ll << i)))) flag = 1;
                }
                if(flag) break; // 已经严格大于 t，直接退出
            }
        }
        cout << now << " ";
        lastans = now;
    }
    cout << endl;
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> T >> o;
    // 预处理掩码 msk[i] = 2^{i+1} - 1
    for(int i = 0; i <= 60; i++) msk[i] = (1ll << (i + 1)) - 1;
    while(T--) {
        Solve();
    }
    return 0;
}
````

由 [Nodellaspkl](/user/636358) 生成，由 Deepseek 润色。
