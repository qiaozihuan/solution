不想写复杂数据结构的看过来。本题普遍代码长度在 $3 \sim 5 \text{ kb}$，而笔者的做法只要 $2 \text{ kb}$ 左右，压缩一下可达 $1 \text{ kb}$，[提交记录](https://www.luogu.com.cn/record/274497679)。

没看题解就开始乱搞，想不到那么暴力的做法也能通过。不过必须要强调的是，这是 2017 年的题，也许由于测评机的限制才有 $4.5 \text{ s}$ 的时间限制，也才得以让这个做法在如今能被通过。

## 思路

做法的关键在于「**数据全是随机的**」，并且给了 $4.5 \text{ s}$ 的充裕时限。这也许暗示着常数极小的暴力也可以通过。具体复杂度证明见文末。

通过区间操作和单点查询，很套路地想到**扫描线加离线处理**。

既然询问全是单点查询，我们可以把所有操作离线下来，从位置 $1$ 到 $n$ 从左到右扫描。对于任意一个位置 $pos$，我们只需要维护**当前覆盖在 $pos$ 上的所有修改操作**。可以想象一下一个横着的数轴加一个竖着的时间轴。

当处理到 $pos$ 时，直接按时间顺序把这些操作依次应用到初值上，就能得出当前位置在任意时刻的答案。

为了高效维护「当前覆盖的修改操作」，可以利用差分的思想：一个区间修改 $[l, r]$，相当于在 $l$ 处加入这个操作，在 $r + 1$ 处剔除这个操作。

由于修改操作必须严格按照**时间顺序**执行（加法乘法不满足交换律，加上取模更麻烦），我们需要一个既能快速插入与删除、又能按顺序遍历的数据结构。显然，**双向链表**是完美的选择。

实现上就是经典的离线操作加链表。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1.5e5 + 10;
const int mod = 998244353;
int opt[N], val[N], dead[N];
vector<int> add[N], del[N];
vector<pair<int, int>> qry[N];
int qcnt;
int L[N], R[N], ans[N];
int n, m;

inline int read()
{
    int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
            f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}

inline void write(long long x)
{
    if (x < 0)
    {
        putchar('-');
        x = -x;
    }
    if (x > 9)
        write(x / 10);
    putchar(x % 10 + '0');
}

int main()
{
    n = read();
    m = read();

    for (int i = 1; i <= m; ++i)
    {
        dead[i] = m + 1;
        int op, l, r, d;
        op = read();
        if (op == 1 || op == 2)
        { // 记录修改操作的端点
            l = read();
            r = read();
            d = read();
            opt[i] = op;
            val[i] = d % mod;
            add[l].push_back(i);
            del[r + 1].push_back(i);
        }
        else if (op == 3)
        { // 记录查询操作
            qcnt++;
            l = read();
            qry[l].push_back({i, qcnt});
        }
        else
        { // 记录撤销操作的死亡时间
            l = read();
            dead[l] = i;
        }
    }

    // 初始化双向链表头尾
    R[0] = m + 1;
    L[m + 1] = 0;

    for (int pos = 1; pos <= n; ++pos)
    {
        // 删掉过期操作
        for (int u : del[pos])
        {
            L[R[u]] = L[u];
            R[L[u]] = R[u];
        }

        // 插入新操作，保持链表按时间递增
        int nxt = R[0];
        for (int u : add[pos])
        {
            while (nxt <= m && nxt < u)
                nxt = R[nxt];
            L[u] = L[nxt];
            R[u] = nxt;
            R[L[nxt]] = u;
            L[nxt] = u;
        }

        // 处理当前位置的所有查询
        for (pair<int, int> u : qry[pos])
        {
            int curt = u.first, id = u.second;
            int curr = R[0];
            long long res = 0;

            // 顺着链表暴力算
            while (curr <= curt)
            {
                // 如果操作在查询之前就被撤销了，直接跳过
                if (dead[curr] < curt)
                {
                    curr = R[curr];
                    continue;
                }

                if (opt[curr] == 1)
                {
                    res += val[curr];
                    if (res >= mod)
                        res -= mod;
                }
                else
                {
                    res = res * val[curr] % mod;
                }
                curr = R[curr];
            }
            ans[id] = res;
        }
    }

    for (int i = 1; i <= qcnt; ++i)
    {
        write(ans[i]);
        putchar('\n');
    }
    return 0;
}
```

## 时间复杂度证明

**1. 平均跨度计算**

把所有可能的 $(l, r)$ 组合产生的跨度加起来（记为总和 $S$），然后除以总的情况数 $n ^ 2$。

$$E = \frac{S}{n ^ 2}$$

跨度为 $k$（其中 $k = r - l + 1$）的情况，总共会出现 $2(n - k)$ 次。

总和 $S$ 的表达式为：

$$S = \sum _ {k = 1} ^ {n - 1} k \cdot 2(n - k)$$

整理得：

$$S = 2n \sum _ {k = 1} ^ {n - 1} k - 2 \sum _ {k = 1} ^ {n - 1} k ^ 2$$

把两个已知的公式代入上面的式子中：

- 等差数列求和：$\sum _ {k = 1} ^ {n - 1} k = \dfrac{n(n - 1)}{2}$。
- 平方和公式：$\sum _ {k = 1} ^ {n - 1} k ^ 2 = \dfrac{n(n - 1)(2n - 1)}{6}$。

整理得：

$$S = \frac{n(n ^ 2 - 1)}{3}$$

把 $S$ 代入 $E$ 得：

$$E = \frac{n ^ 2 - 1}{3n}$$

拆开得：

$$E = \frac{n}{3} - \frac{1}{3n}$$

数据规模 $n$ 非常大时，后面那一项 $-\dfrac{1}{3n}$ 无限趋近于 $0$。

所以**一个随机生成的区间，其平均覆盖长度等于 $\dfrac{n}{3}$**。

**2. 操作类型分布**

当数据足够随机时，近似认为：

- 修改操作（$op = 1$ 或 $op = 2$）：约 $\dfrac{m}{2}$ 个。
- 查询操作（$op = 3$）：约 $\dfrac{m}{4}$ 个。
- 撤销操作（$op = 4$）：约 $\dfrac{m}{4}$ 个。

每个修改操作被撤销的概率约为 $\dfrac{1}{2}$（撤销操作数约为修改操作数的一半）。

**3. 一次查询的期望代价**

对于一个位于位置 $p$、时间为 $t$ 的查询，链表里需要遍历的操作数等于所有修改操作中，**既覆盖 $p$、又在 $t$ 之前没被撤销**的操作数。

$$E[\text{单次查询遍历数}] = \underbrace{\frac{m}{2}} _ {\text{修改操作数}} \times \underbrace{\frac{1}{3}} _ {\text{被操作覆盖概率}} \times \underbrace{\frac{1}{2}} _ {\text{未被撤销概率}} = \frac{m}{12}$$

**4. 总期望复杂度**

查询有 $\dfrac{m}{4}$ 个，每次代价 $\dfrac{m}{12}$，因此：

$$E[\text{总复杂度}] = \frac{m}{4} \times \frac{m}{12} = \frac{m ^ 2}{48}$$

当 $m$ 取最大值时，$\dfrac{m ^ 2}{48} \approx \dfrac{150000 ^ 2}{48} \approx 4.7 \times 10 ^ 8$，这在 $4.5 \text{ s}$ 限制内可以通过。

**综上，期望复杂度为 $O(m ^ 2)$，但带有极小的常数 $\dfrac{1}{48}$。**

## 相关题目

推荐两道比较相关的题目。

- 离线处理：[P3863 序列](https://www.luogu.com.cn/problem/P3863)。
- 撤销操作：[P4588 \[TJOI2018\] 数学计算](https://www.luogu.com.cn/problem/P4588)。
