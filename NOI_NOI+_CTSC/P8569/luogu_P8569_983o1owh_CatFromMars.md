这也太牛了！

首先考虑拆位，然后计算连续段 $0$ 的数量即可计算，时间复杂度 $O(n\log V)$。注意到扫描过程中我们记录每一个位置上 $0$ 的连续长度 $l_i$，这是一个大小为 $\log V\times \log n$ 的矩阵。我们换一条边维护，维护短的 $\log n$ 这一条边。具体而言，将 $\log V$ 个连续长度 $l_i$ 的第 $j$ 位合并为 $w_j$。

考虑增加一个 $a_i$ 对整体产生的影响。对于 $l_i$ 而言是 $(\sim a_i)$ 中为 $1$ 的位计数器 $+1$，其它位置清零。相当于加一个第一列为 $(\sim a_i)$ 其它列都为 $0$ 的矩阵，然后每一列对 $(\sim a_i)$ 或一下。统计答案可以自然加起来。

代码：
```cpp
int main() {
	int n; READ::init(n);
	
	int L = __lg(n);
	ull sum = (ull)(1ll * n * (n - 1) / 2ll) * (ull)MAX; sum -= n;
	while(n--) {
		ll x; x = READ::read();
		x = (MAX ^ x);
		
		ull pre = x;
		for(int i = 0; i <= L; i++) {
			ull t = (w[i] & pre);
			w[i] ^= pre;
			pre = t; 
			
			w[i] &= x;
		}
		
		for(int i = 0; i <= L; i++)
			sum -= (1ull << (ull)i) * (ull)w[i];
	}	
	cout << sum << '\n';
}
```
