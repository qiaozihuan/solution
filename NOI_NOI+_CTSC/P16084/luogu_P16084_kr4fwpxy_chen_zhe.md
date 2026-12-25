### 题意简述

一个 IFFY 程序依次执行若干条 `if` 语句。每条语句只读取第一个单词的一个比特和第二个单词的一个比特；如果表达式为真，就立即返回这一行给出的返回值。若所有语句都没有触发，则返回最后一行给出的默认值。

长度为 $k$ 的单词一共有 $2^k$ 个。令程序在单词 $x,y$ 上的返回值为 $f(x,y)$，需要统计：

- 满足 $f(x,x)=1$ 的单词 $x$ 的数量；
- 满足 $f(x,y)=f(y,x)=1$ 的有序二元组 $(x,y)$ 的数量；
- 满足 $f(x,y)=f(y,z)=1$ 且 $f(x,z)=0$ 的有序三元组 $(x,y,z)$ 的数量。

### 思路

令 $m=2^k$。因为 $k\le 10$，所以 $m\le 1024$，所有有序单词对一共只有 $m^2\le 2^{20}$ 个。只要能求出每一对单词的函数值，就可以把整个函数看成一个 $m\times m$ 的布尔矩阵。

真正不能直接模拟的是程序行数：$n$ 最大为 $2\times 10^5$。如果对每一对单词都从第一行开始执行，复杂度会达到 $O(nm^2)$。下面先把整个程序压缩到至多 $4k^2\le 400$ 个有效记录。

一条语句中的表达式只含有两个布尔变量 $x,y$。因此，无论表达式多长，它的作用都可以用四种输入下的返回值完整表示：

$$
(x,y)\in\{(0,0),(0,1),(1,0),(1,1)\}.
$$

将输入组合编号为 $c=2x+y$，再用一个四位二进制数记录表达式的真值。第 $c$ 位为 $1$，表示表达式在这一组输入上为真。例如，变量 `x` 的真值表是 $1100_2$，变量 `y` 的真值表是 $1010_2$。

这样就可以直接在四位真值表上计算表达式：

- `!A` 对应 $A\mathbin{\mathtt{xor}}15$；
- `A=B` 对应 $(A\mathbin{\mathtt{xor}}B)\mathbin{\mathtt{xor}}15$；
- `&`、`|`、`^` 分别对应整数的按位与、按位或、按位异或。

代码使用递归下降解析表达式。按照题目给出的优先级，从低到高依次处理 `^`、`|`、`&`、`=`、`!` 和括号。每一层的二元运算都用循环处理，因此也满足左结合。

接下来考虑如何压缩所有语句。一条语句可以由以下信息描述：

- 它读取第一个单词的第 $a$ 位；
- 它读取第二个单词的第 $b$ 位；
- 当前两个比特组成的输入 $c\in\{0,1,2,3\}$；
- 表达式在输入 $c$ 下是否为真。

对每个四元组 $(a,b,c)$，只需要保留表达式在输入 $c$ 下为真的最早一条语句，并记录它的行号和返回值。更晚的同类语句不可能起作用，因为只要它能够触发，前面保留的语句也一定能够触发，并且程序已经提前返回。

因此只需要维护

$$
\operatorname{fst}[a][b][c],
$$

其中 $1\le a,b\le k$，$0\le c<4$，总共只有 $4k^2$ 个位置。读取语句时，先求出表达式的四位真值表。对于真值表中每一个为 $1$ 的输入 $c$，如果 $\operatorname{fst}[a][b][c]$ 还没有被填写，就用当前语句填写它。

现在固定两个完整单词 $X,Y$。对于每一对比特位置 $(a,b)$，当前真正代入表达式的输入已经确定：

$$
c=2\operatorname{bit}(X,a)+\operatorname{bit}(Y,b).
$$

在所有读取位置为 $(a,b)$ 的语句中，最早能够触发的就是 $\operatorname{fst}[a][b][c]$。再枚举所有 $k^2$ 对位置，取行号最小的记录，便得到了整个程序最早触发的语句。如果不存在这样的记录，就使用最后的默认返回值。

这个过程确实与原程序完全等价：每条语句只属于唯一的一对位置 $(a,b)$，所以全局最早触发的语句，一定是每一组“最早触发语句”中的最小者。反过来，每个被选中的记录也确实对应一条在 $X,Y$ 上表达式为真的原语句。

于是可以在 $O(m^2k^2)$ 的时间内求出整个关系。定义

$$
R_{x,y}=[f(x,y)=1].
$$

为了统计后三类答案，使用位集保存矩阵。`row[x]` 的第 $y$ 位表示 $R_{x,y}$，而 `col[y]` 的第 $x$ 位也表示 $R_{x,y}$。也就是说：

- `row[x]` 保存所有满足 $f(x,y)=1$ 的 $y$；
- `col[z]` 保存所有满足 $f(y,z)=1$ 的 $y$。

第一类答案直接枚举 $x$，统计 $R_{x,x}=1$ 的数量。

对于固定的 $x$，如果某个 $y$ 同时出现在 `row[x]` 和 `col[x]` 中，就有

$$
f(x,y)=1,\qquad f(y,x)=1.
$$

