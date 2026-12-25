超级暴力：

将甜团子视为 $1$，辣团子视为 $-1$，如果吃下一个甜团子后 $sum\ge k$，应该将答案 $+1$，$sum\Leftarrow sum-k$，如果吃下一个辣团子后 $sum\lt 0$，应该将 $sum\Leftarrow 0$。

$6pts$ 暴力：

对于一个 $a_i$，将甜团子视为 $a_i$，辣团子视为 $-a_i$，如果吃下一段甜团子后 $sum\ge k$，应该将答案 $+\left \lfloor \frac{sum}{k} \right \rfloor$，$sum\Leftarrow sum\bmod k$，如果吃下一段辣团子后 $sum\le 0$，应该将 $sum\Leftarrow 0$。

多次询问的话，注意到每次询问区间会被 $sum\Leftarrow 0$ 分成若干段，于是就有一个想法去维护这些段，计算每一段对答案的贡献，我们从区间左端点一段一段的跳，最终到达右端点（不满足一段直接计算），那显然这一段可以视为倍增的一步，我们直接倍增跳就拥有 $O(\log n)$ 的优秀时间复杂度处理一次询问。

考虑如何预处理倍增数组。

发现对于一个 $i$ 来说，以 $i$ 为起点的一步的结尾 $j$ 一定是辣团子，下一步从 $j+1$ 开始。这个 $j$ 满足怎样的性质呢？显然 $sum_{j-1}\le a_j$，而在之前，不存在一个 $k$ 为辣团子且满足 $sum_{k-1}\le a_k$，换言之，对于之前的任意的 $k$ 为辣团子一定满足 $sum_{k-1}\gt a_k$，减去这个 $a_k$ 不会影响 $k-1$ 处的贡献计算，也就是我们先减 $a_k$ 再计算 $k-1$ 处的贡献和先计算 $k-1$ 处的贡献再减 $a_k$ 没有区别，那么就可以直接前缀和计算，$j$ 满足的性质可以被量化为第一个满足 $(pre_{j-1}-pre_{i-1})\bmod k\le a_j$ 的位置，这个“第一个”就强力约束了我们刚才所述的一切。

那就转化为对于每一个 $i$ 找到第一个满足 $(pre_{j-1}-pre_{i-1})\bmod k\le a_j$ 的 $j$，因为一个 $i$ 只关联一个 $j$，而一个 $j$ 却关联若干个 $i$，考虑将当前考虑的所有 $i$ 放在一个集合中，正序循环 $j$，每次将满足的 $i$ 赋值并移除集合即可。

接下来拆式子 $(pre_{j-1}-pre_{i-1})\bmod k\le a_j$，看 $i$ 需要满足什么：

$$
(pre_{j-1}-pre_{i-1})\bmod k\le a_j\Rightarrow \\
(pre_{j-1}\bmod k-pre_{i-1}\bmod k+k)\bmod k\le a_j
$$

- $pre_{j-1}\bmod k\ge pre_{i-1}\bmod k$，$pre_{j-1}\bmod k-a_j\le pre_{i-1}\bmod k\le pre_{j-1}\bmod k$。
- $pre_{j-1}\bmod k\lt pre_{i-1}\bmod k$，$\max{(pre_{j-1}\bmod k+k-a_j,pre_{j-1}\bmod k+1)}\le pre_{i-1}\bmod k\lt k$。

那显然可以用一个 set 以 $pre_i\bmod k$ 排序，每次二分找到满足区间左端点，依次迭代赋值删除即可。
