这是一道递推题。~~写了三个小时~~

如果你推式子能力不强，思路不够清晰，就不要看题解了，因为这道题可以锻炼你的这些能力。

首先注意到 $k \le 5$，那么自然就能想到递推，然后就会发现状态跟前面树的形态有关，但是我们只需要提取出真正有效的状态，那就是前面树的联通情况，所以我们可以把状态先预处理，给每个状态一个 $id$，然后就可以快乐地递推了。**大体**的式子长这样:

$f_{i,j}=\sum v_{j,k}\times f_{i-1,k}$。

其中 $v$ 是在一个状态到另一个状态有多少种转移方式（连边方式）。


然后你就会发现前面 $n$ 非常的大，并且的某些联通状态是无法转移的，所以我们需要矩阵优化，并且~~手推~~暴搜完的 $52$ 种状态，看着就非常恶心，那么该如何处理？我的做法是，把每种状态压成 $10$ 进制储存，一开始我是想用 $5$ 进制的，但是能用 $10$ 进制为啥要用 $5$ 进制？然后我们考虑一种状态能被那类状态转移，这时我们发现：

1.如果当前状态某两项不等（不在同一棵树），且前一个状态的这两项相等（在同一棵树），那就绝对不行。因为你不可能还把别人的边拆了嘛。

2.因为现在在考虑 $i$ 往前连边（容易证明这样转移是可以得到完整答案的），所以说如果当前状态有任意**在同一**棵树的两项**不在** $i$ 所在的树，并且**前一**状态这两项**不在同一**棵树，那就绝对不行，为什么？因为 $i$ 如果往这两项连边，那么那么两个就都会在 $i$ 所在的树，但是现在的状态要求这两项跟 $i$ 不在同一棵树，所以肯定不行。

接下来，就考虑给 $v$ 赋值了，虽然看起来很麻烦很难，实际上想明白了就不难了，我们既然已经知道了状态，那 $i$ 要向哪棵子树连边也就知道了，所以实际上就是把要连边的每一棵子树的大小乘起来就行，当然要特判大小为 $0$ 的树。

最后就只剩下初始化了，题目女子心地告诉我们一张完全图的生成树个数为 $n^{n-2}$，那就也跟刚刚的做法差不多了。

上代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 6, P = 65521;
int n, k, tot, s, t;
int color[N], bel[6], fid[55];
short id[1000000];
bool o[6];
void dfs (int x)
{
	if (x > k)
	{
		int tem = 0, pw = 1;
		int cnt = 0;
		memset (bel, 0, sizeof bel);
		for (int i = 1; i <= k; ++ i)
			if (! bel[color[i]])
				bel[color[i]] = ++ cnt;
		for (int i = 1; i <= k; ++ i)
			color[i] = bel[color[i]];
		for (int i = k; i >= 1; -- i)
			tem += color[i] * pw, pw *= 10;
		if (! id[tem])
		{
			id[tem] = ++ tot, fid[tot] = tem;
			if (cnt == 5) s = tot;
			if (cnt == 1) t = tot;
		} return;
	}
	for (int i = 0; i < k; ++ i) color[x] = i, dfs (x + 1);
}
struct Mac
{
	int c[55][55];
};
Mac operator *(const Mac &a, const Mac &b)
{
	Mac ret;
	for (int i = 1; i <= tot; ++ i)
	{
		for (int j = 1; j <= tot; ++ j)
		{
			ret.c[i][j] = 0;
			for (int k = 1; k <= tot; ++ k)
				(ret.c[i][j] += a.c[i][k] * b.c[k][j]) %= P;
		}
	}
	return ret;
}
int pw10[7] = {1, 10, 100, 1000, 10000, 100000, 1000000};
int get (int x, int y)
{ return (y / (pw10[x - 1])) % 10; }
Mac I, A, B;

Mac qpow (Mac x, int y)
{ Mac ret = I; for (; y; y >>= 1) { if (y & 1) ret = ret * x; x = x * x; } return ret; }

int match[6];

//同一子树的显然可以用一种颜色表示 


signed main ()
{
	scanf ("%d %lld", &k, &n);
	if (k >= n)
		return printf ("%d\n", (int)pow (n, n - 2)), 0; //特判 
	dfs (1);//暴搜状态 
	for (int i = 1; i <= tot; ++ i) I.c[i][i] = 1;
	A = I;
	for (int i = 1; i <= tot; ++ i)
	{
		int x = fid[i];
		for (int j = 1; j <= tot; ++ j)
		{
			memset (bel, 0, sizeof bel);
			memset (o, 0, sizeof o);
			int y = fid[j], F = 0;
			for (int a = 2; a <= k; ++ a)
			{
				if (F) break;
				for (int b = 2; b <= k; ++ b)
				{
					if (get (a, x) == get (b, x))//如果两项相等 
					{
						if (get (a - 1, y) ^ get (b - 1, y))//如果前状态两项不等 
						{
							if (get (a, x) ^ get (1, x))//如果当前状态中这两项跟当前不在同一子树 
							{ F = 1; break; }
							else o[get (a - 1, y)] = o[get (b - 1, y)] = 1;
						}
						else
						if (get (a, x) == get (1, x)) 
							o[get (a - 1, y)] = 1;
					}
					else if (get (a - 1, y) == get (b - 1, y))
					{ F = 1; break; }
				}
			}
			if (! F)
			{
				int dat = 1;//赋值 
				for (int a = 1; a <= k; ++ a)
					++ bel[get (a, y)];
				for (int a = 1; a <= k; ++ a)
					if (o[a]) dat *= bel[a];
				B.c[j][i] = dat;
			}
		}
		int dat = 1;
		memset (bel, 0, sizeof bel);//初始化 
		for (int j = 1; j <= k; ++ j)
			++ bel[get (j, x)];
		for (int j = 1; j <= k; ++ j)
			if (bel[j] > 2) dat = dat * pow (bel[j], bel[j] - 2);
		dat %= P;
		A.c[1][i] = dat;
	} 
	Mac ret = A * qpow (B, n - k);
	printf ("%d\n", ret.c[1][t]);
	return 0;
}
```
