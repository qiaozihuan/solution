对于其他题解普遍提出但不加证明的判断条件：

> $A+B<C+D$ 恒成立当且仅当 $\max(C-A)<\min(B-D) \text{ or } \max(C-B)<\min(A-D)$

右推左显然是充分的，但必要性尚未得证，并且在本题讨论区引起了普遍的困惑。

本文将给出基于差分约束的严谨证明。请先确保你了解这个问题的差分约束建模方式。

---

首先对问题做如下转化：固定 $A,B,C,D$，令 $s := w_A-w_C$，$t=w_B-w_D$，我们希望回答，在所有 $(s,t)$ 的可能取值中，$s+t$ 是否恒 >0, =0 或 <0。

我们可以给出一个 $(s,t)$ 取值可行的充要条件。依然考虑差分约束系统，保持原题意的所有连边，那么钦定 $w_A-w_C=s$ 相当于新加入两条边 $C\xrightarrow{s}A$, $A\xrightarrow{-s}C$。钦定 $w_B-w_D=t$ 同理。因此可行的充要条件变成了：**加入这四条边之后，图上不会出现负环**。

> 注：我们说 $(s, t)$ 可行，是指存在一组符合题意的 $w$ 赋值方式，使得 $w_A-w_C=s, w_B-w_D=t$ 成立。

令 $\text{dis}(u,v)$ 表示原图中 $u$ 到 $v$ 的最短路。若单独加入一条边 $C\xrightarrow{s}A$，不形成新的负环的条件是 $s+\text{dis}(A,C) \ge 0$。其余同理。这样我们可以得到四个不等式：

$$-\text{dis}(A,C) \le s \le \text{dis}(C,A)$$
$$-\text{dis}(B,D) \le t \le \text{dis}(D,B)$$

除了单独一条边之外，两条边之间也可能互相影响形成负环。例如，考虑 $C\xrightarrow{s}A$, $D\xrightarrow{t}B$，那么不形成同时包含这两条边的负环的条件是：$s+\text{dis}(A,D)+t+\text{dis}(B,C) \ge 0$。其余三种边的组合也同理。这样我们也可以得到四个不等式：

$$-\text{dis}(A,D)-\text{dis}(B,C) \le s+t \le \text{dis}(D,A)+\text{dis}(C,B)$$
$$-\text{dis}(A,B)-\text{dis}(D,C) \le s-t \le \text{dis}(B,A)+\text{dis}(C,D)$$

> **Q**：这里有更多组合不同边的方式，为什么只需要取四种？  
> **A**：有负环必然有简单负环，故只需考虑简单负环。

以上得到的八个不等式就是 $(s,t)$ 可行的充要条件。问题变成了，在这八个不等式的前提下，求 $s+t$ 的最大值和最小值。这是一个线性规划问题，可以直接转化成半平面交。把 $(s,t)$ 放到坐标系上考虑，可以发现，解就是
$$\max(s+t)=\min\set{\text{dis}(D,A)+\text{dis}(C,B), \text{dis}(C,A)+\text{dis}(D,B)}$$
$$\min(s+t)=\max\set{-\text{dis}(A,D)-\text{dis}(B,C), -\text{dis}(A,C)-\text{dis}(B,D)}$$

> 具体而言，上面八个不等式，每个不等式都是在说：平面上，点 $(s,t)$ 落在某条直线的某侧。最后，$(s,t)$ 可能的位置构成了一个凸包。求 $s+t$ 的取值范围，相当于问直线 $s+t=K$ 在 $K$ 取何值时与凸包有交。

判断是否 $\max(s+t)<0$，与 $\min(s+t)>0$，或者 $\max(s+t)=\min(s+t)=0$，与其他题解提到的方式是等价的。这说明开头提到的条件确实是充分必要的。

参考讨论：
+ [本道题是否有同时记录差值最大和最小的必要](https://www.luogu.com.cn/discuss/1172234)
+ [关于dmin,dmax相互影响的疑问](https://www.luogu.com.cn/discuss/911004)

参考代码：
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, A, B;
    scanf("%d %d %d", &n, &A, &B);
    vector<string> mat(n);
    for (int i = 0; i < n; i++) {
        char buf[64];
        scanf("%s", buf);
        mat[i] = buf;
    }
    // 结点 0 为超级点，编码 1 <= w_i <= 3；1..n 为砝码
    int m = n + 1;
    const int INF = 1e9;
    vector<vector<int>> D(m, vector<int>(m, INF));
    for (int i = 0; i < m; i++) D[i][i] = 0;
    for (int i = 1; i <= n; i++) {
        D[0][i] = min(D[0][i], 3);   // w_i - w_0 <= 3
        D[i][0] = min(D[i][0], -1);  // w_0 - w_i <= -1 <=> w_i >= 1
    }
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++) {
            if (i == j) continue;
            char c = mat[i - 1][j - 1];
            if (c == '+' || c == '-') {
                int heavy = (c == '+') ? i : j, light = (c == '+') ? j : i;
                D[heavy][light] = min(D[heavy][light], -1); // w_轻 - w_重 <= -1
            } else if (c == '=') {
                D[i][j] = min(D[i][j], 0);
                D[j][i] = min(D[j][i], 0);
            }
        }
    for (int k = 0; k < m; k++)
        for (int i = 0; i < m; i++)
            for (int j = 0; j < m; j++)
                if (D[i][k] + D[k][j] < D[i][j]) D[i][j] = D[i][k] + D[k][j];

    long long c1 = 0, c2 = 0, c3 = 0;
    for (int C = 1; C <= n; C++) {
        if (C == A || C == B) continue;
        for (int E = C + 1; E <= n; E++) {
            if (E == A || E == B) continue;
            // X = (w_A + w_B) - (w_C + w_E)：两种配对取 min
            int maxX = min(D[C][A] + D[E][B], D[C][B] + D[E][A]);
            int maxY = min(D[A][C] + D[B][E], D[A][E] + D[B][C]); // max(-X)
            int minX = -maxY;
            if (minX >= 1) c1++;                    // 恒左重
            else if (maxX <= -1) c3++;              // 恒右重
            else if (minX == 0 && maxX == 0) c2++;  // 恒相等
        }
    }
    printf("%lld %lld %lld\n", c1, c2, c3);
    return 0;
}
```
