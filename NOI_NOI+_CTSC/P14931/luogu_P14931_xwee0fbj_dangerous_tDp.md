这题是用来增强选手自信心的吗？

观察题面发现一段区间的贡献仅与其最大值和末尾值有关，于是考虑挖掘其性质。手玩后猜测当末尾元素为区间最值时最优，考虑证明（及其显然但还是凑个字数吧）：

:::info[证明]

考虑一段简单区间 $[1, i]$，记其中最大值为 $a_j$ 且 $1 \le j < i$，那么这段区间的贡献为 $a_i \cdot a_j$；不过我们发现存在一种更优的构造：将 $[1, j]$ 单独作为一段并将 $[j + 1, i]$ 合并到后面的区间内——这会使此区间贡献变为 $a_j ^ 2$ 且对于后面的区间肯定不劣。

故而前 $k - 1$ 段的末尾应恰好对应最大的 $k - 1$ 个数。

:::

接下来就很好操作了，瞪眼发现这个东西的转移很符合线性 dp 的形式，于是记分 $k$ 段的最大质量和为 $f_k$，显然它能够在维护末尾区间结尾（最大值）$a_x$ 的基础上转移（其中假设当前已分出了前面的 $k$ 段）：

- 将后面剩下的 $[x + 1, n]$ 合并到以 $a_x$ 结尾的区间。

- 多出来的 $[x + 1, n]$ 单独作一段对 $f_{k + 1}$ 进行转移。

算的时候还要维护后缀最大值，不再赘述。

:::success[code]

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 500010;
int t, n, q, s, a[N], p[N], mx[N], f[N], l;
bool cmp(int x, int y){return a[x] > a[y];}
signed main(){
	ios::sync_with_stdio(0), cin.tie(0), cin >> t;
	while (t -- && cin >> n >> q && !(l = s = 0)){
		for (int i = 1; i <= n; i ++)
			cin >> a[i], p[i] = i;
		sort(p + 1, p + n + 1, cmp),
		mx[n + 1] = 0, f[1] = 0;
		for (int i = n; i >= 1; i --)
			mx[i] = max(mx[i + 1], a[i]);
		for (int i = 1; i <= n; i ++){//s 维护前 i 段的贡献，l 即前文的 x
			s += a[p[i]] * a[p[i]], l = max(l, p[i]),
			f[i] = max(f[i], s - a[l] * a[l] + a[l] * a[n]),
			f[i + 1] = s + mx[l + 1] * a[n];
		}while (q -- && cin >> l)cout << f[l] << " ";
		cout << '\n';
	}return 0;
}
```

:::
