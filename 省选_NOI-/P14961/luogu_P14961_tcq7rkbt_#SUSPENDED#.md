# [P14961 「KWOI R1」XOR and Increasing](https://www.luogu.com.cn/problem/P14961) 题解

::::info[题外话]
- 这题有紫（不过多一道紫也好）？？？，不是 —— 我 T3 蓝的没场切，T4 紫的反倒场切了（首次场切紫）。
- 麻烦管理大大审核了，求过。
::::

### 题目概括（思路）：

- 我们有序列 $a_1,\dots,a_n$，进行这样的操作：$a_i = a_{i - 1} \oplus a_i \oplus a_{i + 1}$ 若干次后，能否使序列单调不减？

- 关键（思路）：定义差分序列，
  对于 $i$（$i \ge 2$） 令 $b_i = a_i \oplus a_{i - 1}$。注意原始序列可以由 $a_1$ 与这些差分重建：$a_k = a_1 \oplus b_2 \oplus b_3 \oplus \cdots \oplus b_k$。

- 换句话说（所人话），操作等价于在差分数组 ${b_2,\dots,b_n}$ 上交换相邻的两个元素。由于相邻交换可以产生任意置换，所以我们 **可以任意重排差分数组**。

- 贪心：把所有差分按它们的最高置位分组。

### 具体实现

- 计算差分 ($v_i = a_i \oplus a_{i - 1}$)。

- 用 $q$ 维护当前前缀值。总共需要放 $n - 1$ 个差分，$t$ 表示已放个数。

- 在所有位从高到低检查：若某位组非空且 $q$ 在该位为 $0$，则从该组取出一个。

- 然后判是否取出所有差分，输出。

### [AC](https://www.luogu.com.cn/record/257073408) 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 5e5 + 5;     
unsigned long long a[MAXN], val[MAXN];
int nxt[MAXN], head[70];
int main() {
    int T;
    cin >> T;
    while (T--) {
        int n;
        cin >> n;
        for (int i = 1; i <= n; ++i) {
            cin >> a[i];
        }
        for (int i = 0; i < 70; ++i) {
            head[i] = -1;
        }
        int cnt = 0, cnt0 = 0;
        for (int i = 2; i <= n; ++i) {
            unsigned long long v = a[i] ^ a[i-1];
            if (v == 0) {
                ++cnt0;
            } 
            else {
                int k = 63 - __builtin_clzll(v); 
                val[cnt] = v;
                nxt[cnt] = head[k];
                head[k] = cnt;
                ++cnt;
            }   
        }
        unsigned long long q = a[1];
        int t = 0, sum = n - 1;
        while (t < sum) {
            bool flag = false;
            for (int i = 0; i < 70; ++i) {
                int idx = head[i];
                if (idx != -1) {
                    if (((q >> i) & 1ULL) == 0ULL) {
                        head[i] = nxt[idx];
                        q ^= val[idx];
                        ++t;
                        flag = true;
                        break;
                    }
                }
            }
            if (flag) {
                continue;
            }
            if (cnt0 > 0) {
                --cnt0;
                ++t; 
                continue;
            }
            break;
        }
        if (t == sum) {
            cout << "YES" << '\n';
        }
        else {
            cout << "NO" << '\n';
        }
    }
    return 0;
}
```
