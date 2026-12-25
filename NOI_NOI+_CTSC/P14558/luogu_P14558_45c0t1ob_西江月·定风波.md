参考了[这篇题解](https://www.luogu.com.cn/article/i5yu87zh)。怎么有这么牛的做法？？？

先约定，本题解变量使用小写 $n$，并用 $a_i$ 表示数组的第 $i$ 个元素。

题意很简单，给定一个 $n$ 个数的序列，求存在绝对众数的区间个数。

代码是通过三倍经验的代码，所以用了 `map` 离散化。速度应该会比较慢。

首先可以发现，对于一堆数是很难维护的，区间摩尔投票不太能做。

考虑对每个数分别处理。显然这是唯一的区间处理方式。

假设我们枚举到的数为 $x$。

令 $c_i=[a_i=x]$，$s_i=\displaystyle{\sum_{j=1}^{i}c_j}$。（如果你不喜欢看数学公式，$c$ 数组表示每个位置是不是 $x$，$s$ 是 $c$ 的前缀和。）

然后考察对于一段区间 $[l,r]$，$x$ 是绝对众数的条件。

自然就是，$s_r-s_{l-1}>(r-l+1)-(s_r-s_{l-1})$。（如果你不喜欢看公式，就是区间内 $x$ 的个数大于区间内非 $x$ 的个数。）

然后这个式子其实是没那么好做的。但是可以把 $l-1$ 换元成 $l'$，那就变成了：

$s_r-s_{l'}>(r-l')-(s_r-s_{l'})$，表示的是对于区间 $[l',r]$，$x$ 是绝对众数的条件。

把括号拆一下，得到 $s_r-s_{l'}>r-l'-s_r+s_{l'}$。

不妨把带 $r$ 的放左边，带 $l'$ 的放右边。

移项可以得到 $2s_r-r>2s_{l'}-l'$。

好那我们考虑 $2s_i-i$ 有什么性质。先换元，令 $t_i=2s_i-i$。

考虑 $t_i$ 和 $t_{i+1}$ 的关系。显然有两种可能：

1. $t_{i+1}=t_i-1$，也就是下一个数并不是 $x$。
2. $t_{i+1}=t_i+1$，也就是下一个数是 $x$。

显然以第二种情况为边界分段会好维护，因为这样子一段内不会产生任何贡献。因为 $t$ 单调递减，就不可能满足上面的性质。

然后我们就需要快速去维护这个东西。显然对于所有数字，第二种情况总出现次数不会超过 $n$ 次。所以我们需要快速处理每一段。

首先，我们肯定要维护出每一个 $t_i$ 的出现次数。记 $b_k$ 表示有 $b_k$ 个 $t_i=k$。然后对于一段区间，假设是从 $x$ 降到 $y$，那么要求的就是对于所有 $x \leq i \leq y$，小于 $i-1$ 的 $b$ 值之和。

小于 $i-1$ 的 $b$ 值之和肯定要用前缀和做，然后对于 $x \leq i \leq y$ 的所有 $i$ 查询，需要再做一次前缀和。也就是说，要维护前缀和的前缀和。修改的话就是区间加。

这个东西当然可以树状数组。怎么做呢？假设 $s_{i}$ 表示 $a_i$ 的 $i$ 维前缀和，那么不妨先展开：

$$s_{3,p}=\displaystyle{\sum_{i=1}^{p}s_{2,i}}$$

$$=\displaystyle{\sum_{i=1}^{p}\sum_{j=1}^{i}s_{1,j}}$$

$$=\displaystyle{\sum_{i=1}^{p}\sum_{j=1}^{i}\sum_{k=1}^{j}a_k}$$

然后考虑 $a_k$ 的贡献。根据等差数列求和公式，可以把式子化成：

$$\displaystyle{\sum_{k=1}^{p}\dfrac{(1+p-k+1)(p-k+1)}{2}a_k}$$

然后需要把括号拆掉。

$(1+p-k+1)(p-k+1)\\=(p-k+2)(p-k+1)\\=p^2-pk+2p-pk+k^2-2k+p-k+2\\=p^2+k^2-2pk+3p-3k+2$

按照 $k$ 进行整理，得到：

$=p^2+3p+2-(2p+3)k+k^2$。

那么原式就可以化成 $$\displaystyle{\sum_{k=1}^{p}\dfrac{k^2}{2}a_k+\sum_{k=1}^{p}\dfrac{(2p+3)k}{2}a_k+\sum_{k=1}^{p}\dfrac{p^2+3p+2}{2}a_k}$$

如果想要优雅，可以把 $p^2+2p+2$ 因式分解掉，然后把 $\dfrac{1}{2}$ 提出来：

$$\dfrac{1}{2}[\displaystyle{\sum_{k=1}^{p}k^2a_k+\sum_{k=1}^{p}(2p+3)ka_k+\sum_{k=1}^{p}(p+1)(p+2)a_k}]$$

然后就可以树状数组维护了。

由于最多有 $n$ 个不同的数，离散化后就与值域无关，所以时间复杂度为 $O(n \log n)$，瓶颈在于离散化和树状数组查询。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int lowbit(int x){
	return x & -x;
}
struct BIT{
	int n;
	int tr[1000005], trr[1000005], trrr[1000005];
	void upd(int u, int x){
	//	cerr << u << "\n";
		int tu = u;
		for (; u <= n; u += lowbit(u)){
			tr[u] += x;
			trr[u] += x * tu;
			trrr[u] += x * tu * tu;
		}
	}
	int qry(int u){
		if (u < 1)
			return 0;
		int tu = u, res = 0;
		for (; u; u -= lowbit(u))
			res += tr[u] * (tu + 1) * (tu + 2) - trr[u] * (2 * tu + 3) + trrr[u];
		return (res >> 1);
	}
	int query(int l, int r){
		return qry(r) - qry(l - 1);
	}
}Bit;
int a[500005], n, res, typ, cnt;
vector<int> vec[500005];
map<int, int> mp;
signed main(){
//	freopen("P14558_9.in", "r", stdin);
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> typ;
	for (int i = 1; i <= n; i++){
		cin >> a[i];
        if (!mp[a[i]]){
            mp[a[i]] = ++cnt;
        }
    }
    for (int i = 1; i <= n; i++)
        a[i] = mp[a[i]];
    for (int i = 1; i <= n; i++){
		vec[a[i]].emplace_back(i);
	}
	for (int i = 0; i <= n; i++)
		vec[i].emplace_back(n + 1);
	Bit.n = (n << 1 | 1);
	for (int i = 0; i <= n; i++){
		int las = 0;
		for (int j = 0; j < vec[i].size(); j++){
			int x = vec[i][j];
			res += Bit.query((j << 1) - x + n + 1, (j << 1) - las + n);
		//	cerr << (j << 1) - x + n + 1 << " " << (j << 1) - las + n << "\n";
		//	cerr << res << "\n";
		//	cerr << (j << 1) - x + n + 2 << " " << (j << 1) - las + n + 2 << "\n";
			Bit.upd((j << 1) - x + n + 2, 1);
			Bit.upd((j << 1) - las + n + 2, -1);
			las = x;
		}
		las = 0;
		for (int j = 0; j < vec[i].size(); j++){
			int x = vec[i][j];
			Bit.upd((j << 1) - x + n + 2, -1);
			Bit.upd((j << 1) - las + n + 2, 1);
			las = x;
		}
	}
	cout << res;
	return 0;
}
```
