**提供一种 $O(n\sqrt{n})$ 的做法，不过蒟蒻常数貌似太大，T了一个点。因此，这里仅为提供一种思路，代码仅供参考。**

----

&emsp;

# 题目大意
有 $n$ 个非负整数 $a_1,a_2,\dots,a_n$ ，求有多少个区间 $[l,r]$ ，满足 $a_l,a_{l+1},\dots,a_r$ 中的众数数量**大于** $\dfrac{r-l+1}{2}$。    
其中， $1 \leq n \leq 5 \times 10^5$ ， $0 \leq a_i \leq n - 1$ 。
&emsp;

# 题解
观察部分分，当 $type = 2$ 时，容易发现，满足条件的子区间长度不超过 $2 \times 15$。   
于是我们可以从 $1$ 到 $n$ 枚举 $l$ ，在从 $l$ 到 $l + 30 - 1$ 枚举 $r$ ，枚举时不断更新当前子区间的众数，并判断是否满足条件。    
时间复杂度为 $O(30n)$ 。     
&emsp;     
继续观察部分分，当 $type = 3$ 时（ $type = 1$ 的情况实际上是 $type = 3$ 的情况的子集），不同 $a_i$ 的数量很少，最多只有 $8$ 种。        
思考若一个区间众数为 $m$ ，众数的数量为 $c(m)$ ，若这个区间满足要求，则必须保证 $c(m)$ **大于**区间长度的一半，即 $c(m) > (r - l + 1) - c(m)$ 。     
移项，得 $2c(m) > r - l + 1$ 。     
我们设区间 $[1,i]$ 中出现 $m$ 的数量为 $s(i)$ ，代入上式，得 $2\left(s(r) - s(l - 1)\right) > r - l + 1$ 。
移项，得 $2s(r) - r > 2s(l - 1) - (l - 1)$ 。     
显然我们可以用树状数组等数据结构维护 $2s(i) - i$ 。
所以我们可以先从 $0$ 到 $7$ 枚举，设当前枚举到的数为 $num$，再从 $1$ 到 $n$ 枚举 $a_i$ ，算出当前的 $2s(i) - i$ 并 ```insert``` ，每次贡献的答案为 $2s(j) - j$ 的数量，其中 $0 \leq j < i$ 且 $2s(j) - j < 2s(i) - i$ 。     
时间复杂度为 $O(8n\log n)$          
&emsp;     
然而上面的做法貌似不能过部分分，所以还要继续优化。     
观察得 $2s(i) - i = \begin{cases} 2s(i - 1) - (i - 1) + 1 & a_i = m \\ 2s(i - 1) - (i - 1) - 1 & a_i \not = m \end{cases}$     
所以我们可以不用树状数组来维护。     
我们设 $sum = \sum\limits_{j = 1}^{i}\left[2s(j) - j \leq 2s(i) - i\right]$ ，设 $t(2s(i) - i) = \sum\limits_{j = 1}^{i}\left[2s(j) - j = 2s(i) - i\right]$ 。
显然，每枚举一个 $a_i$ ， $t(2s(i) - i) \gets t(2s(i) - i) + 1$ 。     
当 $a_i = m$ 时， $sum \gets sum + t(2s(i) - i)$ ；
当 $a_i \not = m$ 时， $sum \gets sum - t(2s(i - 1) - (i - 1)) + 1$ 即 $sum \gets sum - t(2s(i) - i + 1) + 1$ 。     
显然时间复杂度为 $O(8n)$ 。     
&emsp;     
此时我们考虑 $type = 0$ 的情况即正解。 $type = 2$ 时满足条件的子区间长度较短， $type = 3$ 时满足条件的子区间内众数的种类较少。     
设满足条件的子区间的最大长度为 $p$ ，则按照 $type = 2$ 的做法来做时间复杂度为 $O(pn)$ 。     
设满足条件的子区间的众数最多数量为 $q$ ，其实就是不同 $a_i$ 的数量，则按照 $type = 3$ 做法来做时，时间复杂度为 $O(qn)$ 。     
**考虑正解，我们是否可以综合两种做法的优点？**     
直接说正解，我们设 $a_i$ 在序列里出现的次数为 $C(a_i)$ ，则我们可以先做一次 $type = 2$ 的做法，只计算 $m$ 满足 $C(m) \leq \sqrt{n}$ 的贡献，显然 $p \leq 2\sqrt{n}$ ，则这一次操作的复杂度为 $O(2n\sqrt{n})$ 。     
然后我们从 $0$ 到 $n - 1$ 枚举数 $num$ ，若 $C(num) > \sqrt{n}$ ，则做一次 $type = 3$ 的做法。     
因为 $\sum C(num)\left[C(num) > \sqrt{n}\right] \leq n$ 且我们只有满足 $C(num) > \sqrt{n}$ 时才进行操作，所以 $ q \leq \dfrac{n}{\sqrt{n}} = \sqrt{n}$ 。所以做 $type = 3$ 的做法的时间复杂度为 $O(n\sqrt{n})$ 。     
综合起来，总的时间复杂度为 $O(n\sqrt{n})$ 。
（不过我的常数太大了，在洛谷上会T一个点。。。）     

```cpp
#include <cstdio>
#include <cstring>
#include <cmath>

#define MAX_N (500000 + 5)

using std::sqrt;
using std::memset;

int n;
int a[MAX_N];
int cnt[MAX_N], vis[MAX_N];
int t[MAX_N * 2];
long long ans;

int Read()
{
	int res = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9') ch = getchar();
	while (ch >= '0' && ch <= '9')
	{
		res = res * 10 + ch - '0';
		ch = getchar();
	}
	return res;
}

int main()
{
	n = Read();
	Read();
	for (int i = 1; i <= n; ++i)
	{
		a[i] = Read();
		++cnt[a[i]];
	}
	const int plus = n + 1;
	const int sqrtn = sqrt(n);
	int num, mode;
	for (int i = 1; i <= n; ++i)
	{
		num = 0;
		for (int j = i; j <= n && j - i + 1 <= sqrtn + sqrtn; ++j)
		{
			++vis[a[j]];
			if (vis[a[j]] > num) num = vis[a[j]], mode = a[j];
			if (num + num - (j - i + 1) > 0 && cnt[mode] <= sqrtn) ++ans;
		}
		for (int j = i; j <= n && j - i + 1 <= sqrtn + sqrtn; ++j)
		{
			--vis[a[j]];
		}
	}
	int cur, sum;
	for (int i = 0; i < n; ++i)
	{
		if (cnt[i] <= sqrtn) continue;
		memset(t, 0, sizeof t);
		cur = plus;
		sum = 1;
		t[cur] = 1;
		for (int j = 1; j <= n; ++j)
		{
			if (a[j] == i)
			{
				++cur;
				++t[cur];
				sum += t[cur];
			}
			else
			{
				--cur;
				++t[cur];
				sum = sum - t[cur + 1] + 1;
			}
			ans += sum - t[cur];
		}
	}
	printf("%lld", ans);
	return 0;
}
```
