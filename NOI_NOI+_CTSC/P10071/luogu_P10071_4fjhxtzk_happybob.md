我们声称如果 $\forall i, 2 \mid cnt_i$，则答案为 $\lfloor \dfrac{\sum cnt_i}{3}\rfloor$。显然答案不超过其，而我们只需要每次任选三种长度并构造 $(a,b,b)$ 和 $(a,c,c)$，必定能达到这个值。

对于原问题，存在若干 $2 \nmid cnt_i$，此时将其单独拉出来。然后每个位置还有 $\lfloor \dfrac{cnt_i}{2} \rfloor$ 个两根棍子，其可以和之前的所有 $2 \nmid cnt_i$ 的做一个二分图最大匹配状物。这个最大匹配形态很好，因为 $i$ 的出边范围是 $[1,2i-1]$，所以直接线段树维护 Hall 定理即可。复杂度 $O(n\log n)$。
