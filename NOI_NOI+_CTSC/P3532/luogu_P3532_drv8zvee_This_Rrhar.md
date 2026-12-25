**Lemma：$|a-b|=a+b-2\min(a,b)$**。

>证明：
>
>减去一个 $\min(a,b)$ 会消去一个 $a$ 或 $b$，剩下 $\max(a,b)$，所以再减去一个 $\min(a,b)$ 就变成 $|a-b|$。

用 $\Omega(n)$ 表示 $n$ 所有质因数的次数和，即：若 $\displaystyle n=\prod p_k^{t_k}$，则 $\displaystyle\Omega(n)=\sum t_k$。

考虑两个数 $\displaystyle a_i=\prod p_k^{x_k},a_j=\prod p_k^{y_k}$，显然有 $\displaystyle d(i,j)=\sum|x_k-y_k|=\sum(x_k+y_k-2\min(x_k,y_k))$。

注意到 $\displaystyle\prod p_k^{\min(x_k,y_k)}=\gcd(a_i,a_j)$，所以 $d(i,j)=\Omega(a_i)+\Omega(a_j)-2\Omega(\gcd(a_i,a_j))$。

容易在 $O(V)$ 时间内筛出所有 $\Omega(n)$，因此计算 $d(i,j)$ 是 $O(\log n)$ 的，瓶颈在求 $\gcd$。

直接枚举 $a_i$ 和 $a_j$ 是 $O(n^2\log n)$ 的，不能通过。

故考虑枚举 $a_i$ 和 $\gcd(a_i,a_j)$，此时需满足 $i\ne j,\gcd(a_i,a_j)\mid a_j$，而我们要求 $\Omega(a_j)$ 最小，考虑预处理出对于 $\forall1\le k\le V$，当 $k$ 为 $\gcd$ 时，选取哪个 $j$ 可以使 $\Omega(a_j)$ 最小。

又因为预处理的方式会使得 $a_i$ 是最优的，因此我们需要记录次小值。

按这种方式，枚举的 $\gcd$ 可能会比实际的 $\gcd$ 要小，但由于 $-2\Omega(\gcd(a_i,a_j))$ 这一项，枚举到的答案必然不优于实际答案。又因为实际的 $\gcd$ 必定能枚举到，所以这个算法是正确的。

最终的时间复杂度是 $O(n\sqrt V+V\log V)$，代码稍后再补。
