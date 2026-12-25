出题人题解。

### 声明

不认为这题比 C 困难。

题解中 subtask 顺序按照主观意愿排序，方式是先解决 $d \le 3$，然后写 $d = 4$。$d \le 3$ 按照证明难度排序（雾

以下给出的构造方案中，```#``` 表示黑色格子，```.``` 和未画出的部分都是白色格子。

同时为了方便，我们以 $u$ 作为一个黑格周围黑格的数量。

### $\text{Subtask}\ 2$

先给出结论。

$$
ans=\left\{
\begin{array}{ll}
0,n \le 2\\
1,n = 3\\
4,n = 4\\
3,n = 5\\
4,n = 6\\
6,n = 7\\
7,n = 9\\
n,n \equiv 0 \pmod 2\land n \ge 8\\
n - 1,n \equiv 1 \pmod 2 \land n \ge 11
\end{array}
\right.
$$

对于 $n \le 2$，答案显然是 $0$。

对于 $n = 3$，发现任何形状答案都是 $1$。

对于 $n = 4$，构造一个 $2 \times 2$ 的大正方形。

对于 $n = 5,6,9$，将这些黑色格子拼成一行。答案为 $n - 2$。

对于 $n = 7$，下面是构造方式。

::::info[$n = 7, d = 2$ 的构造方案]
```
##.
###
.##
```
::::

对于 $n \equiv 0 \pmod 2\land n \ge 8$ 的情况，容易发现此时一定可以找出一个长度 $\ge 8$ 的环。

具体地，对于 $n = 8 + 2k$，考虑这样一个图形：由 $3$ 列构成，第 $1,3$ 列都用 $k + 3$ 个黑色方格，对于第 $2$ 列则考虑在 $1,k+3$ 行各将白格染成黑色。

而对于 $n \equiv 1 \pmod 2 \land n \ge 11$ 的情况，考虑如下这种 8 字形构造方式：

::::info[$n = 15, d = 2$ 的构造方案]
```
###..
#.#..
#####
..#.#
..###
```
::::

设一个环的大小为 $l_1$，另一个大小为 $l_2$，显然有 $l_1,l_2$ 为偶数，并且可以构造出 $n = l_1 + l_2 - 1$ 的任何形态。$l_1,l_2$ 不能为 $0,2,6$，当然满足上述条件的的 $n$ 都是可以用这种形式表述的。

::::info[证明]

下面考虑证明。

对于 $n$ 比较小的情况，可以列举出所有形态进行证明，这里不再赘述。

注意到答案的上界显然是 $n$，于是只需要证明 $n \equiv 1 \pmod 2 \land n \ge 11$ 的时候答案上界是 $n - 1$。显然要想使答案为 $n$，只能构成一个环，而网格图上无法构成奇环，因此答案上界便是 $n - 1$。
::::

期望得分 $21 \text{pts}$。给这么多分很大程度上是因为 corner case 比较多。

### $\text{Subtask}\ 3$

这一档分还是非常善良的。还是先给出结论。

$$
ans=\left\{
\begin{array}{ll}
0,n \le 3\\
1,n = 4\\
n - 4,n \ge 5\\
\end{array}
\right.
$$

下面是构造方案。

要有一个与三个黑色格子相邻的黑色格子，至少需要 $n \ge 4$，于是 $n \le 3$ 的时候答案显然是 $0$，而 $n = 4$ 的时候，可以构造 T 字形做到答案为 $1$。

::::info[$n = 4,d = 3$ 的构造方案]
```
.#.
###
```
::::
考虑 $n \ge 5$ 的情况。

我们指出答案就是 $n - 4$。先给出构造方案。

考虑令 $p = \lfloor \frac{n-2}{2} \rfloor$，则先构造一个 $2 \times p$ 的矩形，若 $n \equiv 1 \pmod 2$，则在一边加一个黑格子。否则不用动。这样答案显然是 $n - 4$，除了四个角，都是与三个黑格子连通的。

举两个例子。

::::info[$n = 7, d = 3$ 的构造方案]
```
.###
####
```
::::

::::info[$n = 8, d = 3$ 的构造方案]
```
####
####
```
::::

::::info[证明]
我们考虑继续证明最优性。

考虑对于任意一个由 $\ge 5$ 个黑色方格组成的图形，我们需要找到至少 $4$ 个 $u \neq 3$ 的格子。

我们对这个图形的宽度 $w$ 进行分类讨论。

1. $w = 1$，这个时候图形显然是 $n$ 个黑色格子排成一排，$n$ 个黑色方格都满足 $u \neq 3$，那么由于 $n \ge 5$，显然至少能够找到 $4$ 个。

2. $w = 2$，那么找到第一行最左、第一行最右、第二行最左、第二行最右四个黑色格子。这里有一个问题，比如一行只有一个黑色格子。不过由于 $n \ge 5$，因此下面一行一定可以找到至少 $3$ 个满足 $u \neq 3$ 的黑色格子（与第一行那个不相交即可）。于是至少能够找到 $4$ 个。

3. $w \ge 4$，我们考虑第一行与最后一行，找到这两行的最左、最右两个黑色格子。如果第一行与最后一行的黑色格子数量都是 $\ge 2$ 的，那么显然就成功了。否则考虑令第一行只有一个黑色格子，往第二行寻找，如果第二行也只有一个格子，那么这个格子 $u = 2$，于是满足 $u \neq 3$。否则，找到任意一个与第一行那个黑色格子不相邻的黑色格子即可。最后一行往倒数第二行寻找是同理的。而由于 $w \ge 4$，因此这两种是不相交的。于是至少 $2 + 2 = 4$ 个。

4. $w = 3$，这个证明方式与 $w \ge 4$ 非常相似。依然考虑第一行与最后一行，考虑套用刚才的证明方式，发现只有一、三行都只有一个黑色格子，第二行是一串黑色格子的图形是不能证明的，那么我们只讨论这种形状。我们考虑在第二行找到两个与第一行、第三行那两个黑色格子都不相邻的黑色格子，容易发现 $n \ge 6$ 的时候都是可以的，这两个格子满足 $u \neq 3$。$n = 5$ 的时候进行枚举也能发现至少能够找到 $2$ 个 $u \neq 3$ 的黑色格子。加上第一、三行两个黑色格子，就也能凑到 $4$ 个。
::::

答案上界就是 $n - 4$，而我们构造出了 $n - 4$ 的方案，于是就证完了，比较繁杂，大体思想其实就是找到四个角，对一些特殊情况进行考虑。

期望得分 $27 \text{pts}$。

### $\text{Subtask}\ 1$

首先手玩一些小数据，因为小数据可以做出一些很神奇的东西（Subtask 2）。对于 $n = 1$，有 $ans = 0$。对于 $n = 2$，考虑唯一方式，这个时候两个黑格的 $u$ 都是 $1$，$ans = 2$。

接下来继续思考，发现对于 $3 \le n \le 5$，我们可以构造一个菊花图的形式做到 $n - 1$ 个 $u = 1$ 的黑格，这显然是最优的。

::::info[$n = 5, d = 1$ 的构造方案]
```
.#.
###
.#.
```
::::

接下来考虑一般形式。

下面先给出答案以及构造方式。

$$
ans=\left\{
\begin{array}{ll}
0,n = 1\\
2,n = 2\\
n - 1,3 \le n \le 5\\
2\lfloor \frac{n}{4} \rfloor + 2, n \ge 6 \land n \not\equiv 0 \pmod 4 \\
2\lfloor \frac{n}{4} \rfloor + 1, n \ge 6 \land n \equiv 0 \pmod 4 \\
\end{array}
\right.
$$

对于前三种已经给出了构造方式。对于后两种，令 $k = \lfloor \frac{n}{4} \rfloor$，考虑构造 $k$ 个丁字形，就像下面这样：

```
###
.#.
###
.#.

（省略若干）
```

这样之后 $u = 1$ 的数量是 $2k + 1$，如果 $n \ge 6 \land n \equiv 0 \pmod 4$ 的话，答案就是 $2\lfloor \frac{n}{4} \rfloor + 1$。

否则考虑从上面再引出来一条长度为 $n \bmod 4$ 的链，可以使答案再次增加 $1$。通过这样的方式，可以推出 $n \ge 6 \land n \not\equiv 0 \pmod 4$ 时答案为 $2\lfloor \frac{n}{4} \rfloor + 2$。

有点抽象，给出一些具体例子。

::::info[$n = 9, d = 1$ 的构造方案]
```
.#.
###
.#.
###
.#.
```
::::

::::info[$n = 10, d = 1$ 的构造方案]
```
.#.
.#.
###
.#.
###
.#.
```
::::

::::info[$n = 11, d = 1$ 的构造方案]
```
.#.
.#.
.#.
###
.#.
###
.#.
```
::::

::::info[$n = 12, d = 1$ 的构造方案]
```
###
.#.
###
.#.
###
.#.
```
::::

证明过程比较长，谨慎食用。

::::info[证明]
接下来是证明。这里要谢罪，因为证明是出完题之后补的，所以并不会按照正常的思考方式进行证明。并且，对于最优的图是一棵树的形式的证明是比较感性理解的。

把格变为图上的点（感觉说格子有点怪怪的）。

若要使 $u = 1$ 的黑格最多，出现环了断成链显然是不劣的（一个环上所有黑格的 $u$ 至少为 $2$ 了）。并且，原先有从环上引出点的节点的度数能够减少，使其能够挂上更多的叶子。

于是只需要考虑一棵树的形式。

这样就有 $\sum u_i = 2(n - 1)$。

我们考虑 $u = 1,2,3,4$ 的点数量分别为 $i_1,i_2,i_3,i_4$，那么显然有 $i_1 + 2i_2 + 3i_3 + 4i_4 = 2(n - 1), i_1 + i_2 + i_3 + i_4 = n$。可得 $i_1 = i_3 + 2i_4 + 2, n = i_2 + 2i_3 + 3i_4 + 2$，于是又有 $2i_1 = n - i_2 + i_4 + 2$，为了最大化 $i_1$，必须要最大化 $i_4 - i_2$。我们直接设 $\delta = i_4 - i_2$

接下来考虑网格图中一棵树的性质。

- $u = 4$ 的点与 $u = 3$ 或 $u = 4$ 的点之间需要有一个 $u = 2$ 的点连着（显然 $u$ 不可为 $1$）。

我们忽略所有叶子结点，再将 $u = 2$ 的点缩成一条边，那么就得到了一个只有原先的 $u = 3, u = 4$ 的点构成的图。

设 $E_4$ 为一端连着 $4$ 度点的边集，那么有 $|E_4| \le i_2$，这是因为一条边至少贡献一个二度点，这用到了上面的性质。

接下来考虑 $E_4$ 与 $i_4$ 的关系。

注意到 $u = 4$ 的点有 $i_4$ 个，至少用 $i_4 - 1$ 条边连在一起。又因为这些边必有一端连接 $u = 4$ 的点，因此必然属于 $E_4$。于是，$|E_4| \ge i_4 - 1$。

综上所述，我们推出了 $i_4 - 1 \le i_2$。这说明 $\delta \le 1$。

接下来我们再说明一个小结论。若 $i_3 > 0$，那么一定有 $|E_4| \ge i_4$。因为这样必须要有一条从 $u = 3$ 的点连到 $u = 4$ 的点的边，这样会多贡献一条。于是这种情况下有 $\delta \le 0$。

可以进入最终的证明了！我们对 $n$ 模 $4$ 的余数进行分类讨论。

在此之前，分析一下 $n$ 的同余关系。$n = i_2 + 2i_3 + 3i_4 + 2$，$i_2 = i_4 - \delta$，于是 $n = 4i_4 + 2i_3 + 2 - \delta$，$n \equiv 2i_3 + 2 - \delta \pmod 4$。

1. $n \equiv 1 \pmod 4$，之前有了 $\delta \le 1$，可以直接用。
2. $n \equiv 0 \pmod 4 \lor n \equiv 2 \pmod 4$，若 $\delta = 1$，那么 $n \equiv 2i_3 + 1 \pmod 4$，而这里又有 $n$ 是偶数，矛盾。于是 $\delta \le 0$。
3. $n \equiv 3 \pmod 4$，仿照上面的推理，不难发现 $\delta \neq 0$。那么 $\delta$ 能否为 $1$？也是不行的。如果这样的话，根据原先 $\delta \le 1$ 的取等条件，所有 $u = 4$ 的点之间都需要用恰好一个 $u = 2$ 的点进行连接。这样 $i_3 = 0$，那么 $n \equiv 1 \pmod 4$，与 $n \equiv 3 \pmod 4$ 矛盾。于是，$\delta \le -1$。

最终，我们成功证明了 $i_4 - i_2 = \delta \le f(n)$，其中有：

$$
f(n) \le \left\{
\begin{array}{ll}
1, n \equiv 1 \pmod 4\\
0, n \equiv 0 \pmod 4 \lor n \equiv 2 \pmod 4\\
-1, n \equiv 3 \pmod 4\\
\end{array}
\right.
$$

回到最初的式子 $2i_1 = n - i_2 + i_4 + 2$，再次根据 $n$ 模 $4$ 的余数进行分讨。下面的 $k$ 为正整数并且 $n \ge 6$。

- $n = 4k + 1$，有 $2i_1 \le n + 3$，于是 $i_1 \le 2k + 2$。
- $n = 4k + 2$，有 $2i_1 \le n + 2$，于是 $i_1 \le 2k + 2$。
- $n = 4k + 3$，有 $2i_1 \le n + 1$，于是 $i_1 \le 2k + 2$。
- $n = 4k$，有 $2i_1 \le n + 2$，于是 $i_1 \le 2k + 1$。

而在最初我们已经给出了相应的构造方案，现在又证明了这是上界，于是 $d = 1$ 的情况就成功解决了。
::::

至此，$d \le 3$ 便讨论结束了。顺便一提，这个题最初只有 $d \le 3$ 的情况。

期望得分 $34 \text{pts}$。

::::success[$34 \text{pts}$ 代码]
```cpp
#include <bits/stdc++.h>

int n, d;

void solve() {
    std::cin >> n >> d;

    if (d == 1) {
        if (n == 1) {
            std::cout << "0\n";
        } else if (n <= 2) {
            std::cout << "2\n";
        } else if (n <= 5) {
            std::cout << n - 1 << "\n";
        } else if (n % 2) {
            std::cout << (n - 1) / 4 * 2 + 2 << "\n";
        } else {
            std::cout << n / 2 + 1 << "\n";
        }
    } else if (d == 2) {
        if (n == 1) {
            std::cout << "0\n";
        } else if (n == 2) {
            std::cout << "0\n";
        } else if (n == 3) {
            std::cout << "1\n";
        } else if (n == 4) {
            std::cout << "4\n";
        } else if (n == 7) {
            std::cout << "6\n";
        } else {
            if (n >= 8 && n % 2 == 0) {
                std::cout << n << "\n";
            } else {
                if (n >= 11 && n % 2) {
                    std::cout << n - 1 << "\n";
                    return;
                }
                std::cout << n - 2 << "\n";
            }
        }
    } else {
        if (n <= 3) {
            std::cout << "0\n";
        } else {
            std::cout << std::max(1, n - 4) << "\n";
        }
    }
}

int main() {
    #ifndef ONLINE_JUDGE 
        freopen("test.in", "r", stdin);
        freopen("test.out", "w", stdout);
    #endif
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    std::cout.tie(nullptr);

    int t;
    std::cin >> t;

    while (t--) {
        solve();
    }

    return 0;
}
```
::::

### $\text{Subtask}\ 0$

可以写个 dfs 跑一遍，手搓若干组或者打表也行，反正数据范围是很小的。

期望得分 $42 \text{pts}$。

### $\text{Subtask}\ 4$

我们考虑一行行进行处理。很明显，若一行中的黑色格子是不连续的，那么拼在一起之后答案不劣（带着上面几行的一起拼起来）。

具体地，设黑色格子集合为 $B$，令每行最左端和最右端黑色格子染成白色之后所有黑色格子的集合为 $C$，定义第 $x$ 行黑色格子构成的集合 $S_x = \{y \in \mathbb{Z} : (x,y) \in B\}$。又令 $T_x = \{y \in \mathbb{Z} : (x,y) \in C\}$。则一行的四度点个数 $cnt_x \le |T_x \cap S_{x - 1} \cap S_{x + 1}| \le \min \{|T_x|,|S_{x-1}|,|S_{x+1}|\}$。

令 $f_x = |S_x|,g_x = |T_x|$。

考虑令 $S_x^*=\{\lfloor\frac{f_x-1}{2}\rfloor,\dots,\lfloor\frac{f_x}{2}\rfloor\},T_x^*=\{\lfloor\frac{g_x-1}{2}\rfloor,\dots,\lfloor\frac{g_x}{2}\rfloor\}$。这样，$\forall x \in \mathbb{Z},|S_x| = |S_x^*|,|T_x|=|T_x^*|,cnt_x^*= |T_x^* \cap S_{x - 1}^* \cap S_{x + 1}^*| = \min \{|T_x|,|S_{x-1}|,|S_{x+1}|\}$。于是 $\forall x \in \mathbb{Z}, cnt_x \le cnt^*_x$。

于是每行的黑色格子都是连续的。

这样就可以设计出 dp 了。$dp_{i,j,k}$ 表示用了 $i$ 个黑色格子，当前行为 $j$ 个，上一行为 $k$ 个所能贡献的最多 $u = 4$ 的格子。可以设计出时间复杂度 $O(n ^ 4)$，空间复杂度 $O(n ^ 3)$ 的 dp。具体地，初始 $dp_{i,j,k}$ 设为负无穷。$dp_{2,1,1} = 0$。对于 $i \ge 3$，$dp_{i,j,k} = \max \{dp_{i - 1, k, pre} + \min \{j,\max\{k-2,0\},pre\} \}$，若 $j + k = i$，则有 $dp_{i,j,k} = 0$。

若预处理则可以通过这一个包。至此期望得分 $57$ 分。

::::success[$57\text{pts}$ 代码]
```cpp
#include <bits/stdc++.h>

using u32 = unsigned;
using i64 = long long;
using u64 = unsigned long long;

const int N = 2e5 + 10;
const int M = 210;
const int INF = 1e9;

int n, d;
int dp[M][M][M], ans[M];

int f (int x, int y, int z) {
    return std::min(std::max(0, y - 2), std::min(x, z));
}

void solve() {
    std::cin >> n >> d;

    if (d == 1) {
        if (n == 1) {
            std::cout << "0\n";
        } else if (n <= 2) {
            std::cout << "2\n";
        } else if (n <= 5) {
            std::cout << n - 1 << "\n";
        } else if (n % 2) {
            std::cout << (n - 1) / 4 * 2 + 2 << "\n";
        } else {
            std::cout << n / 2 + 1 << "\n";
        }
    } else if (d == 2) {
        if (n == 1) {
            std::cout << "0\n";
        } else if (n == 2) {
            std::cout << "0\n";
        } else if (n == 3) {
            std::cout << "1\n";
        } else if (n == 4) {
            std::cout << "4\n";
        } else if (n == 7) {
            std::cout << "6\n";
        } else {
            if (n >= 8 && n % 2 == 0) {
                std::cout << n << "\n";
            } else {
                if (n >= 11 && n % 2) {
                    std::cout << n - 1 << "\n";
                    return;
                }
                std::cout << n - 2 << "\n";
            }
        }
    } else if (d == 3) {
        if (n <= 3) {
            std::cout << "0\n";
        } else {
            std::cout << std::max(1, n - 4) << "\n";
        }
    } else {
        std::cout << ans[n] << "\n";
    }
}

int main() {
    #ifndef ONLINE_JUDGE 
        freopen("test.in", "r", stdin);
        freopen("test.out", "w", stdout);
    #endif
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    std::cout.tie(nullptr);

    int t;
    std::cin >> t;

    for (int i = 1; i <= 200; ++i) {
        for (int j = 1; j <= 200; ++j) {
            for (int k = 1; k <= 200; ++k) {
                dp[i][j][k] = -INF;
            }
        }
    }
    dp[2][1][1] = 0;
    for (int i = 3; i <= 200; ++i) {
        for (int j = 1; j < i; ++j) {
            for (int k = 1; j + k < i; ++k) {
                for (int pre = 1; pre + j + k <= i; ++pre) {
                    dp[i][j][k] = std::max(dp[i][j][k], dp[i - j][k][pre] + f(j, k, pre));
                }
                ans[i] = std::max(ans[i], dp[i][j][k]);
            }
            dp[i][j][i - j] = 0;
        }
    }

    while (t--) {
        solve();
    }

    return 0;
}
```
::::

### $\text{Subtask}\ 5$

可以使用上面那个 dp 预处理挂机跑一跑。把数组变成 short 即可。应该不会花费很多时间。

期望得分 $65$ 分。

### $\text{Subtask}\ 6,7$

留给了一些高端 dp 或者高端打表的做法。正解实现较差，也可能会获得这一档分数。

期望得分 $72 \sim 80$ 分。

### $\text{Subtask}\ 8$

$n \le 4$ 的时候答案为 $0$，下面只关注 $n \ge 5$ 的情况。

可以通过之前的 dp 找找规律，发现答案是一个类似菱形的东西。

定义 $D_r=\{(x,y):|x|+|y|\le r\}$，则 $|D_r|=2r^2+2r+1$。在网格图上以一个曼哈顿距离定义的圆形（近似“菱形”）的形状展现。

::::info[$D_2$]
```
.......
...#...
..###..
.#####.
..###..
...#...
.......
```
::::

我们直接引用 Subtask 4 的行连续化证明及定义过程发现使每行都是 $\{\lfloor\frac{f_x-1}{2}\rfloor,\dots,\lfloor\frac{f_x}{2}\rfloor \}$ 这样的形式。需要最小化与白格相邻的黑色格子数量。

大致就是构造一个尽可能接近 $D_i$ 的东西，可以最小化。于是考虑先找到最大的 $g$ 使得 $|D_g| \le n$，然后先画出 $D_g$。

考虑在外面绕圈。若从最左端的黑色格子往上走一格作为初始格，绕外面一圈即可完成。

简单来说，大致是第一感一般是正方形，然后发现不对，构造一个斜着的正方形就是了。

由于 $|D_g| = 2g^2 + 2g + 1$，因此在 $n \ge 5$ 这一个大前提下，$g = \lfloor \frac{\sqrt{2n-1} - 1}{2} \rfloor$。随后的绕一圈的过程视实现可以做到单次询问 $O(n),O(\sqrt n),O(1)$ 的时间复杂度。示例代码给出了单次询问 $O(1)$ 的实现。不过亲测小常数单次询问 $O(\sqrt n)$ 也是可以冲过去的。

期望得分 $100 \text{pts}$。

::::success[$100\text{pts}$ 代码]
```cpp
#include <bits/stdc++.h>

using u32 = unsigned;
using i64 = long long;
using u64 = unsigned long long;

const int N = 2e5 + 10;
const int M = 210;
const int INF = 1e9;

int n, d, g, sum, tmp;

void solve() {
    std::cin >> n >> d;

    if (d == 1) {
        if (n == 1) {
            std::cout << "0\n";
        } else if (n <= 2) {
            std::cout << "2\n";
        } else if (n <= 5) {
            std::cout << n - 1 << "\n";
        } else if (n % 2) {
            std::cout << (n - 1) / 4 * 2 + 2 << "\n";
        } else {
            std::cout << n / 2 + 1 << "\n";
        }
    } else if (d == 2) {
        if (n == 1) {
            std::cout << "0\n";
        } else if (n == 2) {
            std::cout << "0\n";
        } else if (n == 3) {
            std::cout << "1\n";
        } else if (n == 4) {
            std::cout << "4\n";
        } else if (n == 7) {
            std::cout << "6\n";
        } else {
            if (n >= 8 && n % 2 == 0) {
                std::cout << n << "\n";
            } else {
                if (n >= 11 && n % 2) {
                    std::cout << n - 1 << "\n";
                    return;
                }
                std::cout << n - 2 << "\n";
            }
        }
    } else if (d == 3) {
        if (n <= 3) {
            std::cout << "0\n";
        } else {
            std::cout << std::max(1, n - 4) << "\n";
        }
    } else {
        if (n <= 4) {
            std::cout << "0\n";
            return;
        }

        g = (sqrt(n * 2 - 1) - 1) / 2;
        sum = g * (g + 1) * 2 + 1;
        tmp = sum - g * 4, n -= sum;
        if (n <= g) {
            std::cout << tmp + std::max(0, n - 1) << "\n";
            return;
        }
        n -= (g + 1), tmp += (g - 1);
        tmp += std::min(n, g), n = std::max(0, n - g);
        n = std::max(0, n - 1);
        tmp += std::min(n, g), n = std::max(0, n - g);
        n = std::max(0, n - 1);
        std::cout << tmp + n << "\n";
    }
}

int main() {
    #ifndef ONLINE_JUDGE 
        freopen("test.in", "r", stdin);
        freopen("test.out", "w", stdout);
    #endif
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    std::cout.tie(nullptr);
    
    int t;
    std::cin >> t;

    while (t--) {
        solve();
    }

    return 0;
}
```
::::

### 后记

限于水平，很多证明都是感性理解的。如果有比较优美严谨的证明最优性的方式欢迎提出。~~当然希望这个号不要因为这个神秘题目没了。~~

https://jan.ucc.nau.edu/~ns46/research/ws.pdf 这有一篇相关论文，可以看看。赛前没查到。
