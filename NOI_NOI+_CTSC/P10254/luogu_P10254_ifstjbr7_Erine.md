太难了。拼尽全力无法战胜。

拆式子。

$$\sum_i ia_i=\sum_i a_i(1+\sum_{j<i}[a_j<a_i]+\sum_{j<i}[a_j>a_i])=\dfrac12n(n+1)+\sum_i a_i\sum_{j<i} [a_j<a_i]+\sum_i a_i\sum_{j<i} [a_j>a_i]$$

算所有逆序对数为 $k$ 的排列的 $\sum_i a_i\sum_{j<i} [a_j<a_i]$：

$f_{i,j}$ 表示 $1\sim i$ 插入完毕，有 $j$ 个逆序对，这个式子的值。有

$$f_{i,j}=\sum_{k=1}^i (k-1)i \times cnt_{i-1,j-(i-k)}+f_{i-1,j-(i-k)}$$

$cnt_{i,j}$ 表示长度为 $i$ 的排列有多少逆序对数为 $j$ 的，可以 dp 出来。

$g_{i,j}$ 同理。前缀和优化一下做完了，三次方。
