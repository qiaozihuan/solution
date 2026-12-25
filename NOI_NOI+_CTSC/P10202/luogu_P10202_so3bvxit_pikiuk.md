不难发现 $K$ 其实没有特别有用。

考虑区间 dp，枚举区间最后一次删除的颜色并转移。

对于我们正在处理的区间 $[l,r]$，考虑所有颜色为 $c$ 的位置 $b_{1\sim m}$， 相当于从中选出若干个位置保留到最后，然后合并其余位置的方案数。注意我们必须钦定最后一次操作消除了若干数字，否则可能会算重。

现在考虑加入我们已经确定了某些位置保留到最后，我们应该如何合并其他区间的操作。考察两个区间答案的合并，显然我们需要知道他们的操作次数 $o_1,o_2$，因此把操作次数也计入状态，记 $f(l,r,o)$ 表示把这个区间全部消完，操作 $o$ 次的方案数，那么合并后的方案数是 $f(l_1,r_1,o_1)\times f(l_2,r_2,o_2)\times {o_1+o_2\choose o_1}$，对于多个区间显然顺序合并过去即可。

现在考虑如果钦定保留到最后的位置，记 $g(i,o)$ 表示最后一个保留位置是 $b_i$，当前未保留位置操作数是 $o$ 时的方案数，转移枚举上一个保留的位置转移即可。

这样我们有一个 $\operatorname{poly}(n)$ 的做法了。视实现精细程度复杂度为 $\mathcal{O}(n^5)\sim \mathcal{O}(n^7)$，不过区间 dp 常数相对较小，只要不要是太离谱的复杂度都能轻松通过。

```c++
int main () {
	cin >> n;
	for (int i = 1; i <= n; i ++)
		cin >> a[i];
		
	for (int i = 1; i <= n + 1; i ++) 
		f[i][i - 1][0] = 1;
	
	for (int i = 0; i <= n; i ++)
		C[i][0] = 1;
	for (int i = 1; i <= n; i ++)
		for (int j = 1; j <= i; j ++)
			C[i][j] = C[i - 1][j - 1] + C[i - 1][j];
			
	for (int l = n; l; l --) {
		for (int r = l; r <= n; r ++) {
			for (int c = 1; c <= n; c ++) {
				vec.clear ();
				vec.push_back (0);
				int m = 0, len = r - l + 1;
				for (int i = l; i <= r; i ++)
					if (a[i] == c)
						m ++,
						vec.push_back (i);
				if (! m)
					continue;
				m ++;
				vec.push_back (r + 1);
				
				for (int i = 1; i <= m; i ++)
					for (int j = 0; j <= len; j ++)
						g[i][j] = 0;
					
				for (int i = 1; i <= m; i ++) {
					if (i < m)
						for (int j = 0; j <= len; j ++)
							g[i][j] += f[l][vec[i] - 1][j];
						
					for (int v = 1; v < i; v ++) {
						for (int o1 = 0; o1 <= len; o1 ++) {
							if (! g[v][o1]) 
								continue;
							
							for (int o2 = 0; o1 + o2 <= len; o2 ++) 
								g[i][o1 + o2] += 
								g[v][o1] * f[vec[v] + 1][vec[i] - 1][o2] * C[o1 + o2][o1];
						}
					}
				}
				
				for (int i = 0; i < len; i ++)
					f[l][r][i + 1] += g[m][i];
			}
		}
	}
	
	Modint ans = 0;
	for (int i = 1; i <= n; i ++)
		ans += f[1][n][i];
	
	cout << ans.x;
}
```
