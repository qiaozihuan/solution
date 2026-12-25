一种高效求解方法。

### Analysis

考虑朴素动态规划解法。设 $f_i$ 表示前 $i$ 个元素能分割的最大段数。

若存在 $1 \le p \le i$，使得 $a_p = a_{i+p}$，则有状态转移：
$$f_{2i} \gets \max(f_{2i}, f_i + 1)$$

该算法时间复杂度为 $O(n^2q)$，无法通过本题。

### Optimization
观察到 $f$ 具有单调性，我们定义：
$$g_i = \min\{j \mid f_j = i\}$$

即 $g_i$ 表示达到 $i$ 段分割所需的最小前缀长度。

状态转移转化为：若存在 $p, q$ 满足：
- $q - p \ge g_{i-1}$
- $q - p \ge p$

则有：
$$g_i \gets \min(g_i, 2(q - p))$$

### More optimization

对于每个值 $v$，维护集合 $S_v = \{x \mid a_x = v\}$。

::::info[**Key observation**]{open}
$2(q-p) \ge (q-p) + p = q$，因此转移到 $g_{\le f_{q-1}}$ 一定不优，$q$ 只会被用于更新 $g_{f_{q-1}+1}$。
::::

当处理到位置 $q$ 时，寻找 $p$ 满足：
- $p \in S_{a_q}$
- $q - p \ge g_{f_{q-1}}$
- $q - p \ge p$（即 $p \le \frac{q}{2}$）

然后用 $2(q-p)$ 更新 $g_{f_{q-1}+1}$。

### Last optimization
使用二分查找时，时间复杂度为 $O(nq \log n)$。

进一步优化：在相同 $f$ 值中，二分位置具有单调性，可以维护指针暴力移动。指针总移动量为 $\sum_i g_i$。

由于 $g_i \ge 2g_{i-1}$，可得：
$$\sum_{i=0}^{f_n} g_i \le 2g_{f_n} \le 2n$$

因此时间复杂度优化为 $O(nq)$。

::::success[Code]{close}
```cpp
#include <bits/stdc++.h>
using namespace std;

char buf[1 << 20], *p1 = buf, *p2 = buf;
inline char getchar() {
    return (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1++);
}

inline int read() {
    int x = 0;
    char c = getchar();
    while (c < '0' || c > '9') {
        c = getchar();
    }
    while (c >= '0' && c <= '9') {
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x;
}

inline void write(int x) {
    if (x > 9) write(x / 10);
    putchar(x % 10 | 48);
}

int n, q;
int a[1000005];
int f[1000005];
basic_string<int> N[1000005];
int pt[1000005];

// 在集合 now 中查找第一个大于 val 的位置
int find(int now, int val) {
    while (pt[now] != N[now].size() && N[now][pt[now]] <= val) pt[now]++;
    while (pt[now] && N[now][pt[now] - 1] > val) pt[now]--;
    return pt[now];
}

int query(int *A, int n) {
    // 初始化
    for (int i = 0; i <= n; i++) {
        f[i] = 0;
        N[A[i]].clear();
        pt[A[i]] = 0;
    }
    
    int L = 1, V = 0, NXL = 1145141919810;  // 初始化边界值
    
    for (int i = 1; i <= n; i++) {
        // 如果 i 是偶数，将 i/2 加入对应集合
        if (!(i & 1)) N[A[i >> 1]] += (i >> 1);
        
        // 寻找满足条件的 p
        if (i > L) {
            int it = find(A[i], i - L);
            if (it) NXL = min(NXL, (i - N[A[i]][it - 1]) << 1);
        }
        
        // 检查是否需要更新状态
        if (i >= NXL) {
            L = NXL;
            V++;
            NXL = 1145141919810;
        }
    }
    return V;
}

signed main() {
    n = read(), q = read();
    for (int i = 1; i <= n; i++) a[i] = read();
    
    while (q--) {
        int l = read(), r = read();
        write(query(a + l - 1, r - l + 1));
        putchar(10);
    }
    return 0;
}
```
::::
