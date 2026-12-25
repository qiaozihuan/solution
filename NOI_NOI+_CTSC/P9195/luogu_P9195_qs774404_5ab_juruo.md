考虑模 $k$ 意义下的差分数组 $d_i=a_i-a_{i-1}$，则当且仅当在 $x$ 放横块时，会对 $d_x$ 和 $d_{x+k}$ 产生影响。除去包含开头和结尾的，其余模 $k$ 相同的 $i$ 对应 $d_i$ 的和应为 $0$，否则显然无解。下面证明这是充要的。

不妨设 $a_i$ 都在 $[0,k)$ 中，考虑把 $d_x$ 转移 $v$ 到 $d_{x+k}$（反之则为 $k-v$）。先在 $x$ 处放 $v$ 个横块，然后在 $[x,x+k)$ 以外的区域各放两个竖块。此时横块的高度小于 $2k$，而其余部分都不低于 $2k$，所以所有横块都能消掉。为了维持 $a_i$ 的值域，还需要在 $[x,x+k)$ 中每个位置放不超过两个竖块。

显然总共会进行不超过 $n$ 次转移，每次转移最多进行 $3n$ 次操作，一开始最多会进行 $\sum a_i$ 次调整，所以总操作数不超过 $3n^2+\sum a_i\le 10^4$。

代码里没有维护 $a_i$ 的值域，而是最后再一起调整，可以证明这不劣于实时调整。

```cpp
const int max_n = 50;

vector<pair<int, int>> ops;
int a[max_n];

signed main()
{
	ios_base::sync_with_stdio(false);
	cin.tie(nullptr);
	
	int n, k;
	
	cin >> n >> k;
	for (int i = 0; i < n; i++)
		cin >> a[i];
	
	auto df = [&](int i) { return (i < n ? a[i] : 0) - (i > 0 ? a[i - 1] : 0); };
	
	auto op = [&](int i, int adv)
	{
		adv = (adv % k + k) % k;
		if (adv == 0)
			return;
		int ps = 0;
		for (int j = 0; j < k; j++)
			chmax(ps, a[i + j]);
		for (int j = 0; j < adv; j++)
			ops.emplace_back(2, i);
		for (int j = 0; j < n; j++) if (j < i || j >= i + k)
		{
			while (a[j] < ps + adv)
			{
				ops.emplace_back(1, j);
				a[j] += k;
			}
			a[j] -= adv;
		}
	};
	
	for (int i = (n / k - 1) * k; i >= 0; i -= k)
		op(i, df(i + k));
	for (int i = 1; i <= n - k; i++)
		op(i, -df(i));
	
	int mx = *max_element(a, a + n);
	for (int i = 0; i < n; i++)
	{
		if (mx % k != a[i] % k)
		{
			cout << "-1\n";
			return 0;
		}
		while (a[i] != mx)
		{
			ops.emplace_back(1, i);
			a[i] += k;
		}
	}
	
	cout << size(ops) << "\n";
	for (auto [x, y] : ops)
		cout << x << " " << y + 1 << "\n";
	
	return 0;
}
```
