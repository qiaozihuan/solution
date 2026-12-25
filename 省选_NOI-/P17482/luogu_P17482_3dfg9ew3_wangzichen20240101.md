题意：

有 $n$ 个学生，$m$ 道 A/B 选择题。每个学生有一个作答串 $s_i$ 和预期得分 $x_i$。构造一份标准答案，使所有学生实际得分 $r_i$ 与预期得分 $x_i$ 的绝对差之和最大：

$$
\sum_{i=1}^n |r_i-x_i|
$$

数据范围：$n\le 18$，$m\le 300$。

思路：

直接枚举标准答案是 $2^m$ 种，不可行。

但 $n$ 很小，所以可以枚举每个学生最终得分和预期得分的大小关系，也就是枚举一个 $n$ 位掩码 $mask$：

- 若 $i\in mask$，认为 $r_i\ge x_i$，则 $|r_i-x_i|=r_i-x_i$。
- 若 $i\notin mask$，认为 $r_i<x_i$，则 $|r_i-x_i|=x_i-r_i$。

于是：

$$
\sum_{i=1}^n |r_i-x_i|
=
\sum_{i=1}^n c_i r_i
+
\left(\sum_{i\notin mask}x_i-\sum_{i\in mask}x_i\right)
$$

其中：

- $c_i=1$，若 $i\in mask$。
- $c_i=-1$，若 $i\notin mask$。

后半部分是固定 $mask$ 下的常数。前半部分可以按题目拆开：

$$
\sum_{i=1}^n c_i r_i
=
\sum_{j=1}^m \sum_{i=1}^n c_i w_{ij}
$$

其中 $w_{ij}=1$ 表示学生 $i$ 在第 $j$ 题得分，否则为 $0$。

固定 $mask$ 后，每道题的选择互不影响，因此每道题独立选择更优的 A 或 B 即可。

单题贡献：

设第 $j$ 题中作答为 A 的学生集合大小为 $pa_j$，$mask$ 大小为 $pk$，两者交集大小为 $p$。

若第 $j$ 题选 A：

$$
2p-pa_j
$$

若第 $j$ 题选 B：

$$
2(pk-p)-n+pa_j
$$

对每道题取两者较大值累加，再加上常数部分，就得到该 $mask$ 下的最大值。

枚举所有 $2^n$ 个 $mask$，取全局最优，最后根据最优 $mask$ 重构答案。

复杂度：

时间复杂度 $O(2^n\cdot m)$，空间复杂度 $O(m)$。

正确性证明：

任意一份标准答案都对应唯一一个 $mask$，即哪些学生满足 $r_i\ge x_i$。我们枚举了所有 $mask$，并且对固定 $mask$ 下每道题独立取最优，因此全局最优一定会被枚举到。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, m;
int x[25];
char s[25][305];
int a[305], pa[305];
char R[305];

int main(){
    scanf("%d%d", &n, &m);
    for(int i = 1; i <= n; i++) scanf("%d", &x[i]);
    for(int i = 1; i <= n; i++) scanf("%s", s[i] + 1);
    int sumX = 0;
    for(int i = 1; i <= n; i++) sumX += x[i];
    for(int j = 1; j <= m; j++){
        a[j] = 0;
        for(int i = 1; i <= n; i++)
            if(s[i][j] == 'A') a[j] |= (1 << (i - 1));
        pa[j] = __builtin_popcount(a[j]);
    }
    int t = 1 << n;
    long long B = -1000000000000000000LL;
    int bm = 0;
    for(int k = 0; k < t; k++){
        int sk = 0;
        for(int i = 1; i <= n; i++)
            if(k & (1 << (i - 1))) sk += x[i];
        long long c = sumX - 2LL * sk;
        long long v = c;
        int pk = __builtin_popcount(k);
        for(int j = 1; j <= m; j++){
            int p = __builtin_popcount(k & a[j]);
            int u = 2 * p - pa[j];
            int w = 2 * pk - 2 * p - n + pa[j];
            v += (u > w) ? u : w;
        }
        if(v > B){ B = v; bm = k; }
    }
    int pk = __builtin_popcount(bm);
    for(int j = 1; j <= m; j++){
        int p = __builtin_popcount(bm & a[j]);
        int u = 2 * p - pa[j];
        int w = 2 * pk - 2 * p - n + pa[j];
        R[j] = (u > w) ? 'A' : 'B';
    }
    R[m + 1] = '\0';
    printf("%s\n", R + 1);
    return 0;
}
```
