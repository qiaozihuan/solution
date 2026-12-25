我看这道题的题解貌似讲的都不太详细，对于完全没有思路的同学很不友好。这里我提供一种比较易懂的思路。

题目描述：[P3213 [HNOI2011] 勾股定理](https://www.luogu.com.cn/problem/P3213)

## 题目简述

给定 $N$ 根木棍，每根木棍有一个整数长度 $h_i$。你需要从这些木棍中挑选出若干根，使得挑选出的木棍中，任意两根的长度都不能构成“互质勾股数对”。求满足条件的挑选方案总数，结果对 $10^9+7$ 取模。

对于两个正整数 $A$ 和 $B$，如果满足以下两个条件，则称 $(A, B)$ 为互质勾股数对：

1. **勾股定理关系**：存在正整数 $C$，使得 $A^2 + B^2 = C^2$。

2. **互质关系**：$A$ 与 $B$ 互质（即 $\gcd(A, B) = 1$）。

## 推导过程

我们先考虑长度为 $L$ 的木棍对答案的贡献。

如果长度为 $L$ 的木棍有 $cnt[L]$ 根，我们要么一根都不选（$1$ 种选法），要么至少选一根。如果选了长度为 $L$ 的木棍，那么它的“天敌”长度就都不能选。这里的“天敌”是指对于长度 $L$，所有满足 $L^2 + y^2 = z^2$ 并且 $z$ 为正整数的正整数 $y$。

* 如果我们决定选长度为 $L$ 的木棍：从 $cnt[L]$ 根里选出至少一根的方案数是 $2^{cnt[L]} - 1$。

* 如果我们决定不选长度为 $L$ 的木棍：方案数是 $1$。

我们将每一个长度看作图中的一个点。

如果两个长度 $x$ 和 $y$ 满足 $x^2 + y^2 = z^2$，就在 $x$ 和 $y$ 之间连一条无向边。

此时，**目标变为了**：在这个图上选出一个点集，使得点集中任意两点之间没有边，这在图论中叫独立集。

最大独立集在通用图上是一个典型的 NP-Hard 问题。其中，NP-Hard 问题指目前没有找到任何能在多项式时间内解决它们的算法。对于这类问题，目前的方案基本只有“暴力枚举”或者“死磕搜索”。随着数据 $N$ 稍微变大，计算量就会发生指数级爆炸。

如果用通用最大独立集算法（比如搜索或回溯），很明显是无法解决这道题的。

也许有些人会想到二分图，但是由于图中可能有**奇环**，所以图并不一定是**二分图**。即便它是二分图，求方案数依然需要处理环。

我们现在继续考虑如何找到所有的边。

直接枚举所有的 $x, y$ 对是 $O(maxh^2)$（$maxh$ 是最大长度 $10^6$），显然不行。我们需要高效地找出所有满足 $x^2 + y^2 = z^2$ 的点对。

学过数学竞赛的或者稍微对数论有些了解的同学可能会想到利用**勾股数构造公式**：

给定任意两个正整数 $m$ 和 $n$（满足 $m > n > 0$），可以通过以下公式构造一组勾股数：
* $a = m^2 - n^2$
* $b = 2mn$
* $c = m^2 + n^2$

这组数一定满足勾股定理：$a^2+b^2=c^2$。

但是如果直接枚举 $m,n$ 会导致生成的**勾股数**可能不满足**互质**的条件并且可能会生成**重复的勾股数**。

因此我们需要生成**互质勾股数**，其需要满足：

1. $m$ 和 $n$ 互质：即 $\gcd(m, n) = 1$。
2. $m > n > 0$。
3. $m$ 和 $n$ 一奇一偶：即 $m \not\equiv n \pmod 2$。

前两个条件都很好理解，这里我们证明一下为什么满足第三个条件。

首先，如果两者都是偶数，那么它们肯定不互质（都能被 $2$ 整除）。

其次，假设 $m$ 和 $n$ 都是奇数。那么

* $a = m^2 - n^2$：奇数的平方是奇数，奇数减奇数结果是偶数。

* $b = 2mn$：由于有系数 $2$，结果必然是偶数。

* $c = m^2 + n^2$：奇数加奇数结果也是偶数。

这意味着它们都能被 $2$ 整除，$\gcd(a, b, c) \ge 2$，它们不是互质勾股数。

**互质勾股数**又叫做**本原勾股数**，这个生成公式又叫做**欧几里得公式**。

现在我们建好了边，考虑怎么计算贡献。

很明显，我们构建的图可能是由多个**连通块**构成的。

对于每一个连通块：

1. 如果是树：
* 因为要计算方案数，很明显我们可以想到使用树形 DP。设 $dp[u][0]$ 为不选点 $u$ 的方案数，$dp[u][1]$ 为选点 $u$ 的方案数。
* $dp[u][0] = \prod_{v \in son(u)} (dp[v][0] + dp[v][1])$
* $dp[u][1] = \text{choice}[u] \times \prod_{v \in son(u)} dp[v][0]$

其中，$choice[u]$ 指如果我要选长度为 $u$ 的木棍，一共有多少种选法。

这个状态转移方程很显而易见，这里就不再解释怎么推导的了。

2. 如果是包含环的图：

通过 DFS 找到所有非树边（环边）。对于每一条非树边 $(u, v)$，它限制了 $u$ 和 $v$ 不能同时选。使用搜索枚举非树边的状态：

* 状态 1：不选 $u$。
* 状态 2：选 $u$（则必须不选 $v$）。每确定一种状态组合，就跑一次树形 DP，累加方案数即可。

值得注意的是，请搞清楚，建**双向边**并不代表构成环，双向边在 DFS 遍历时，通过判断是否是**父亲节点**就可以轻松跳过，它不叫环。

那为什么要建无向边呢？这是很显然的。有向边会把一个冲突块割裂。比如 $A \to B \to C \to A$，如果用有向边且方向建反了，可能认为它们不相关，但实际上它们三个互相制约。

事实上，**勾股数**构成的图是非常稀疏的。大部分点可能只是孤立的，或者只是一条简单的链（树）。只有少数数字会同时参与到多个互质勾股数对中。这就是为什么我们可以用“删边搜索 + 树形 DP”的原因。如果环特别多，这个方法就 TLE 了。

值得注意的是，最后别忘记把答案减去 $1$，因为我们要去掉“空集”（即一根木棍都不选）的方案。

## 时间复杂度分析

1. 建图：$O(\text{maxh})$

我们巧妙的运用了利用**欧几里得公式**生成本原勾股数：

我们需要枚举 $m$ 和 $n$。因为 $m^2 - n^2 \le \text{maxh}$，所以 $m$ 的上限是 $\sqrt{\text{maxh}} \approx 1000$。

事实上，建图的总复杂度远小于 $10^6$，甚至比读入数据还要快。

2. 计算贡献：$O(V + 2^k \cdot V)$

这是处理连通块的部分，复杂度取决于“非树边”的数量 $k$：

* 找连通块与找环：每个点和每条边只会被 DFS 遍历一次，复杂度 $O(V + E)$。其中 $V$ 为不同长度的木棍数量，最大为 $10^6$。由于这是一个很稀疏的图，$E$ 也同样很小。
* 如果是树：直接树形 DP，复杂度 $O(\text{size of block})$，其中 $block$ 即为块的大小。
* 如果有环：进行递归处理环。如果有 $k$ 条非树边，它会运行 $2^k$ 次树形 DP。但是在勾股数图中，由于数对构造的特殊性，很少有数字能同时参与多个互质勾股数组并形成复杂的环结构。绝大多数连通块的 $k$ 很小。

## 参考代码

```cpp
#include <bits/stdc++.h>

#define ll long long

using namespace std;

const int MAX = 1e7 + 10;
const int LEN = 1e6 + 10;
const int MOD = 1e9 + 7;

int n;

int head[LEN], idx;

struct node
{
    int to, nxt;
}e[MAX];

int cnt[LEN], maxh;
int choice[LEN];
bool can[LEN], cannot[LEN];

int dep[LEN], vis[LEN], sub, times;
int dp[LEN][2];

struct edge
{
    int u, v;
}tr[MAX];

int back;
int res;

inline void add(int u, int v)
{
    e[idx].to = v;
    e[idx].nxt = head[u];
    head[u] = idx++;
}

inline int qmi(int a, int b)
{
    int res = 1;

    while (b)
    {
        if (b & 1) res = (ll)res * a % MOD;
        a = (ll)a * a % MOD;
        b >>= 1;
    }

    return res;
}

void cycle(int u, int father)
{
    dep[u] = dep[father] + 1;

    for (int i = head[u]; ~i; i = e[i].nxt)
    {
        int v = e[i].to;

        if (v == father) continue;

        if (dep[v])
        {
            if (dep[v] < dep[u]) tr[++back] = {u, v};
            continue;
        }

        cycle(v, u);
    }
}

void dfs(int u, int father)
{
    vis[u] = times;

    dp[u][1] = can[u] ? choice[u] : 0;
    dp[u][0] = cannot[u] ? 1 : 0;

    for (int i = head[u]; ~i; i = e[i].nxt)
    {
        int v = e[i].to;

        if (dep[v] != dep[u] + 1 || vis[v] == times) continue;

        dfs(v, u);

        dp[u][0] = (ll)dp[u][0] * ((ll)dp[v][0] + dp[v][1]) % MOD;
        dp[u][1] = (ll)dp[u][1] * dp[v][0] % MOD;
    }
}

void solve(int k, int root)
{
    if (k > back)
    {
        times++;
        dfs(root, 0);
        res = ((ll)res + dp[root][0] + dp[root][1]) % MOD;
        return;
    }

    int u = tr[k].u, v = tr[k].v;

    bool tmp = can[u]; can[u] = false;
    solve(k + 1, root);
    can[u] = tmp;

    if (can[u] && cannot[v])
    {
        bool tmpu = cannot[u], tmpv = can[v];
        cannot[u] = can[v] = false;
        solve(k + 1, root);
        cannot[u] = tmpu, can[v] = tmpv;
    }
}

int main()
{
    scanf("%d", &n);

    memset(head, -1, sizeof head);

    for (int i = 1; i <= n; ++i)
    {
        int h; scanf("%d", &h);
        cnt[h]++;
        maxh = max(maxh, h);
    }

    for (int i = 1; i <= maxh; ++i)
    {
        if (cnt[i])
        {
            choice[i] = (qmi(2, cnt[i]) - 1 + MOD) % MOD;
            can[i] = cannot[i] = true;
        }
    }

    for (int i = 1; i * i <= maxh; ++i)
    {
        for (int j = i + 1; j <= maxh; ++j)
        {
            ll x = (ll)j * j - (ll)i * i;
            ll y = (ll)2 * i * j;

            if (x > maxh && y > maxh) break;

            if (x <= maxh && y <= maxh && (i % 2) != (j % 2) && __gcd(i, j) == 1 && cnt[x] && cnt[y])
            {
                add(x, y); add(y, x);
            }
        }
    }

    int ans = 1;

    for (int i = 1; i <= maxh; ++i)
    {
        if (cnt[i] && !dep[i])
        {
            back = res = 0;
            cycle(i, 0);
            solve(1, i);
            ans = (ll)ans * res % MOD;
        }
    }

    printf("%lld\n", (ll)(ans - 1 + MOD) % MOD);

    return 0;
}
```

## 说明

* 在处理连通块贡献的时候，我们先进行找环的操作，再枚举**非树边**（即环上的边），进行树形 DP 的操作。如果没有**非树边**则只会进行一次树形 DP。
* 为了避免每次树形 DP 都要初始化标记数组，我们运用变量 $times$ 代表现在是第几轮，每次只需要判断标记数组是否为 $times$ 即可知道是否被标记过。

感谢大家的阅读，希望本篇文章对你解决这道题有所帮助。
