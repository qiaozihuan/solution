# 后缀自动机

## 前置知识

### $\operatorname{endpos}$ 集合

$s$ 的某一个子串都会在 $s$ 中出现 $\ge1$ 次，这个子串在 $s$ 中所有出现位置的末尾位置构成的集合，称为这个子串的 $\operatorname{endpos}$ 集合。

例如，在 $\tt abcbc$ 中，$\operatorname{endpos}(\tt bc)=\{3,5\}$。

> 性质 $1$：一个子串的 $\operatorname{endpos}$ 为它的后缀的 $\operatorname{endpos}$ 的子集。（易证）

> 性质 $2$：$\operatorname{endpos}$ 集合只有不交和包含关系。

> 证明：反证法：假设 $\operatorname{endpos}(t_1)\nsubseteqq\operatorname{endpos}(t_2),\operatorname{endpos}(t_2)\nsubseteqq\operatorname{endpos}(t_1),\operatorname{endpos}(t_1)\cap\operatorname{endpos}(t_2)=S\ne\varnothing$，那么一定存在 $t_0$ 使得 $\operatorname{endpos}(t_0)\subset S$，由 $1.1$ 知 $t_0$ 同时为 $t_1,t_2$ 的后缀，所以 $\operatorname{endpos}(t_1),\operatorname{endpos}(t_2)$ 是包含关系，矛盾。

### 等价类

所有 $\operatorname{endpos}$ 集合相同的子串属于同一个等价类。

例如，在 $\tt abcbc$ 中，$\operatorname{endpos}({\tt c})=\operatorname{endpos}({\tt bc})=\{3,5\}$，于是称子串 $\tt c$ 和子串 $\tt bc$ 为一个等价类。

> 性质 $3$：同一个等价类中的较短字串为较长子串的后缀。

> 性质 $4$：同一个等价类中的所有子串长度依次增加 $1$，它们是最长子串的长度大于等于最短子串的后缀。

> 性质 $5$：任意两个不同的等价类不交。

> 证明：每个子串恰好属于一个等价类。

## 定义

- SAM：一个字符串 $s$ 的 SAM 是一个接受 $s$ 所有后缀的最小的有限状态自动机。不同于 KMP 自动机和 AC 自动机，SAM 是一个 DAG。

- 状态：SAM 的节点被称作状态，所有状态与所有等价类一一对应，每条边是一个字符，每条路径是一个字符串。

- 初始状态：初始状态 $t_0$ 表示空串，$t_0$ 到任意一个状态的任意一条路径与 $s$ 的每一个子串一一对应。

- 终止状态：$t_0$ 到终止状态的任意一条路径都对应了 $s$ 的一个后缀。