因此 `row[x] & col[x]` 中的 $1$ 的数量，就是以 $x$ 为第一个元素的对称性反例数量。枚举所有 $x$ 并求和即可。这里统计的是有序二元组，所以 $(x,y)$ 和 $(y,x)$ 会分别计数；当 $x=y$ 且 $f(x,x)=1$ 时，也会计入一次，这正是题目对参数赋值的计数方式。

最后考虑传递性。固定 $x,z$，只有 $R_{x,z}=0$ 时才可能出现反例。此时，一个中间单词 $y$ 构成反例，当且仅当

$$
R_{x,y}=1,\qquad R_{y,z}=1.
$$

第一个条件表示 $y$ 在 `row[x]` 中，第二个条件表示 $y$ 在 `col[z]` 中。因此合法的 $y$ 恰好是位集 `row[x] & col[z]` 中的所有元素。枚举所有满足 $R_{x,z}=0$ 的有序对 $(x,z)$，累加交集的 `popcount`，就得到了所有传递性反例。

每个反例三元组都由它的第一项 $x$ 和第三项 $z$ 唯一确定一次，所以这种统计既不会遗漏，也不会重复。

### 复杂度分析

设所有表达式的总长度为 $L$，令 $m=2^k$。

解析输入并压缩语句需要 $O(n+L)$ 的时间。

计算全部 $m^2$ 个函数值时，每个有序单词对枚举 $k^2$ 对位置，时间复杂度为 $O(m^2k^2)$。

使用 $64$ 位整数保存位集后，对称性统计需要 $O(m^2/64)$ 的时间，传递性统计需要 $O(m^3/64)$ 的时间。因此总时间复杂度为

$$
O\left(n+L+4^k k^2+\frac{8^k}{64}\right).
$$

需要保存行位集和列位集，空间复杂度为 $O(m^2)$ 位，即 $O(4^k)$ 位；另外的语句压缩数组只占 $O(k^2)$ 空间。

所有答案均使用 `long long` 保存。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

// 将表达式计算成四位真值表
struct Parser {
    string s;
    int p = 0;

    int atom() {
        if (s[p] == '(') {
            ++p;
            int v = expr();
            ++p; // 跳过右括号
            return v;
        }
        char c = s[p++];
        if (c == 'x') return 12; // 1100
        if (c == 'y') return 10; // 1010
        return c == '1' ? 15 : 0;
    }

    int neg() {
        if (s[p] == '!') {
            ++p;
            return neg() ^ 15;
        }
        return atom();
    }

    int eq() {
        int v = neg();
        while (p < (int)s.size() && s[p] == '=') {
            ++p;
            v = (v ^ neg()) ^ 15;
        }
        return v;
    }

    int land() {
        int v = eq();
        while (p < (int)s.size() && s[p] == '&') {
            ++p;
            v &= eq();
        }
        return v;
    }

    int lor() {
        int v = land();
        while (p < (int)s.size() && s[p] == '|') {
            ++p;
            v |= land();
        }
        return v;
    }

    int expr() {
        int v = lor();
        while (p < (int)s.size() && s[p] == '^') {
            ++p;
            v ^= lor();
        }
        return v;
    }

    int run(string t) {
        s = move(t);
        p = 0;
        return expr();
    }
};

struct Rule {
    int id, val;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k;
    cin >> n >> k;

    const int INF = 1e9;
    Rule fst[10][10][4];
    for (auto &a : fst)
        for (auto &b : a)
            for (auto &c : b)
                c = {INF, 0};

    Parser ps;
    for (int i = 0, a, b, r; i < n; ++i) {
        string s;
        cin >> a >> b >> s >> r;
        int mask = ps.run(s);
        --a, --b;

        for (int c = 0; c < 4; ++c) {
            if ((mask >> c & 1) && fst[a][b][c].id == INF)
                fst[a][b][c] = {i, r};
        }
    }

    int last;
    cin >> last;

    int m = 1 << k;
    int w = (m + 63) >> 6;
    using ull = unsigned long long;

    vector<vector<ull>> row(m, vector<ull>(w));
    vector<vector<ull>> col(m, vector<ull>(w));

    // 求出每一对单词的函数值
    for (int x = 0; x < m; ++x) {
        for (int y = 0; y < m; ++y) {
            Rule best{INF, last};

            for (int a = 0; a < k; ++a) {
                for (int b = 0; b < k; ++b) {
                    int c = ((x >> a & 1) << 1) | (y >> b & 1);
                    Rule cur = fst[a][b][c];
                    if (cur.id < best.id) best = cur;
                }
            }

            if (best.val) {
                row[x][y >> 6] |= 1ULL << (y & 63);
                col[y][x >> 6] |= 1ULL << (x & 63);
            }
        }
    }

    long long refl = 0, sym = 0, trans = 0;

    for (int x = 0; x < m; ++x) {
        refl += row[x][x >> 6] >> (x & 63) & 1;

        for (int j = 0; j < w; ++j)
            sym += __builtin_popcountll(row[x][j] & col[x][j]);

        for (int z = 0; z < m; ++z) {
            if (row[x][z >> 6] >> (z & 63) & 1) continue;

            for (int j = 0; j < w; ++j)
                trans += __builtin_popcountll(row[x][j] & col[z][j]);
        }
    }

    cout << refl << ' ' << sym << ' ' << trans << '\n';
    return 0;
}
```
