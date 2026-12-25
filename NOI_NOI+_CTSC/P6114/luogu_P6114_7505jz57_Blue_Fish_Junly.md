一篇有关 Lyndon 分解的详尽图解。

令 $\preceq$ 和 $\prec$ 表示字典序定义下的“不大于”和“小于”，$\overline{ab}$ 表示拼接字符串 $a$ 和 $b$ 所得结果。

本文中字符串均为 1-indexed，$s_{l \sim r}$ 表示字符串 $s$ 中下标 $[l,r]$ 的字符顺序排列所组成的子串。

#

### Lyndon 词

定义字符串 $s$ 是 Lyndon Word，当且仅当 $s$ 是其所有后缀中最小的字符串。

:::info[例子]

例如下图中所给的字符串，通过拆出它的每一个后缀，容易得到它是一个 Lyndon Word。

![](https://cdn.luogu.com.cn/upload/image_hosting/8x2pztpr.png)

:::

**引理 1**：对于任意 Lyndon Word $t$，对于任意字符串 $s \prec t$，均有 $\overline{st} \prec t$。

:::info[证明]
考虑分类讨论。

- 若 $s$ 不是 $t$ 的后缀：

![](https://cdn.luogu.com.cn/upload/image_hosting/i8cevj2m.png)

根据字典序的定义，在字符串 $s$ 内一定存在一位 $i$，使得 $s_i \prec t_i$，而 $s_{1 \sim i-1} = t_{1 \sim i-1}$。

因此，这一位同样满足 $\overline{st}_i \prec t_i$，且 $\overline{st}_{1 \sim i-1} = t_{1 \sim i-1}$。

此时命题成立。

- 若 $s$ 是 $t$ 的后缀：

![](https://cdn.luogu.com.cn/upload/image_hosting/gnmiief6.png)

此时我们可以设 $t=\overline{su}$，即比较 $\overline{ssu}$ 和 $\overline{su}$。

双方同时去掉 $s$，即证 $t = \overline{su} \prec u$。

由 Lyndon Word 的定义有 $t$ 的字典序小于 $t$ 的任意后缀，根据假设，$u$ 是 $t$ 的后缀。

综上，原命题成立。
:::

**引理 2**：对于任意 Lyndon Word $s$ 和 $t$，若 $s \prec t$，则 $\overline{st}$ 也是 Lyndon Word。

:::info[证明]
仍然是分类讨论。

仅需证明 $\overline{st}$ 的所有真后缀 $u$ 均满足 $\overline{st} \prec u$。

- 若 $u$ 是 $t$ 的后缀：

![](https://cdn.luogu.com.cn/upload/image_hosting/adfb06fn.png)

根据 Lyndon Word 的定义有 $t \preceq u$；根据引理 1，有 $\overline{st} \prec t$。

由字典序的传递性有 $\overline{st} \prec u$，此时命题成立。

- 若 $u$ 不是 $t$ 的后缀：

![](https://cdn.luogu.com.cn/upload/image_hosting/0bnfpxrw.png)

此时仅需对比 $u$ 在 $s$ 的部分与 $s$ 的字典序的大小关系即可。

显然有 $s \prec u$，因此即有 $\overline{st} \prec u$。

综上，命题成立。

:::

**引理 3**：取任意 Lyndon Word 的一个前缀 $s_{1 \sim n}$，将 $s_n$ 换为比其更大的字符后，$s$ 是 Lyndon Word。

:::info[证明]
因为 $s$ 是 Lyndon Word 的前缀，所以必定存在 $t$ 使得 $\overline{st}$ 为 Lyndon Word。

因之必有：对于任意 $i \in [2,n]$ 均有 $\overline{s_{1 \sim n}t} \prec \overline{s_{i \sim n}t}$。

不妨设 $s$ 变换后得到 $s'$，所证即为任意 $i$ 满足 $s' \prec s'_{i \sim n}$。

为了比对 $s'$ 和 $s'_{i \sim n}$ 的字典序，我们考虑 $\overline{s_{1 \sim n}t}$ 和 $\overline{s_{i \sim n}t}$ 的字典序比对过程。

不妨设 $\overline{s_{i \sim n}t}$ 比起 $\overline{s_{1 \sim n}t}$，其第一个字符不一样的位置是 $p$，则有下面两种情况：

- 若 $p \le n$：

![](https://cdn.luogu.com.cn/upload/image_hosting/tyfapn0b.png)

此时根据字典序的定义，因为 $s'$ 与 $s$ 在前段一致，在较前的位置两个字符串就已经“分出胜负”，因此无需考虑 $t$，直接有结论 $s' \prec s'_{i \sim n}$。

- 若 $p>n$：

![](https://cdn.luogu.com.cn/upload/image_hosting/udoo84ms.png)

此时显然 $s_{1 \sim p-i+1} = s_{i \sim p}$，于是截取前段有 $s'_{1 \sim n-i} = s'_{i \sim n-1}$。

同时根据题目，$s'_{n-i+1}=s_{n-i+1}=s_{n} \prec s'_{n}$，与 $s'_{1 \sim n-i} = s'_{i \sim n-1}$ 联立可得 $s' \prec s'_{i \sim n}$。

故命题成立。

:::

### 朴素分解法

**引理 4**：任意非空字符串都可以被唯一地分割成若干字典序不升的 Lyndon Word。

:::info[证明]
套路地，考虑先证存在性再证唯一性。

- 存在性证明

由引理 1 得 Lyndon 串在左小于右时可并。

容易想到下面这种构造方法：最开始每个串都自成一个 Lyndon Word；每次都合并相邻且满足 $s_{\rm{left}} \prec s_{\rm{right}}$ 的一对串，直到不能再合并为止。

因为合并次数有限且最后所得长串字典序一定不升（否则还能继续合并），故方案合法。

![](https://cdn.luogu.com.cn/upload/image_hosting/3elgzblz.png)

- 唯一性证明

反证法。假设不唯一，则必然存在两种划分方案。

注意到若两种方案不同，则两种方案内必将存在不同的两段，使得它们的左端点重合，而一边的右端点大于另外一边。我们不妨设其中较长的那段为 $a$，较短的那段为 $b$；$a$ 的右端点落在另一种划分方案中的 $c$ 串，从 $c$ 串的左端点到 $a$ 的右端点中字符所构成的串为 $c'$，如下图所示。

![](https://cdn.luogu.com.cn/upload/image_hosting/fkcf3arl.png)

于是有下面的字典序大小关系：

- 根据 Lyndon 串的定义，$a$ 的后缀字典序必定严格大于 $a$，即 $a \prec c'$。
- 显然一个字符串的字典序一定不小于其后缀，即 $c' \preceq c$。
- 由定义，所分割出的串的字典序必定不升，即 $c \preceq b$。
- 显然一个字符串的字典序一定大于其真后缀，即 $b \prec a$。

故此我们推出了 $a \prec a$，显然矛盾。

因此存在唯一的构造方式，定理成立。

:::

我们称引理中的分割方式为“Lyndon 分解”。

由于分解方法唯一，显然有下列朴素的贪心做法：

- 设 $1$ 为起点。
- 从以起点为左端点，串尾为右端点的串的前缀内试着寻找最长的 Lyndon 前缀。
- 将最长的 Lyndon 串加入方案，并将下一个未在串内的下标设为起点。

如果直接枚举左端点、右端点，且枚举后缀并比对后缀中的元素，时间复杂度是 $\mathcal{O}(n^4)$。

考虑优化判定的复杂度，下面列出一种方法。

注意到一个串是 Lyndon Word，当且仅当其最小表示法等于自身且该串是非周期串。

使用 Z 函数计算，判定时间复杂度降至 $\mathcal{O}(n)$，总时间复杂度 $\mathcal{O}(n^3)$。

该算法还能继续优化，感兴趣的读者可以自行研究，这里不再赘述。

### Duval 算法

Duval 算法可在 $\mathcal{O}(n)$ 内求解唯一的分解方案。

该算法旨在维护一段以 Lyndon Word 为循环节的循环不变式。其左端点为 $i$，右端点为 $k$。

换句话说，设循环节为 $w$，则所维护区间 $s_{i \sim k} = \overline{www \dots ww'}$，其中 $w'$ 表示 $w$ 的前缀。

:::info[例子]
如下图所示，$\tt{ab}$ 是一个循环节且为 Lyndon Word，三个 $\tt{ab}$ 均有可能成为独立的最终段。

公式化地说就是 $w=w'=\tt{ab}$。

![](https://cdn.luogu.com.cn/upload/image_hosting/9f0v8xtj.png)
:::

为了便于匹配，还需引入指针 $j$，初始令 $j \gets i$，$k \gets i+1$。

$j$ 的感性定义是：如果要在 $w'$ 末尾加入一个元素，则其需要与 $s_j$ 比较大小。

为了方便理解算法流程，下面将讲述三种移动指针的方法：

:::info[合并]

若遇到 $s_j \prec s_k$（下图），则意味着当前的循环不变式被打破。

但同时，根据引理 3 我们得知：正是因为 $w'$ 是 Lyndon Word 的前缀，所以 $w'$ 末尾加上一个更大的字符（等价于替换 $w$ 的前缀的最后一个字符）就一定会形成新的 Lyndon Word。

根据引理 2，因为 $w$ 肯定比 $\overline{w's_k}$ 小，所以可以从后面一段一段合并，最终整个区间变成一个大的 Lyndon Word。新的循环节就是整个大串 $s_{i \sim k}$，仅出现一次，且比对指针 $j$ 又变回了 $i$。

因此在这种情况下，我们将 $k$ 向右移动一格，$j$ 移回 $i$。

![](https://cdn.luogu.com.cn/upload/image_hosting/jtktu0r2.png)

:::

:::info[归入]
若遇到 $s_j = s_k$，则 $s_k$ 能够融入循环节的前缀，也就是使其加入 $w'$ 即可。

因此在这种情况下，我们将 $j$ 和 $k$ 都向右移动一格。

![](https://cdn.luogu.com.cn/upload/image_hosting/qo0str61.png)
:::

:::info[成段]
若遇到 $s_k \prec s_j$，则 $w'$ 不是一个合法的前缀，其后部没有大字符加持，字典序必小于 $w$。

此时，直接批量取出 $s_{i \sim j}$ 成段，每一个循环节都自成一段即可。

因此在这种情况下，我们将 $i$ 多次向右移动 $|w|$ 格，直到进入 $j$ 后方的部分。

要从 $w'$ 开始重新分段，故此时让 $j \gets i$，$k \gets i+1$ 重设即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/ujiaq2ml.png)
:::

至此，问题解决。

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
string s;
int i=1,ans;
int main(){
    cin>>s; s="#"+s;
    while(i<s.size()){
        int j=i, k=i+1;
        while(k<s.size() and s[j]<=s[k]) j=(s[j]<s[k])?i:(j+1), ++k;
        while(i<=j) ans^=(i+k-j-1), i+=k-j;
    }
    cout<<ans;
    return 0;
}
```
