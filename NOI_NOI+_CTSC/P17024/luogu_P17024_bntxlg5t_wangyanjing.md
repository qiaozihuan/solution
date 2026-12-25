# Solution

首先，发现 $Ans_i \ge Ans_{i+1}$，因为 $Ans_{i+1}$ 的解可以包含 $Ans_i$ 的最优解，所以不会比他差。

记 $bit_t(x)$ 表示 $x$ 二进制的第 $t$ 位。

记：
$$
H_t(x) = \{i \mid  i \in [t,k],bit_i(x) = 1\} \\

L_t(x) = \sum_{i = 0}^t bit_i(x) \times 2^i
$$
然后我们考虑从高到低做，类似整体二分：`Solve(int L,int R,int pre,int t,vector<ll> cnt`。

表示：现在考虑 $[L,R]$ 的答案，满足：$L_t(pre) = 0,\forall i \in [L,R],H_{t+1}(Ans_i) = H_{t+1}(pre)$，然后
$$
cnt_S = \sum_{i = 1}^{L-1} [H_{t+1}(w_i) \subseteq H_{t+1}(pre)][L_t(w_i) = S] c_i
$$
由于 $Ans$ 单调递减的性质，所以存在一个分界点 $p$，满足：

- $\forall i \in [L,p-1] ,bit_t(Ans_i) = 1$。
- $\forall i \in [p,R],bit_t(Ans_i) = 0$。

然后我们考虑如何求出这个 $p$。

我们先分析一下 $bit_t(Ans_i) = 0$ 应该满足什么条件？

首先由于 $H_{t+1}(w_i) \subseteq H_{t+1}(pre),bit_t(w_i) = bit_t(pre) = 0$，所以 $H_t(w_i) \subseteq H_t(pre)$。

然后考虑所有的 $[1,p]$ 中满足这个条件的 $i$，他们就是能选出来且符合条件的最大子集。 

所以至少这个最大子集的花费和要 $\ge C$，因为 $\forall c_i \ge 0$。
$$
\sum_{i = 1}^p [H_t(w_i) \subseteq H_t(pre)]  c_i \ge C
$$
然后，把这个东西拆成 $[1,L-1],[L,p]$ 两部分就是：
$$
\left( \sum_{S = 0}^{2^t - 1} cnt_S \right) + \left( \sum_{i = L}^p [H_t(w_i) \subseteq H_t(pre)] c_i \right)
$$
这样我们就在 $O(2^t+R-L)$ 的时间内找出了 $p$。

然后我们考虑递归求解。

- 对于 $[L,p-1]$：

	$bit_t(Ans_i) = 1$。

	考虑求出 $cntL$，这个也很简单，只需：
	$$
	cntL_S = cnt_S + cnt_{S + 2^t}
	$$
	然后我们递归 `Solve(L,p-1,pre|(1<<t),t-1,cntL)`。

- 对于 $[p,R]$：

	$bit_t(Ans_i) = 0$。

	考虑求出 $cntR$，只需：

	先令 $cntR_S = cnt_S$，然后：

	对于 $[L,p-1]$ 中的一个 $i$，若满足 $H_t(w_i) \subseteq H_t(pre)$ 则：

	记 $x = L_{t-1}(w_i) = L_t(w_i)$， $cntR_x \leftarrow cntR_x + c_i$。

然后若 $t = -1$，则求解完毕，然后令 $\forall i \in [L,R],Ans_i \leftarrow pre$。

## 时间复杂度

显然同一层的 $\sum R-L+1 = O(n)$，因为这些区间不交。

然后记 $f_i$ 表示 $t = k - i$ 时的区间个数，有：

$$
f_0 = 1,f_i \le 2f_{i-1}
$$

这是因为上一层的每个区间，最多分成两个不交的区间，所以区间数量最多 $\times 2$。

所以：$f_i \le 2^i$，然后考虑在第 $t = k-i$ 时，每个区间扫值域是 $O(2^{k-i})$，所以：

每个 $t = k-i$，在值域的总时间就是 $O(f_i 2^{k-i}) = O(2^k)$。

所以做一个 $t$ 的时间就是 $O(n+2^k)$。

所以，总共 $k$ 个 $t$，总时间为：$O(k(n+2^k))$。

## 正确性说明

假设对于某个 $Ans_i$，存在一个 $x < Ans_i$ 的解 $x$。

取最大的 $t$ 使得 $H_{t+1}(Ans_i) = H_{t+1}(x),bit_t (x) < bit_t(Ans_i)$。

首先 $bit_t(x) = 0,bit_t(Ans_i) = 1$。

那么，在 $t$ 那一层的处理中，$Ans_i$ 应该被分给 $bit_{t}(Ans_i) = 0$ 那一层。

但是根据算法的结果，$Ans_i$ 达不到最大子集的 $c$ 和 $\ge C$ 的条件，矛盾。
