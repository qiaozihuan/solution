# Subtask 1 & 2

纯暴力。

先把 $ a $ 数组丢进去离散化一下，

然后暴力枚举区间，开个 map 记录区间众数的数与量，最后判断一下绝对众数。

## Analyses :

> 相应时间复杂度 $ \Theta (N^2) $ 
>
> 相应空间复杂度 $ \Theta (N) $ 

***

# CDQ

分治能过的前提是存在一个显而易见的结论：最多 $ \log{n} $ 个数字可能成为区间绝对众数。

别问我为什么，伟大的 cpp 说的。

同样地，先对 $ a $ 数组离散化，然后跑 CDQ。

CDQ 中，首先要枚举哪些数字可能成为区间绝对众数。

显而易见地，任何一个数字只有某一子区间中是绝对众数，才有可能成为该区间的绝对众数。

故从中点分别往两侧扩展，

若某一数字在当前扫过的区间中成为了绝对众数，那就把它丢进集合里。

只需要枚举集合中的数字进行计数即可，方法同 **Subtask 1 & 2** 中一样。

## Analyses :

> 总时间复杂度 $ \Theta (N \log^2{N}) $ 
>
> 总空间复杂度 $ \Theta (N) $ 

# Segment Tree

不会。~~我懒得敲~~ 

但听说需要三维前缀和，这里就现场推一下，希望有所帮助。

令 $ d_n $ 为初始数组。
$$
\begin{align*}
	A_n &= \sum\limits^n_{i = 1} d_i \\ 
	B_n &= \sum\limits^n_{i = 1} A_i \\ 
		&= \sum\limits^n_{i = 1} \sum\limits^i_{j = 1} d_j \\ 
		&= \sum\limits^n_{i = 1} (n - i + 1) d_i \\ 
		&= (n + 1) \sum\limits^n_{i = 1} d_i - \sum\limits^n_{i = 1} (i \times d_i) \\ 
	C_n &= \sum\limits^n_{i = 1} B_i \\ 
		&= \sum\limits^n_{i = 1} \Big[ (i + 1) \sum\limits^i_{j = 1} d_j - \sum\limits^i_{j = 1} (j \times d_j) \Big] \\ 
		&= \sum\limits^n_{i = 1} \Big[ (i + 1) \sum\limits^i_{j = 1} d_j \Big] 
		 - \sum\limits^n_{i = 1} \sum\limits^i_{j = 1} (j \times d_j) \\ 
		&= \sum\limits^n_{i = 1} \Big( i \sum\limits^i_{j = 1} d_j \Big) 
		 - \sum\limits^n_{i = 1} \sum\limits^i_{j = 1} \Big[ (j - 1) \times d_j \Big] \\ 
		&= \sum\limits^n_{i = 1} \sum\limits^i_{j = 1} \Big[ (i - j + 1) \times d_j \Big] \\ 
		&= \sum\limits^n_{i = 1} \sum\limits^{n - i + 1}_{j = 1} d_i \tag{※} \\ 
		&= \sum\limits^n_{i = 1} \frac{(n - i + 1)(n - i + 2)}2 d_i \\ 
		&= \frac{(n + 1)(n + 2)}2 \sum\limits^n_{i = 1} d_i - \frac{2n + 3}2 \sum\limits^n_{i = 1} (i \times d_i) 
         + \sum\limits^n_{i = 1} (i^2 \times d_i) \\ 
\end{align*}
$$
数学能力弱的 (※) 式可能会看不懂，

大概意思就是对于一个确定的 $ j $ 要从 $ i = j $ 加到 $ i = n $ 为止，

并且是 $ d_j + 2d_j + 3d_j + \cdots $  这样子加。大概就是这个意思，自己意会一下。

这样用线段树或树状数组维护 $ \sum d_i $，$ \sum (i \times d_i) $，$ \sum (i^2 \times d_i) $ デス～

## Analyses :

