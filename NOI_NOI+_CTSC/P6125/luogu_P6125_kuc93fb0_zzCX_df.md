### 猜猜题目

[P6125 [JSOI2009] 有趣的游戏](https://www.luogu.com.cn/problem/P6125)

### 猜猜时空：

已知 $1 \le n, l, m \le 10$，所以我们可以向小于 $O(n^7)$ 的时间复杂度方向思考。

~~（以上内容均为废话）~~

### 猜猜算法：

我们发现读入有多个短串，最终类似于问在一个长串中第一个出现的短串，故考虑 AC 自动机。

又因为最后要求概率，所以直接贪心或其他想法都是不行的，故考虑 AC 自动机上概率 DP。

那么又到人见人爱（骂）的 DP 环节了，我们考虑常规 DP，设 $f_{i,j,k}$ 为第 $i$ 个玩家，目前长串长度为 $j$，处于 Trie 上 $k$ 号节点胜利的概率。

然后你会发现这样设计根本无法转移。

我们考虑将 $i$ 号玩家胜利的条件分为两部分：
- 串中其他字符串都没有出现，即其他玩家都没有胜利。
- $i$ 号短串最后作为长串后缀出现。

##### 第一部分：

依旧考虑传统 AC 自动机上 DP，令 $g_{i,j}$ 表示目前长度为 $i$，且没有包含任何短串，即目前长串没有人获胜，处于 Trie 上 $j$ 号节点的被访问的**概率**。

然后你再瞪一下题目，哎？怎么没有长度，然后发现长度任意，那我们必须去掉第一维。

设 $g_i$ 表示在整个游戏结束之前，机器停在（访问）安全节点 $i$ 的总次数的**期望**。

转移方程为：
$$ g_{\text{son}(i, c)} = \sum_{c} g_i \cdot [\neg \text{isend}(\text{son}(i, c))] + [\text{son}(i, c) = 0] $$

其中 $\text{isend}(u)$ 表示节点 $u$ 到根的路径是否作为某个短串的后缀，以此来保证目前没有匹配上任何短串；$\text{son}(u, c)$ 表示节点 $u$ 通过字符 $c$ 转移到的子节点；$[\cdot]$ 为艾弗森括号，当条件成立时值为 $1$，否则为 $0$。

然后发现这个 DP 可能存在后效性，又注意到我们猜的时间复杂度范围特别大，~~所以可以大胆地想~~。

我们将右边变量移到左边，构建线性方程组：
$$ g_{\text{son}(i, c)} - \sum_{c} g_i \cdot [\neg \text{isend}(\text{son}(i, c))] = [\text{son}(i, c) = 0] $$

所以我们传统地使用高斯消元解方程。

解方程时需要注意 $g_0$ 对应的常数项需要初始化为 $1$，来表示初始时有期望 $1$ 次安全地停在 $0$ 号节点，然后其他的就很高斯消元板子了。

这时候善于观察（可以看到加粗字体）的小朋友就要问了：为什么从“概率”变成“期望”了？

###### 说明：

- 首先，我们确定要去掉长度这一维，因为机器可以一直不出串，获胜步数 $T$ 可以是 $T, T+1, T+2, \dots$ 一直到无穷。
- 这意味着 DP 要推无穷多层时间，而那个求和是无限的。
- 你无法在有限步内算完——时间维根本无法收敛到一个有限表格上。
- 故这就是「概率」这条路走不通的地方。

期望为什么可行这里就不说明了，读者可以自行理解。如果实在不明白，也可以将期望看做概率，这样理解也没有什么问题，相对理解也更容易。

##### 第二部分：

这部分就简单了。

不妨设 $f_i$ 表示 $i$ 号玩家胜利的概率，那么你可以枚举 $i$ 号子串出现的前一个位置，不妨设为 $j$ 号节点。

然后你就可以暴力从 $j$ 号节点开始，在 Trie 上遍历 $i$ 号短串，然后不断乘上对应字符出现的概率。

最后 $f_i$ 加上在 $j$ 节点开始匹配成功的概率贡献即可。

### 猜猜代码：

~~猜错了，没有代码。~~

```cpp
#include <bits/stdc++.h>

using namespace std;
using db = double;

const int N = 15;
const db eps = 1e-12;
int n, l, m;
db f[N], p[N];
char s[N][N];
namespace Matrix {
    inline void Gauss(db a[][N * N], int h) {
        for (int j = 0; j <= h; j++) {
            int pos = j;
            for (int i = j; i <= h && fabs(a[pos][j]) < eps; i++) if (fabs(a[i][j]) > eps)
                pos = i;
            swap(a[pos], a[j]);
            for (int i = 0; i <= h; i++) if (i != j && fabs(a[i][j]) > eps) {
                db rate = a[i][j] / a[j][j];
                for (int k = j; k <= h + 1; k++) a[i][k] -= a[j][k] * rate;
            }
            db v = a[j][j];
            for (int k = j; k <= h + 1; k++) a[j][k] /= v;
        }
    }
} using namespace Matrix;
namespace AC_automaton {
    #define fail(p) tr[(p)].fail
    #define iend(p) tr[(p)].isend
    struct Trie {
        int fail, son[N];
        bool isend;
        inline int& operator [] (int x) { return son[x]; }
    } tr[N * N];
    int tot;
    static db g[N * N][N * N];
    inline void Insert(const char *str) {
        int pos = 0;
        for (; *str; ) {
            char ch = *str++;
            int &to = tr[pos][ch - 'A'];
            if (!to) to = ++tot;
            pos = to;
        }
        iend(pos) = true;
    }
    inline void Getfail() {
        static queue<int> q;
        for (int i = 0; i < m; i++) if (tr[0][i]) q.push(tr[0][i]);
        for (; !q.empty(); ) {
            int x = q.front(); q.pop();
            for (int i = 0; i < m; i++) {
                int to = tr[fail(x)][i];
                if (tr[x][i]) {
                    fail(tr[x][i]) = to; iend(tr[x][i]) |= iend(to);
                    q.push(tr[x][i]);
                } else tr[x][i] = to;
            }
        }
    }
    inline void Search_g() {
        for (int i = 0; i <= tot; i++) g[i][i] = 1;
        g[0][tot + 1] = 1;
        for (int i = 0; i <= tot; i++)
            for (int j = 0; j < m; j++) if (!iend(tr[i][j]))
                g[tr[i][j]][i] -= p[j];
        Gauss(g, tot);
    }
    inline void Search_f() {
        for (int i = 0; i < n; i++) 
            for (int j = 0; j <= tot; j++) if (fabs(g[j][tot + 1]) > eps) {
                db tp = g[j][tot + 1];
                int pos = j;
                for (int k = 1; k <= l; k++) {
                    pos = tr[pos][s[i][k] - 'A'];
                    if (k < l && (!pos || iend(pos))) { tp = 0; goto Update; };
                    tp *= p[s[i][k] - 'A'];
                }
                Update:
                f[i] += tp;
            }
    }
    #undef fail
    #undef iend
} using namespace AC_automaton;

int main() {
    scanf("%d%d%d", &n, &l, &m);
    for (int i = 0; i < m; i++) {
        int tp, tq; scanf("%d%d", &tp, &tq);
        p[i] = 1. * tp / tq;
    }
    for (int i = 0; i < n; i++) {
        scanf("%s", s[i] + 1);
        Insert(s[i] + 1);
    }
    Getfail();
    Search_g();
    Search_f();
    for (int i = 0; i < n; i++) printf("%.2lf\n", f[i]);
    return 0;
}
```
### 猜猜结尾：
求管理员通过qwq。
