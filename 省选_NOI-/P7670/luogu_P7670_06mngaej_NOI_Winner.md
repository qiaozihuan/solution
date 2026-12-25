先考虑暴力做法，我们枚举询问字符串所有可能的情况，直接统计答案。这种做法的时间复杂度为 $O(Q\cdot2^L)$ 。

考虑如何优化，注意到 $\texttt{0,1,?}$ 三种字符出现次数最少的最多只有 $\frac{n}{3}$ 个，因此我们可以对三种可能的最少的字符分别用不同方式处理。

1. 最少的字符为 $\texttt{?}$ ，直接用暴力方法即可。

2. 最少的字符为 $\texttt{1}$ ，我们将编号的每一位作为一个维度，预处理高维前缀和。查询时将 $\texttt{?}$ 的位置改为 $\texttt{1}$ ，并对 $\texttt{1}$ 的位置应用容斥原理即可。

3. 最少的字符为 $\texttt{0}$ ，同理，我们预处理高维后缀和，同样处理就行了。

时间复杂度降为 $O(Q\cdot2^\frac{n}{3})$ 。

具体实现方式请见代码：

```cpp
#include <iostream>

using namespace std;

const int maxl = 20, maxn = 1 << maxl;
int val[maxn + 5], s1[maxn + 5], s2[maxn + 5];
char str[maxn + 5];

void fwt1(int* a, int k)           //  预处理高维前缀和 
{
	if (!k)
		return;
	
	fwt1(a, k - 1); fwt1(a + (1 << (k - 1)), k - 1);
	for (int i = 0; i < 1 << (k - 1); ++i)
		a[i + (1 << (k - 1))] += a[i];
}

void fwt2(int* a, int k)           //  预处理高维后缀和 
{
	if (!k)
		return;
	
	fwt2(a, k - 1); fwt2(a + (1 << (k - 1)), k - 1);
	for (int i = 0; i < 1 << (k - 1); ++i)
		a[i] += a[i + (1 << (k - 1))];
}

inline int f(int x)
{
	return (x & 1) ? -1 : 1;
}

int main()
{
	ios_base::sync_with_stdio(false);
	cin.tie(nullptr);
	
	int k, q; cin >> k >> q;
	for (int i = 0; i < 1 << k; ++i)
	{
		char ch; cin >> ch;
		val[i] = ch - '0';
	}
	for (int i = 0; i < 1 << k; ++i)
		s1[i] = s2[i] = val[i];
	fwt1(s1, k); fwt2(s2, k);           //  预处理 
	
	while (q--)
	{
		cin >> str;
		int cnt0 = 0, cnt1 = 0;
		for (int i = 0; i < k; ++i)
			if ('0' == str[i])
				++cnt0;
			else if ('1' == str[i])
				++cnt1;
		if (k - cnt0 - cnt1 <= cnt0 && k - cnt0 - cnt1 <= cnt1)
		{
			int v1 = 0, v2 = 0;        //  最少的是 ? 
			for (int i = 0; i < k; ++i)
			{
				v1 <<= 1; v2 <<= 1;
				if ('?' == str[i])
					v2 |= 1;
				else if ('1' == str[i])
					v1 |= 1;
			}
			int ans = val[v1];
			for (int s = v2; s; s = (s - 1) & v2)
				ans += val[s | v1];    //  直接统计 
			cout << ans << endl;
		}
		else if (cnt1 <= cnt0)
		{
			int v1 = 0, v2 = 0;      //  最少的是 1 
			for (int i = 0; i < k; ++i)
			{
				v1 <<= 1; v2 <<= 1;
				if ('?' == str[i])
					v1 |= 1;
				else if ('1' == str[i]) 
					v2 |= 1;
			}
			int c = __builtin_popcount(v2), ans = s1[v1] * f(c);
			for (int s = v2; s; s = (s - 1) & v2)
				ans += s1[s | v1] * f(c - __builtin_popcount(s));  // 容斥原理
			cout << ans << endl;
		}
		else
		{
			int v1 = 0, v2 = 0;     // 最少的是 0 
			for (int i = 0; i < k; ++i)
			{
				v1 <<= 1; v2 <<= 1;
				if ('0' == str[i])
					v2 |= 1;
				else if ('1' == str[i])
					v1 |= 1;
			}
			int ans = s2[v1];
			for (int s = v2; s; s = (s - 1) & v2)
				ans += s2[s | v1] * f(__builtin_popcount(s));  //  容斥原理 
			cout << ans << endl;
		}
	}
	
	return 0;
}
```
