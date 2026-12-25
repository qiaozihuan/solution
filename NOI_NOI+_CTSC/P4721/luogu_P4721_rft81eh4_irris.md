> 给定一个形式幂级数 $G$ 在 $x^n$ 处的截断（$[x^0]G = 0$），求解形式幂级数 $F$ 在 $x^n$ 处的截断，其中满足 $F = FG + 1$。

### 多项式求逆

由于 $F = FG + 1$，所以 $(1-G) F = 1$，而 $[x^0](1 - G) = 1$，因此 $1-G$ 存在逆元，直接调用 [多项式求逆](https://www.luogu.com.cn/problem/P4238) 即可。

### 分治 NTT

分治 NTT 的主要思想还是「分治」：为了计算所有 $0 \leq j < i$ 的 $[x^j]F$ 对 $[x^i]F$ 的贡献，考虑所有 $(j, i)$ 对进行分治，假设在求解 $l \leq j < i \leq r$ 内所有 $(j, i)$ 对的贡献，那么选择 $l, r$ 的中点 $m$，随后：

- 先递归地计算 $[l, m]$ 区间内的贡献，随后，$F$ 的 $[l, m]$ 次系数已经确定；
- 再计算 $[l, m]$ 整体对 $(m, r]$ 整体的贡献；
- 最后递归地计算 $(m, r]$ 区间内的贡献，随后，$F$ 的 $(m, r]$ 次系数也被确定。

它相当于以一个 $\log n$ 的代价（区间总长度和 $O(n\log n)$）将问题转化为「查询均在修改后」的形式，而对于这个形式，可以直接调用一次长度为 $r - l$ 的 NTT 解决（循环卷积溢出的部分我们并不关心）。

### 更进一步的分治 NTT

我们先前将分治的叉数一直设为 $2$ 叉，这导致了我们的时间复杂度只能做到 $O(n\log^2 n)$。那么我们能不能做到更好呢？答案是可以的。

不妨考虑分为 $B$ 叉，并且假定每叉的大小都相等。考虑每两叉之间的贡献。如果直接做 $O(B^2)$ 个 NTT，也就是 $T(n) = BT(n/B) + O(B^2 \cdot \frac{n}{B} \log \frac{n}{B})$。这里其实还是 $O(n\log^2 n)$ 的。但是注意到 NTT 是一个线性变换。如果我们预先处理出点值，最后相加再做同一个 IDFT，就是 $O(B^2 \cdot \frac{n}{B} + B \cdot \frac{n}{B} \log \frac{n}{B})$ 的。取 $B = O(\log n)$，计算可得其时间复杂度变为 $O(\frac{n\log^2 n}{\log\log n})$，实测在 OI 常见的数据范围内，确实存在效率上的优化。

参考代码：

```cpp
const int LIM = 100;
void cdq(int l, int r) {
	if (r - l <= LIM) {
		for (int i = l; i < r; ++i) {
			for (int j = l, k = i - l; j < i; ++j, --k) 
				F[i] += G[k] * F[j];
			if (i == 0) F[i] = 1;
		}
		return;
	}
	int len = 2, wlen = 4;
	while ((len << 4) < (r - l)) len <<= 1, wlen <<= 1;
	int cnt = (r - l + len - 1) / len;
	Poly A[cnt - 1], C[cnt - 1];
	for (int i = 0; i < cnt; ++i) {
		int L = l + i * len, R = std::min(l + (i + 1) * len, r);
		for (int k = 0; k < wlen; ++k) 
			U[k] = 0;
		for (int j = 0; j < i; ++j) 
			for (int k = 0; k < wlen; ++k) 
				U[k] += A[j][k] * C[i - j - 1][k];
		IDFT(U, wlen);
		for (int j = L; j < R; ++j) 
			F[j] += U[j - L + len];
		cdq(L, R);
		if (i + 1 < cnt) {
			A[i].resize(wlen), C[i].resize(wlen);
			for (int j = 0; j < len; ++j) 
				A[i][j] = F[L + j];
			for (int j = 0; j < wlen; ++j) 
				C[i][j] = G[i * len + j];
			DFT(A[i], wlen), DFT(C[i], wlen);
		}
	}
}
```

如果你对更加理论方面的内容感兴趣，可以尝试阅读 [EI 的博客](https://www.cnblogs.com/Elegia/p/vDH07-relaxed-multiplication.html)。
