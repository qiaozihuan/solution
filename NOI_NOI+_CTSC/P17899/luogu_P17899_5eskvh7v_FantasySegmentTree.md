糊了一个思路。

考虑 $\varphi(p_ip_j)=\varphi(p_i)\varphi(p_j)\dfrac{\gcd(p_i,p_j)}{\varphi(\gcd(p_i,p_j))}$，可以枚举 $\gcd$，设 $t=\gcd(p_i,p_j)$，由于 $\dfrac{t}{\varphi(t)}<\dfrac{tk}{\varphi(tk)}$，因此 $\gcd$ 大的一定会覆盖 $\gcd$ 小的，没有影响。

对于某一对 $(p_i,p_j)$，其覆盖的范围就是 $l \leq i, r \geq j$ 的位置。可以把询问离线下来，按照右端点进行排序，将每个 $\gcd$ 的倍数按照位置排序，扫到一个 $r$ 的时候将右端点 $r$ 的信息加进去。考虑哪些 $(p_i,p_j)$ 是不优的。显然对于 $i<j$ 且 $\varphi(p_i)<\varphi(p_j)$ 的对是不优的，因为这样 $i$ 一定能够被 $j$ 替代，这个可以使用单调栈进行维护。扫到 $j$ 的时候把前面满足条件的 $i$ 删除，并对 $[1,i]$ 的 $l$ 区间进行 checkmax，值为 $\varphi(p_i)\varphi(p_j)\dfrac{g}{\varphi(g)}$。checkmax 使用线段树维护即可。这样是 $O(n \log^2 n)$ 的。时间限制开这么大应该能过。