- $\operatorname{longest},\operatorname{shortest},\operatorname{len},\operatorname{minlen}$：由定义可知状态 $p$ 表示的所有子串一一对应 $t_0\to p$ 的每一条路径。令 $p$ 表示的子串集合为 $\operatorname{sub(p)}$，其中的最长的子串为 $\operatorname{longest(p)},\operatorname{len(p)}=|\operatorname{longest(p)}|$，最短子串为 $\operatorname{shortest(p)},\operatorname{minlen(p)}=|\operatorname{shortest(p)}|$。

    > 性质 $6$：$\operatorname{sub}(p)$ 中的所有子串都是 $\operatorname{longest}(p)$ 的后缀，确切的表述：$\operatorname{sub(p)}=\{s'|s'\in\operatorname{suffix}(\operatorname{longest}(p)),\operatorname{shortest}(p)\in{\operatorname{prefix}(s')}\}$。

- $\operatorname{endpos}(p/s')$：状态 $p$ 所在等价类的 $\operatorname{endpos}$ 集合/子串 $s'$ 所在等价类的 $\operatorname{endpos}$ 集合。

- $\operatorname{link(p)}$：由等价类的性质可知它们的 $\operatorname{endpos}$ 包含关系构成一棵树（$\operatorname{link}$ 树）。$\operatorname{link}(p)$ 是最小的 $\operatorname{endpos}$ 包含状态 $p$ 的状态。

    > 性质 $7$：$\operatorname{longest}(\operatorname{link}(p))$ 是 $\operatorname{shortest}(p)$ 的最长真后缀，$\operatorname{len}(\operatorname{link}(p))+1=\operatorname{minlen}(p)$。
    
    如图，同一垂线上的字符相同：

    $$\begin{aligned}
    \operatorname{sub}(p)=\begin{cases}
    [\ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \operatorname{longest(p)}\ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ &]\\
    \ \ \ [&]\\
    \ \ \ \ \ \ [&]\\
    \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \vdots\\
    \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ [\ \ \ \ \ \ \ \ \ \ \operatorname{shortest(p)}&]\\
    \end{cases}&\\
    \operatorname{sub}(\operatorname{link(p)})\begin{cases}
    \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ [\ \ \ \ \ \ \ \ \operatorname{longset}(\operatorname{link}(p))&]\\
    \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \vdots\\
    \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ \ [\ \ \ \operatorname{shortest}(\operatorname{link(p)})&]\\
    \end{cases}&
    \end{aligned}$$

- $\operatorname{t}(p,c)$：状态 $p$ 通过字符 $c$ 转移到的状态。
    
    转移的定义：$\operatorname{sub}(\operatorname{t}(p,c))$ 是所有 $\{s'+c\mid s'\in\operatorname{sub}(p)\}$ 的并，$\operatorname{endpos}(\operatorname{t}(p,c))$ 是所有 $\{j+1\mid j\in\operatorname{endpos}(p)\}$ 的并再并上 $\{i\}$。

    > 性质 $8$：对于一个状态 $q$ 和所有能转移到它的 $p$，所有 $\operatorname{sub}(p)$ 不交，所有 $\operatorname{sub}(p)$ 都是后缀包含关系。
    
    > 证明：因为转移是不重的，故所有 $\operatorname{sub}(p)$ 不交。又因为 $\operatorname{sub}(q)$ 是 $\operatorname{longest}(q)$ 的连续后缀且是所有 $\operatorname{sub}(p)$ 的并，故所有 $\operatorname{sub}(p)$ 都是后缀包含关系。

## 结论

> 结论 $1$：对于任意状态 $q$，有 $\forall p_1\to q,p_2\to q,\operatorname{len}(p_1)\ne\operatorname{len}(p_2),\operatorname{minlen}(p_1)\ne\operatorname{minlen}(p_2)$。

> 证明：若存在 $p_1=p_2$ 都能转移到 $q$，那么由性质 $3$ 可知 $t_0\leadsto p_1\to q$ 和 $t_0\leadsto p_2\to q$ 的意义为两个长度相等的不同后缀，矛盾。$\operatorname{minlen}$ 同理。

> 结论 $2$：对于任意状态 $q$，都存在唯一的 $\operatorname{maxtrans}(q)\to q$ 使得 $\operatorname{len}(\operatorname{maxtrans}(q))+1=\operatorname{len}(q)$ 和唯一的 $\operatorname{mintrans}(q)\to q$ 使得 $\operatorname{minlen}(\operatorname{mintrans}(q))+1=\operatorname{minlen}(q)$。

> 证明：因为 $\operatorname{sub}(q)$ 是所有 $\operatorname{sub}(p)$ 并集的子集，易证存在性和最大或最小性，由结论 $1$ 可得唯一性。

> 结论 $3$：对于任意状态 $q$，所有 $p\to q$ 在 link 树上在 $\operatorname{maxtrans}(q)\to\operatorname{mintrans}(q)$ 这条深度递增的链上。

> 证明：由性质 $8$ 可知所有 $p$ 在 link 树上的一条链上。$\operatorname{maxtrans}(q)$ 的 $\operatorname{len}$ 最大，所以最深；$\operatorname{mintrans}$ 的 $\operatorname{minlen}$ 最小，所以 $\operatorname{len}$ 最小，所以最浅。

## 构造

SAM 的构造使用增量法，不断地从 $s_{[1,i-1]}$ 的 SAM 扩展为 $s_{[1,i]}$ 的 SAM。

假设现在已知 $s_{[1,i-1]}$ 的 SAM，考虑加入 $s_i=c$ 后 SAM 的变化。

1. 记 $s_{[1,i-1]}$ 在 SAM 上对应的状态为 $last$，新建状态 $cur$，令 $\operatorname{len}(cur)\gets\operatorname{len}(last)+1$。

    状态 $cur$ 代表 $s_{[1,i]}$ 的 SAM 的终止状态。增量产生了一个 $\operatorname{endpos}$ 的新元素 $i$，因此至少产生了一个新等价类。$\operatorname{len(cur)}$ 是显然的，因为 $\operatorname{longest}(last)=s_{[1,i-1]},\operatorname{longest}(cur)=s_{[1,i]}$。

1. 令变量 $p=last$，不断跳 link 树上的父亲，如果没有父亲（$p=t_0$）或状态 $\operatorname{t}(p,c)$ 已确定则停止。否则状态 $\operatorname{t}(p,c)$ 还未确定，此时可以确定状态 $\operatorname{t}(p,c)=cur$。

    由转移的定义可知，这是到状态 $cur$ 的全部转移。

1. 如果 $p=t_0$ 说明 $c$ 是一个新字符，所以 $\operatorname{link}(p)=t_0$。否则说明现在跳到了一个存在的状态 $\operatorname{t}(p,c)$，显然不能直接令 $\operatorname{t}(p,c)=cur$，否则会破坏之前构造的正确 SAM，需分类讨论，令 $q=\operatorname{t}(p,c)$：

    - 若 $\operatorname{len}(p)+1=\operatorname{len}(q)$，则令 $\operatorname{link}(cur)\gets q$。

        上面跳 $\operatorname{link}$ 时至少已经新建了一个到 $cur$ 的转移，令 $p'$ 为最晚跳到的新建了到 $cur$ 的转移的状态，那么 $\operatorname{mintrans}(cur)=p'$，所以 $\operatorname{minlen}(cur)=\operatorname{minlen}(p')+1=(\operatorname{len}(p)+1)+1=\operatorname{len}(q)+1$，即 $\operatorname{len}(q)=\operatorname{minlen}(cur)-1$。(1)

        因为 $p$ 是从 $last$ 开始跳 $\operatorname{link}$ 得到，所以 $\operatorname{longest}(p)$ 是 $s_{[1,i-1]}$ 的后缀，而 $\operatorname{longest}(q)=\operatorname{longest}(p)+c$，所以 $\operatorname{longest}(q)$ 是 $s_{[1,i]}$ 的后缀，即 $\operatorname{longest}(cur)$ 的后缀。(2)

        由 (1)(2) 可知 $\operatorname{longest}(q)$ 是 $\operatorname{shortest}(cur)$ 的最长真后缀，故 $\operatorname{link}(cur)=q$。
    
    - 若 $\operatorname{len}(p)+1<\operatorname{len}(q)$，则新建状态 $q_1$，令 $\forall c',\operatorname{t}(q_1,c')\gets\operatorname{t}(q,c'),\operatorname{link}(q_1)\gets\operatorname{link}(q),\operatorname{len}(q_1)\gets\operatorname{len}(p)+1,\operatorname{link}(q)\gets q_1$。

        由上一种情况的 (1)(2) 可知此时 $\operatorname{sub}(q)$ 只有长度为 $\operatorname{len}(p)+1$ 的子串及其后缀的才能转移到 $cur$，将这些子串作为一个新状态 $q_1$ 从 $q$ 分裂出去。

        那么显然有 $\operatorname{len}(q_1)=\operatorname{len}(p)+1,\operatorname{minlen}(q)=\operatorname{len}(q_1)+1$。

        由于 $p$ 以及 $p$ 在 $\operatorname{link}$ 树上的状态 $p_1$ 向 $q$ 的转移都是长度 $\le\operatorname{len}(p)+1$ 的串，所以它们的转移都要移到 $q_1$ 上。

        至于原 $q$ 向其他状态的转移则不受影响，复制一遍给 $q_1$ 即可。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, idt = 1, last = 1, ft[2000005], sz[2000005], len[2000005], t[2000005][26];
void extend(int c) {
    int p = last, cur = ++idt;
    len[cur] = len[p] + 1, last = cur, sz[cur] = 1;
    while (!t[p][c])
        t[p][c] = cur, p = ft[p];
    if (!p)
        return ft[cur] = 1, void();
    int q = t[p][c];
    if (len[p] + 1 == len[q])
        return ft[cur] = q, void();
    int q1 = ++idt;
    len[q1] = len[p] + 1, ft[q1] = ft[q], ft[q] = ft[cur] = q1;
    while (t[p][c] == q)
        t[p][c] = q1, p = ft[p];
    memcpy(t[q1], t[q], sizeof t[q1]);
}
vector<int> e[2000005];
void add(int x, int y) {
    e[x].push_back(y);
}
long long dfs(int x) {
    long long ret = 0;
    for (auto y : e[x]) {
        ret = max(ret, dfs(y));
        sz[x] += sz[y];
        if (sz[y] > 1)
            ret = max(ret, 1ll * sz[y] * len[y]);
    }
    return ret;
}
int main() {
    string s;
    cin >> s, s = ' ' + s, n = s.size() - 1;
    for (int i = 1; i <= n; i++)
        extend(s[i] - 'a');
    for (int i = 2; i <= idt; i++)
        add(ft[i], i);
    cout << dfs(1);
    return 0;
}
```
