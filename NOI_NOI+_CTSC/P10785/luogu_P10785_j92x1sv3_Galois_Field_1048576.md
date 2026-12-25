> 设基本集合为 $\{0, \dots, m-1\}$ 的三元子集。
> 设 $\alpha, \beta$ 是由基本集合构成的序列，若存在 $\pi \in S_m$ 使得 $\alpha_i = \pi(\beta_i)$，则记 $\alpha \sim \beta$。（$\pi(\beta_i) = \{\pi(s) : s \in \beta_i\}$）
> 现在给定序列 $\alpha, \beta$，求是否有 $(\alpha_l, \alpha_{l+1}, \dots, \alpha_{r-1}) \sim (\beta_l, \beta_{l+1}, \dots, \beta_{r-1})$。

$n \le 2 \times 10^5$, $m \le 6 \times 10^5$, $q \le 10^6$。

令 $S_x = \{i \mid x \in \alpha_i\}$，$T_x = \{i \mid x \in \beta_i\}$，而 $S^I_x, T^I_x$ 是 $\alpha_I, \beta_I$ 的类似集合。

**重要性质.** $\alpha \sim \beta \iff \bigsqcup_x \{S_x\} = \bigsqcup_x \{T_x\}$。

（证明：取得 $\alpha_i = \pi(\beta_i)$，则 $S_x = T_{\pi(x)}$，由 $\pi$ 是排列立得；反过来，对于 $S_x = T_y$，令在 $\pi$ 中 $y \mapsto x$，得到一个排列 $\pi$，可以验证它满足条件。）

设 $\Theta[l, r)$ 为 $[l, r)$ 是否满足条件。显然有 $S \subseteq T \wedge \Theta T \implies \Theta S$（决策单调性）。

因此考虑双指针。注意到若已知 $\Theta[l, r)$，即我们已知
$$
\bigsqcup_x \{S^{[l, r)}_x\} = \bigsqcup_x \{T^{[l, r)}_x\},
$$
则
$$
\Theta[l, r] \iff \bigsqcup_{x} \{S^{[l, r]}_x\} = \bigsqcup_{x} \{T^{[l, r]}_x\}
$$
注意到 $S^{[l, r]}_x$ 和 $S^{[l, r)}_x$ 的唯一区别就是 $x \in \alpha_r$ 处，所以只需在多重集中删除/加入一个集合，判断是否相等。

利用哈希：设 $H(S)$ 是 $S$ 的哈希值，对于多重集 $M$，考虑 $M$ 的哈希值为
$$
\sum_{S \in M} H(S).
$$
则增删一个集合的操作是显然的。

实现可知时间复杂度 $\mathrm{O}(n + m + q)$，依赖随机性。

*据传言，exSAM 可以得到确定性做法。*
