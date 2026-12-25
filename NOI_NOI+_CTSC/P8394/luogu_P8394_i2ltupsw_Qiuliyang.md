# 题解：P8394 [BalticOI 2022] Boarding Passes (Day2)

其他 dalao 怎么都在写三分，可是本蒟蒻只会二分啊。
## 思路

### 朴素 dp
我们观察数据范围发现 $g \le 15$，因此考虑状压 dp。

就直接设 $dp_s$ 表示集合 $s$ 中的组都已经上船的最小期望。

接下来考虑转移方程。

我们枚举当前最后一个上的组。

考察其中组内从前到后排名为 $rnk$，位置为 $pos$ 的一个人。

以从前面上船为例。

那么已经在船上并且位置小于 $pos$ 的乘客是一定会经过的，因此 $E_1 = 1 \times pre_{pos}$，其中 $pre$ 是前缀和函数，表示当前状态下前 $pos$ 个座位有多少人。

我们考虑组内期望。

我们设 $p_i$ 为上船时会经过 $i$ 个同一组的人的概率。

我们考虑证明一个引理：$p_i = \frac{1}{rnk}$。

:::success[证明]
不难发现位置在 $rnk$ 后面的人是没有任何影响的，而在 $rnk$ 前面的人又没有本质区别。

因此我们直接不管位置 $rnk$ 后面的人，我们假设位置为前 $rnk-1$ 的人**相对**上船顺序已经排好了，但我们并不关心谁先谁后。

我们只需要将 $rnk$ 插进去即可，很明显 $rnk-1$ 个数就有 $rnk$ 个空，所以概率都是 $\frac{1}{rnk}$
:::

那么期望就是：

$$E_{2} = \sum_{i=1}^{rnk-1} i \times p_i = \sum_{i=1}^{rnk-1} i \times \frac{1}{rnk} = \frac{1}{rnk} \times \frac{(rnk-1) \times rnk}{2} = \frac{rnk-1}{2}$$

### 二分优化

不难发现 $E_1$ 和 $E_2$ 都与 $rnk$ 成正相关。

而反过来从后面上船，$E'_1$ 和 $E'_2$ 都与 $rnk$ 成负相关。

因此必定存在一个临界位置 $rnk$ 满足组内排名小于等于 $rnk$ 的从前面上船更优，大于 $rnk$ 的从后面上船更优。

由于单调性，这个点可以二分得到。

### 实现细节

这题需要预处理的比较多。

大概需要一个每组每人位置的数组，每组前缀**人数和**数组，一个每组前缀**位置和**数组，一个每组对**另一组组每个位置**的前缀人数数组。

实现优秀的话时间复杂度可以做到 $O(g \times (2^{g-1} \times \log n + n))$。

## AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,g,pre[16][100005];
double dp[300005];
vector<int> pos[16],p[16][16][2],pre_pos[16];
string s;
bool check(int rnk,int pos,int i,int now)
{
	double sum1 = 0,sum2 = 0;
	for(int j = 1; j <= g; j++)
	{
		if(i & (1 << (j-1)))
		{
			sum1 += pre[j][pos];
		}
	}
	sum1 += 0.5*(rnk-1);
	for(int j = 1; j <= g; j++)
	{
		if(i & (1 << (j-1)))
		{
			sum2 += pre[j][n]-pre[j][pos];
		}
	}
	sum2 += 0.5*(now-rnk);
	return sum1 <= sum2;
}
signed main()
{
	cin >> s;
	n = s.size();
	s = " " + s;
	for(int i = 1; i <= n; i++)
	{
		g = max(g,(int)s[i]-'A'+1);
		pos[s[i]-'A'+1].push_back(i);
	}
//	for(int i = 1; i <= g; i++)
//	{
//		for(int s : pos[i]) cout << s << " ";
//		cout << endl;
//	}
	for(int i = 1; i <= g; i++)
	{
		for(int j = 1; j <= n; j++)
		{
			pre[i][j] = pre[i][j-1] + (s[j]-'A'+1 == i);
//			cout << pre[i][j] << " ";
		}
//		cout << endl;
	}
	for(int i = 1; i <= g; i++)
	{
		pre_pos[i].resize(pre[i][n]+1);
		for(int j = 1; j <= pos[i].size(); j++)
		{
			pre_pos[i][j] = pre_pos[i][j-1] + pos[i][j-1];
		}
//		for(int s : pre_pos[i]) cout << s << " ";
//		cout << endl;
	}
	for(int i = 1; i <= g; i++)
	{
		for(int j = 1; j <= g; j++)
		{
			if(i == j) continue;
			p[i][j][0].resize(pre[j][n]+2,0);
			p[i][j][1].resize(pre[j][n]+2,0);
//			cout << i << "to" << j << endl;
			for(int k = 1; k <= pos[j].size(); k++)
			{
				p[i][j][0][k] = p[i][j][0][k-1] + pre[i][pos[j][k-1]];
//				cout << p[i][j][0][k] << " ";
			}
//			cout << endl;
			for(int k = pos[j].size(); k >= 1; k--)
			{
				p[i][j][1][k] = p[i][j][1][k+1] + pre[i][n] - pre[i][pos[j][k-1]-1];
//				cout << p[i][j][1][k] << " ";
			}
//			cout << endl;
		}
	}
	for(int i = 1; i < (1 << g); i++) dp[i] = 1e18;
	dp[0] = 0;
	for(int i = 1; i < (1 << g); i++)
	{
		for(int j = 1; j <= g; j++)
		{
			if((1 << (j-1)) & i)
			{
				int l = 0,r = pre[j][n]-1;
				while(l <= r)
				{
					int mid = (l+r)/2;
					if(check(mid+1,pos[j][mid],i^(1 << (j-1)),pre[j][n])) l = mid+1;
					else r = mid-1;
				}
//				if(i == 3 && j == 2) cout << j << " " << r << endl;
				double res = 0;
				for(int k = 1; k <= g; k++)
				{
					if(k == j) continue;
					if(i & (1 << (k-1)))
					{
						res += p[k][j][0][r+1];
						res += p[k][j][1][l+1];
					}
				}
				res += 0.5*(r*(r+1)/2);
				res += 0.5*((pre[j][n]-r-1)*(pre[j][n]-r-2)/2);
//				if(i == 1) cout << res << endl;
//				if(i == 1) cout << (i^(1 << (j-1))) << endl;
				dp[i] = min(dp[i],dp[i^(1<<(j-1))]+res);
			}
		}
//		printf("%lf ",dp[i]);
	}
	int cur = 0;
//	for(int i = 1; i <= g; i++)
//	{
//		cur ^= (1 << (i-1));
//		cout << dp[cur] << " ";
//	}
//	cout << endl;
//	cout << endl;
	if(dp[(1 << g)-1] == (int)dp[(1 << g)-1]) printf("%0.0lf",dp[(1 << g)-1]);
	else printf("%0.1lf",dp[(1 << g)-1]);
	return 0;
}
```