> 总时间复杂度 $ \Theta (N \log{N}) $ 
>
> 总空间复杂度 $ \Theta (N) $ 

# Code :

```cpp
/* at most log2(n) nodes can be the most in the section */
#include	<algorithm>
#include	<iostream>
#include	<vector>
#include	<set>
#include	<map>
#define		int		long long
using namespace std;
constexpr int inf = 0x3f3f3f3f3f3f3f3f;
constexpr int maxn = 2e5+4;

namespace pts25
{
	int n, ans;
	int a[maxn];
	
	void dct (void)
	{
		vector<int> b;
		for (int i = 1; i <= n; i++) b.push_back(a[i]);
		sort (b.begin(), b.end());
		b.resize(unique (b.begin(), b.end()) - b.begin());
		for (int i = 1; i <= n; i++) a[i] = lower_bound (b.begin(), b.end(), a[i]) - b.begin() + 1;
	}
	
	signed main (void)
	{
		cin >> n;
		for (int i = 1; i <= n; i++) cin >> a[i];
		dct ();
		for (int l = 1; l <= n; l++)
		{
			int mx = -inf;
			map<int,int> buc;
			for (int r = l; r <= n; r++)
			{
				int &x = buc[a[r]];
				mx = max (mx, ++buc[a[r]]);
				if ((mx << 1) > r - l + 1) ans++;
			}
		}
		cout << ans << endl;
		return 0;
	}
}

namespace pts100_CDQ
{
	int n, ans;
	int a[maxn];
	namespace TreeArr
	{
		int t;
		int C[maxn << 1];
		int T[maxn << 1];
		
		inline int lowbit (int k)
		{
			return k & -k;
		}
		
		inline void clear (void)
		{
			t++;
		}
		
		void add (int idx, int c)
		{
			for (int i = idx; i <= (n << 1); i += lowbit (i))
			{
				if (T[i] == t) C[i] += c;
				else
				{
					C[i] = c;
					T[i] = t;
				}
			}
		}
		
		int sum (int idx)
		{
			int ans = 0;
			for (int i = idx; i; i -= lowbit (i)) if (T[i] == t) ans += C[i];
			return ans;
		}
	}
	using namespace TreeArr;
	
	inline void calc (int x, int l, int r)
	{
		int mid = (l + r) >> 1;
		int now = n + 1;
		clear ();
		add (now, 1);
		for (int i = l; i <= mid; i++)
		{
			if (a[i] == x) now++;
			else now--;
			if (i != mid) add (now, 1);
		}
		for (int i = mid + 1; i <= r; i++)
		{
			if (a[i] == x) now++;
			else now--;
			ans += sum (now - 1);
		}
	}
	
	void cdq (int l, int r)
	{
		if (l == r)
		{
			ans++;
			return ;
		}
		int mid = (l + r) >> 1;
		cdq (l, mid);
		cdq (mid + 1, r);
		set<int> v;
		map<int,int> buc;
		for (int i = mid; i >= l; i--) if ((++buc[a[i]] << 1) > (mid - i + 1)) v.insert(a[i]);
		buc.clear();
		for (int i = mid + 1; i <= r; i++) if ((++buc[a[i]] << 1) > (i - mid)) v.insert(a[i]);
		for (auto i : v) calc (i, l, r);
	}
	
	signed main (void)
	{
		cin >> n;
		for (int i = 1; i <= n; i++) cin >> a[i];
		/* discretization */
		vector<int> b;
		for (int i = 1; i <= n; i++) b.push_back(a[i]);
		sort (b.begin(), b.end());
		b.resize(unique (b.begin(), b.end()) - b.begin());
		for (int i = 1; i <= n; i++) a[i] = lower_bound (b.begin(), b.end(), a[i]) - b.begin() + 1;
		
		cdq (1, n);
		cout << ans << endl;
		return 0;
	}
}

signed main (void)
{
	return pts100_CDQ::main ();
}
```
