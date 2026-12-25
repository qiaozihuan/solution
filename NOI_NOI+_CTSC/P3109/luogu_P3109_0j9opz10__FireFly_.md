# P3109 [USACO14OPEN] Code Breaking G 题解

因为我自己太傻了，看题解看了半天才看懂，所以我写了这个来尽可能把我理解了的部分展开讲，核心做法和 [另一篇题解](https://www.luogu.com.cn/article/vfvdm8gk) 是差不太多的，足够聪明的可以直接去看，我这太长了。

总而言之，这篇文章会尽可能以代数推导为主，长是长了点，但是会容易理解一些，可以搭配其他题解食用。

## 题意

有一棵 $N\ (1 \leq N \leq 2\times 10^4)$ 个节点的有根树，每个节点可以填 $0\sim9$。

有 $M\ (1 \leq M \leq 5\times 10^4)$ 个限制，限制了从 $X$ 开始往祖先跳的包含 $X$ 的 $5$ 个节点（保证 $X$ 上面一定存在这样一条路径，即 $X$ 向上连同 $X$ 自己至少还有 $5$ 个节点），不可以填 $\texttt{ABCDE}$。

根节点为 $0$，答案对 $1234567$ 取模。

请你求出，根据这 $M$ 个限制，共有多少种给这棵树全部填上数的方案是非法的（即至少违反一条限制）。

## 大致做法

**约定"$u$ 的取值限制为 $W$"指从 $u$ 向上的数个节点（包括 $u$）的取值串被强制为 $W$。  
定义 $\operatorname{Tail}(W)$ 表示 $W$ 去掉第一个字符得到的字符串，若 $W$ 为空串仍返回空串。  
记 $A\preceq B$ 表示 $A$ 是 $B$ 的前缀（$A=B$ 也算）。  
违反某个限制即是强制某些节点的取值限制为某个串。  
约定 $g_{u,k,W}$ 在 $k>\lvert M_u \rvert$ 时取 $0$。**

最直接的做法是容斥：记所有限制组成的集合为 $R$，取其中一个子集 $S$，要求 $S$ 内部限制不冲突。  
记一个限制集合 $S$ 在 $u$ 的子树中所不涉及的节点（即可以自由决定取值的节点）个数为 $\operatorname{Free}_u(S)$。  
钦定违反 $S$ 中的限制，得到的合法方案数就是：

$$
\sum_{\substack{S \subseteq R \\ S \text{ 内部不冲突}}} (-1)^{\lvert S \rvert}10^{\operatorname{Free}_0(S)}
$$

其中 $S=\emptyset$ 一项就是 $10^N$；题目所求的非法方案数是 $10^N$ 减去它。  
复杂度为 $\mathcal{O}(2^m m)$。

然后想想能不能树形 DP 优化一下，拆分出子问题，定义 $f_{u,W}$ 表示只考虑在 $u$ 子树中的限制（即 $x$ 在 $u$ 子树中的限制），违反一部分限制使得 $u$ 的取值被限制为 $W$ 的容斥和（每一项带 $(-1)^{\lvert S \rvert}$ 的系数，可以为负）。注意这个 $W$ 不是枚举的，枚举的是违反的限制集，也就是说每个节点都有不同的状态空间，只考虑可能在这个节点上组合出的限制，所以实际上所有节点的可能的 $W$ 的数量和会相当小。

再定义一点东西，用 $M_u$ 表示所有起点 $x$ 在 $u$ 子树中的限制组成的集合；$I_{u,W}$ 表示所有满足以下条件的 $S$ 组成的集合：$S \subseteq M_u$，$S$ 内部不冲突，且强制 $u$ 的取值限制为 $W$。依旧容斥：

$$
f_{u,W}=\sum_{S \in I_{u,W}} (-1)^{\lvert S \rvert}10^{\operatorname{Free}_u(S)} 
$$

显然这个东西相当不好求，系数一会 $1$ 一会 $-1$，也不是个传统计数，很麻烦。  
所以再定义一个 $g_{u,k,W}$ 表示只考虑在 $u$ 子树中的限制，违反恰好 $k$ 个限制使得 $u$ 的取值被限制为 $W$ 的方案数，记 $c_u$ 为起点恰为 $u$ 的限制个数，不难看出：

$$
\begin{gathered}
f_{u,W}=\sum_{k=0}^{\lvert M_u \rvert} (-1)^kg_{u,k,W}\\
\lvert M_u \rvert =c_u+\sum_{v \in \operatorname{son}(u)} \lvert M_v \rvert
\end{gathered}
$$

这个 $g$ 就是个很普通的计数，考虑对 $u$ 逐个合并其儿子 $v$ 的答案：

$$
g_{u,k,W} \gets \sum_{\operatorname{Tail}(w_1)\preceq W} \ \sum_{i=0}^k g_{u,k-i,W} \times g_{v,i,w_1}+\sum_{\substack{w_2,W_0 \\ w_2\preceq W\\ \operatorname{Tail}(W_0)=W}} \ \sum_{i=0}^k g_{u,k-i,w_2} \times g_{v,i,W_0}
$$

这里考虑两种情况：一是 $u$ 的取值限制已经为 $W$，然后把 $v$ 侧的状态 $w_1$ 并进来；二是 $u$ 被 $v$ 侧的状态 $W_0$ 限制为 $W$，然后把 $u$ 已有的限制并进来。

但是注意有一个前提：必须存在一个非 $0$ 的 $g_{v,i,w}$ 满足 $\operatorname{Tail}(w)=W$，否则意味着没有任何一个 $v$ 能够使 $u$ 的取值限制为 $W$，则显然 $g_{u,k,W}=0$。

这里有一个**重复计算的风险**，当表达式中 $W=\operatorname{Tail}(w_1)=w_2=\operatorname{Tail}(W_0)$ 时会多算，得减回来。  
即在此基础上再减去：

$$
\sum_{\operatorname{Tail}(w) = W } \ \sum_{i=0}^k g_{u,k-i,W} \times g_{v,i,w}
$$

另有一个特例：$W$ 是一个空串，此时相当于 $u$ 本身不受限，在此基础上（所有儿子合并之后）还要再 $\times 10$。

那么尝试带入上面那一大段：

$$
\begin{gathered}
\lvert M_u \rvert \gets \lvert M_u \rvert+\lvert M_v \rvert\\
f_{u,W} \gets  \sum_{k=0}^{\lvert M_u \rvert} (-1)^k \sum_{\operatorname{Tail}(w)\preceq W} \ \sum_{i=0}^k g_{u,k-i,W} \times g_{v,i,w}+\sum_{\substack{w,W_0 \\ w\preceq W\\ \operatorname{Tail}(W_0)=W}} \ \sum_{i=0}^k g_{u,k-i,w} \times g_{v,i,W_0}-\sum_{\operatorname{Tail}(w) = W } \ \sum_{i=0}^k g_{u,k-i,W} \times g_{v,i,w}
\end{gathered}
$$

下文中及上文转移第二行出现的 $\lvert M_u \rvert$ 默认是合并 $v$ 后的 $\lvert M_u \rvert$。（$\lvert M_u \rvert$ 初值为 $c_u$）

下面只推左边 $g_{u,k-i,W} \times g_{v,i,w}$ 这一项，另两项的化简过程完全相同（第三项只多一个负号）。也就是说先算：

$$
f_{u,W} \gets  \sum_{k=0}^{\lvert M_u \rvert} (-1)^k \sum_{\operatorname{Tail}(w)\preceq W} \ \sum_{i=0}^k g_{u,k-i,W} \times g_{v,i,w}
$$

我们希望能凑出与 $f$ 形式相近的式子来加速更新，于是把多重求和里的变量往前提一个，也就是**先枚举 $k-i$ 再找与之对应的 $k$ 和 $i$**：记 $a=k-i$，且保证 $a,i,k \ge 0$ 且 $\lvert M_u \rvert \ge a,i,k$，可以算出各变量的取值范围：

$$
\begin{gathered}
k=a+i\\
k \le \lvert M_u \rvert \implies i \le \lvert M_u \rvert - a
\end{gathered}
$$

带进去：

$$
f_{u,W} \gets \sum_{\operatorname{Tail}(w)\preceq W} \  \sum_{a=0}^{\lvert M_u \rvert}  \sum_{i=0}^{\lvert M_u \rvert -a}  (-1)^{a+i} g_{u,a,W} \times g_{v,i,w}\\
$$

于是 $g_{u,a,W}$ 与 $i$ 无关，把它提前：

$$
f_{u,W} \gets \sum_{\operatorname{Tail}(w)\preceq W} \  \sum_{a=0}^{\lvert M_u \rvert}  g_{u,a,W} \times \sum_{i=0}^{\lvert M_u \rvert -a}  (-1)^{a+i}  \times g_{v,i,w}\\
$$

显然 $(-1)^{a+i}$ 也是可以拆的：

$$
f_{u,W} \gets \sum_{\operatorname{Tail}(w)\preceq W} \  \sum_{a=0}^{\lvert M_u \rvert} (-1)^a \times g_{u,a,W} \times  \sum_{i=0}^{\lvert M_u \rvert -a}  (-1)^{i}  \times g_{v,i,w}\\
$$

记 $A$ 为合并前的 $\lvert M_u \rvert$（即合并后的 $\lvert M_u \rvert-\lvert M_v \rvert$）  
当 $a > A$ 时，不难看出 $g_{u,a,W}=0$（合并前 $g_u$ 的下标最大只到 $A$），此时可以忽略这部分产生的影响。  
当 $a \le A$ 时，$\lvert M_u \rvert - a \ge \lvert M_u \rvert - A=\lvert M_v \rvert$，此时右边一项求和的上界至少是 $\lvert M_v \rvert$，且 $i > \lvert M_v \rvert$ 的部分会自己乘成 $0$。

于是就可以看出，**可以把右边的求和上界放心地换成 $\lvert M_v \rvert$**：

$$
f_{u,W} \gets \sum_{\operatorname{Tail}(w)\preceq W} \  \sum_{a=0}^{\lvert M_u \rvert} (-1)^a \times g_{u,a,W} \times  \sum_{i=0}^{\lvert M_v \rvert}  (-1)^{i}  \times g_{v,i,w}\\
$$

整理后即得：

$$
f_{u,W} \gets \sum_{\operatorname{Tail}(w)\preceq W} \ f_{u,W} \times  f_{v,w}
$$

把另外两项加进来：

$$
f_{u,W} \gets \sum_{\operatorname{Tail}(w)\preceq W} \ f_{u,W} \times  f_{v,w} +\sum_{\substack{w,W_0 \\ w\preceq W\\ \operatorname{Tail}(W_0)=W}} \ f_{u,w} \times  f_{v,W_0}-\sum_{\operatorname{Tail}(w) = W } f_{u,W}\times f_{v,w}
$$

不要忘了空串特例的 $\times 10$。

剩下的麻烦只有 $\operatorname{Tail}(w)\preceq W$ 这类前缀条件，以及前面那个重复项。这两件事都可以交给字典树解决：把状态串插进字典树后，前缀条件就是根到某个节点的一条路径，相同的状态会落在同一个节点上；而两条冲突的限制必然在某个祖先处被对齐到同一深度的不同分支，永远不会出现在同一条路径上，冲突的限制集于是被自动排除。

数学部分到此结束，下面的代码按同样的顺序实现。


## 代码

大致的逻辑是：在原树的每个节点上开一个字典树，更新的时候，同步遍历父子的字典树，通过前缀和与懒标记来快速处理求和。

:::info[基础声明]

```cpp
#include <iostream>
#include <vector>
#include <cstring>
#define i64 long long
using namespace std;
const int MAXN = 2e4 + 10, MAXM = 5e4 + 10;
const int mod = 1234567;

struct ModInt //这截是个带取模的整数，不是重点很好实现，可以跳过去
{
    int v;
    ModInt(i64 v = 0) : v(v % mod)
    {
        if (this->v < 0)
            this->v += mod;
    }
    ModInt operator+(const ModInt &rhs) const { return ModInt(v + rhs.v); }
    ModInt operator-(const ModInt &rhs) const { return ModInt(v - rhs.v); }
    ModInt operator*(const ModInt &rhs) const { return ModInt(1ll * v * rhs.v); }
    ModInt &operator+=(const ModInt &rhs) { return *this = *this + rhs; }
    ModInt &operator-=(const ModInt &rhs) { return *this = *this - rhs; }
    ModInt &operator*=(const ModInt &rhs) { return *this = *this * rhs; }
    friend ModInt operator+(i64 lhs, const ModInt &rhs) { return ModInt(lhs) + rhs; }
    friend ModInt operator-(i64 lhs, const ModInt &rhs) { return ModInt(lhs) - rhs; }
    friend ModInt operator*(i64 lhs, const ModInt &rhs) { return ModInt(lhs) * rhs; }
    friend ostream &operator<<(ostream &os, const ModInt &rhs) { return os << rhs.v; }
    friend istream &operator>>(istream &is, ModInt &rhs)
    {
        i64 x;
        is >> x;
        rhs = ModInt(x);
        return is;
    }
};

struct Node
{
    ModInt val, tag;
} trie[MAXN + MAXM << 4];
int idx = 0, n, m;
int root[MAXN];
int nxt[MAXN + MAXM << 4][10];
```

:::

使用了一个自动取模的 `ModInt`，写起来方便一点。  
字典树中根节点表示无限制（空串），第一层表示对 $u$ 的限制，第二层对 $u$ 父亲的限制，以此类推。  
字典树节点 `Node` 中，`val` 表示一个 $f_{u,W}$，其中 $W$ 为从当前节点连到字典树根节点得到的串，`tag` 表示一个懒乘标记，在后面用于处理求和。

:::info[辅助函数]

```cpp
int getNode() //创建一个节点
{
    trie[++idx] = {0, 1};
    return idx;
}

void init()
{
    for (int i = 0; i < n; i++)
    {
        root[i] = getNode();
        trie[root[i]].val = 1; //空节点初始值为 1，注意不要直接带空集进表达式算出来 10
                              //算出来 10 没问题，但那个是合并后的值，字典树上其他节点合并时还要依赖根节点的值
    }
}

void insert(int x, string path)
{
    int u = root[x];
    for (int i = 0; i < 5; i++)
    {
        if (!nxt[u][path[i] - '0'])
            nxt[u][path[i] - '0'] = getNode();
        u = nxt[u][path[i] - '0'];
    }
    trie[u].val = -1;
    //带入 f 的表达式可以算出来一个限制的情况下对应 -1
}

void Tag(int u, ModInt d)
{
    trie[u].val *= d;
    trie[u].tag *= d;
    //懒标记
}

void pushDown(int u)
{
    if (trie[u].tag.v == 1)
        return;
    for (int i = 0; i < 10; i++)
    {
        if (nxt[u][i])
            Tag(nxt[u][i], trie[u].tag);
    }
    trie[u].tag = 1;
    //标记下推
}
```

:::

注意空节点的初值为 $1$，显然一个空串可以和任何一个串合并，而且可以被视为一种方案（全空，即无任何限制）。

:::info[字典树更新（以及重复项处理）]  
注意这里有两个函数，会先“对齐”两棵字典树，方便更新，如果实在看不懂 `merge1` 可以试着先看 `merge2` 或者连着下一个折叠框的 `dfs` 一起看。

在 `dfs` 中，被合并的字典树会先通过 `merge2` 与其父亲的字典树“对齐”再合并。  
推导部分是没有做对齐的，对照代码时留意这一点。

对于空节点的处理类似于动态开点思想。

```cpp
int merge1(int u, int v, ModInt sumu, ModInt sumv) //把以 v 为根的字典树合并到 u
{
    if (!u && !v)
        return 0; //都是空的，不处理，直接返回空节点
    if (!u)
    {
        Tag(v, sumu); //u 在这侧为空，而 v 仍有一个子树，拼接
                      //这后面对应 f 转移中右边那项（因为再往下走所有的 f_u[W] 都是 0，左侧项无意义）
                      //所以前缀和 sumu 不会再变，右侧项所有满足条件的 w 均已被计入 sumu
                      //省时间，把 v 这侧子树全部乘以 sumu 即可。
        return v;
    }
    if (!v)
    {
        Tag(u, sumv);//同理
        return u;
    }
    pushDown(u), pushDown(v);
    ModInt su = trie[u].val + sumu, sv = trie[v].val + sumv;
    trie[u].val = trie[u].val * sumv + trie[v].val * sumu + trie[u].val * trie[v].val;
                                    //这个赋值表达式的三项分别对应前文提到过的 f 的表达式中的三项
                                    //不过由于前缀和写法区别，前两项并没有重算，倒是少了那一项
                                    //避开重算的项，单独加入可能重复的项保证只算一次
                                    //小心重复计算 trie[u].val * trie[v].val 
    for (int i = 0; i < 10; i++)
        nxt[u][i] = merge1(nxt[u][i], nxt[v][i], su, sv);
    
    return u;
}

//merge2 用于“对齐”两颗字典树，准确来说，将当前字典树中每一个节点代表的串 W 变成 Tail(W) 并插到辅助树上
//这样，辅助树的根节点表示无限制，第一层表示 u 的父亲的限制，与 u 的父亲的字典树对齐了
//调用时，u 传入辅助树根节点，v 传入字典树的第一层节点
int merge2(int u, int v)
{
    if (!u && !v) 
        return 0; //都是空的，返回空节点
    if (!u)
        return v; //u 为空节点，而 v 在这一侧仍有子树，直接拼接
    if (!v)
        return u; //同理
    pushDown(u), pushDown(v);
    trie[u].val += trie[v].val; //二者均不为空，值直接相加，对应合并 Tail(W) 相同的状态并求和
    for (int i = 0; i < 10; i++)
        nxt[u][i] = merge2(nxt[u][i], nxt[v][i]);
    return u;
}
```

:::

前面提到的**重复计算**，指的是两种情形在 $W=\operatorname{Tail}(w)$ 这个边界上会落到同一个状态；`merge1` 里把重叠项单独算了一次，因此不会重复累加。

:::info[DFS 部分]

```cpp
vector<int> G[MAXN]; //原图树结构

void dfs(int u)
{
    for (int i = 0; i < G[u].size(); i++)
    {
        dfs(G[u][i]);
        root[u] = merge1(root[u], root[G[u][i]], 0, 0); //合并答案
    }

    int tmp = 0;
    for (int i = 0; i < 10; i++)
        tmp = merge2(tmp, nxt[root[u]][i]); // 构建辅助树
        // 这里隐式完成了对于 Tail(w) 的求和（可以看到表达式中有很多个下面写着 Tail(W) 的求和）
    if (!tmp) // 记得保留一个根节点
        tmp = getNode();
    trie[tmp].val += trie[root[u]].val * 10; // 空串特例，只要放在上面递归循环的后面就行
    root[u] = tmp; //此时存储不含 u 的限制的状态（用辅助树替换原树）
}
```

:::

这里 `merge2` 传入的是辅助树根和字典树的第一层。另外处理空串特例。

:::info[主函数和答案计算]

```cpp
ModInt qpow(ModInt x, int k)
{
    ModInt ret = 1;
    while (k)
    {
        if (k & 1)
            ret *= x;
        k >>= 1;
        x *= x;
    }
    return ret;
}

int main()
{
    cin >> n >> m;
    for (int i = 1; i < n; i++)
    {
        int fa;
        cin >> fa;
        G[fa].push_back(i);
    }
    init();
    for (int i = 1; i <= m; i++)
    {
        int x;
        string s;
        cin >> x >> s;
        insert(x, s);
    }
    dfs(0);
    cout << qpow(10, n) - trie[root[0]].val << '\n';
    return 0;
}
```

:::

注意不要漏掉 `init` 和 `dfs` 的调用。

关于复杂度，设限制长度为 $L$（本题 $L=5$），每个节点有一个根节点，每个限制最多创造 $L$ 个节点（公共前缀会被复用），故物理节点数 $\mathcal{O}(n+Lm)$。  
在合并操作中，每出现一次 $u,v$ 均不为空节点时，两个节点合并，其中一个被永久丢弃，物理节点数减一。  
故复杂度不超过字符集大小乘以物理节点数，即 $\mathcal{O}(\lvert \Sigma \rvert (n+Lm))$。  
`merge2` 不新建节点，只在一侧为空时直接挂接，摊还同理。

:::success[完整代码]

```cpp
#include <iostream>
#include <vector>
#include <cstring>
#define i64 long long
using namespace std;
const int MAXN = 2e4 + 10, MAXM = 5e4 + 10;
const int mod = 1234567;

struct ModInt
{
    int v;
    ModInt(i64 v = 0) : v(v % mod)
    {
        if (this->v < 0)
            this->v += mod;
    }
    ModInt operator+(const ModInt &rhs) const { return ModInt(v + rhs.v); }
    ModInt operator-(const ModInt &rhs) const { return ModInt(v - rhs.v); }
    ModInt operator*(const ModInt &rhs) const { return ModInt(1ll * v * rhs.v); }
    ModInt &operator+=(const ModInt &rhs) { return *this = *this + rhs; }
    ModInt &operator-=(const ModInt &rhs) { return *this = *this - rhs; }
    ModInt &operator*=(const ModInt &rhs) { return *this = *this * rhs; }
    friend ModInt operator+(i64 lhs, const ModInt &rhs) { return ModInt(lhs) + rhs; }
    friend ModInt operator-(i64 lhs, const ModInt &rhs) { return ModInt(lhs) - rhs; }
    friend ModInt operator*(i64 lhs, const ModInt &rhs) { return ModInt(lhs) * rhs; }
    friend ostream &operator<<(ostream &os, const ModInt &rhs) { return os << rhs.v; }
    friend istream &operator>>(istream &is, ModInt &rhs)
    {
        i64 x;
        is >> x;
        rhs = ModInt(x);
        return is;
    }
};

struct Node
{
    ModInt val, tag;
} trie[MAXN + MAXM << 4];
int idx = 0, n, m;
int root[MAXN];
int nxt[MAXN + MAXM << 4][10];

int getNode()
{
    trie[++idx] = {0, 1};
    return idx;
}

void init()
{
    for (int i = 0; i < n; i++)
    {
        root[i] = getNode();
        trie[root[i]].val = 1;
    }
}

void insert(int x, string path)
{
    int u = root[x];
    for (int i = 0; i < 5; i++)
    {
        if (!nxt[u][path[i] - '0'])
            nxt[u][path[i] - '0'] = getNode();
        u = nxt[u][path[i] - '0'];
    }
    trie[u].val = -1;
}

void Tag(int u, ModInt d)
{
    trie[u].val *= d;
    trie[u].tag *= d;
}

void pushDown(int u)
{
    if (trie[u].tag.v == 1)
        return;
    for (int i = 0; i < 10; i++)
    {
        if (nxt[u][i])
            Tag(nxt[u][i], trie[u].tag);
    }
    trie[u].tag = 1;
}

int merge1(int u, int v, ModInt sumu, ModInt sumv)
{
    if (!u && !v)
        return 0;
    if (!u)
    {
        Tag(v, sumu);
        return v;
    }
    if (!v)
    {
        Tag(u, sumv);
        return u;
    }
    pushDown(u), pushDown(v);
    ModInt su = trie[u].val + sumu, sv = trie[v].val + sumv;
    trie[u].val = trie[u].val * sumv + trie[v].val * sumu + trie[u].val * trie[v].val;
    for (int i = 0; i < 10; i++)
        nxt[u][i] = merge1(nxt[u][i], nxt[v][i], su, sv);

    return u;
}

int merge2(int u, int v)
{
    if (!u && !v)
        return 0;
    if (!u)
        return v;
    if (!v)
        return u;
    pushDown(u), pushDown(v);
    trie[u].val += trie[v].val;
    for (int i = 0; i < 10; i++)
        nxt[u][i] = merge2(nxt[u][i], nxt[v][i]);
    return u;
}

vector<int> G[MAXN];

void dfs(int u)
{
    for (int i = 0; i < G[u].size(); i++)
    {
        dfs(G[u][i]);
        root[u] = merge1(root[u], root[G[u][i]], 0, 0);
    }

    int tmp = 0;
    for (int i = 0; i < 10; i++)
        tmp = merge2(tmp, nxt[root[u]][i]);
    if (!tmp)
        tmp = getNode();
    trie[tmp].val += trie[root[u]].val * 10;
    root[u] = tmp;
}

ModInt qpow(ModInt x, int k)
{
    ModInt ret = 1;
    while (k)
    {
        if (k & 1)
            ret *= x;
        k >>= 1;
        x *= x;
    }
    return ret;
}

int main()
{
    cin >> n >> m;
    for (int i = 1; i < n; i++)
    {
        int fa;
        cin >> fa;
        G[fa].push_back(i);
    }
    init();
    for (int i = 1; i <= m; i++)
    {
        int x;
        string s;
        cin >> x >> s;
        insert(x, s);
    }
    dfs(0);
    cout << qpow(10, n) - trie[root[0]].val << '\n';
    return 0;
}
```

:::

## AI 使用声明

本文在排版、公式与文字校对、辅助阅读原题解三个环节使用了生成式 AI（大语言模型）辅助；推导与代码均由作者独立完成并逐项核验，人类贡献不低于 AI。
