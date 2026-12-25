**退火大法好啊！**

模拟退火的原理，就是对于一个多峰函数，每次在值域范围内随机找一个点，如果这个点比原来更优就跳过去，如果不优也会有一定概率跳过去，避免出现困在一个局部最优解的情况。随着决策数量的增加，值域会逐步压缩，同时遇到不优的情况跳的概率也会降低，最后跳到某一个点上，即为答案。

模拟退火重要的几个参数：

- $t$ 表示温度，一般同时代表值域的偏移量。
- $data$ 是降温系数，每次决策后，$t \leftarrow t \times data$；
- 每次随机出来一个状态，如果这个答案不如原来选择的答案优，设原来的答案是 $res$，现在的答案是 $now$，则转移的概率是 $e^{\frac{-|res - now|}{t}}$。手模一下就能发现，由于指数是负数，所以整个数是小于 $1$ 的正数。同时，偏差越大，概率越小；温度越低，概率越小。
- $endt$ 表示结束温度，当 $t < endt$ 时模拟退火结束。

注意到这题 $n$ 比较小，模拟退火可能会有较高的正确率，因此考虑模拟退火。

这道题是数列模拟退火，直接随出来整个序列比较麻烦且常数大，我们可以将题目中的点分到两个数组中，第一个表示建城堡的，第二个表示不建的，然后每次在左右各随一个点尝试交换，看交换后的答案是否会更优。这里的 checker 可以先用 floyd 预处理多源最短路，然后就可以 $O(n^2)$ 跑答案。

为了增加模拟退火的正确率，我们可以：

- 提高 $data$，例如 $data \leftarrow 0.999$；
- 降低 $endt$，例如 $endt \leftarrow 10^{-7}$；
- 跑多次模拟退火，可以用以下来卡满时间：
  ```cpp
  auto start = clock(); 
  while((clock() - start) / 1.0 / CLOCKS_PER_SEC < 0.7)   // 注意要留一点时间跑最后一次和输出，本题时限 0.8s
      ans = min(ans, solve())
  ```

关于生成随机数，我个人比较喜欢用的这个：
```cpp
mt19937 gen(time(NULL));
int randint(int x, int y)
{
	uniform_int_distribution<int> dist(x, y);
	return dist(gen);
}
int randbool(double x = 0.5)   // x 表示返回值为真的概率
{
	uniform_real_distribution<double> dist(0, 1);
	return dist(gen) < x;
}
```

然后就没有什么别的了。

::::warning[屎山 AC CODE]
```cpp
#include<iostream>
#include<random>
#include<time.h>
#include<cmath>
#include<cstring>
using namespace std;
const int N = 55;
int n, m, w;
int dis[N][N], to[N];
bool vis[N];
vector<int> a, b;   // a：建  b：不建 
mt19937 gen(time(NULL));
int randint(int x, int y)
{
	uniform_int_distribution<int> dist(x, y);
	return dist(gen);
}
int randbool(double x)
{
	uniform_real_distribution<double> dist(0, 1);
	return dist(gen) < x;
}
int cal()
{
	int i, j, res=0, minn;
	for(i = 0; i < b.size(); i++)
	{
		minn = 2e9;
		for(j = 0; j < a.size(); j++)
			minn = min(minn, dis[a[j]][b[i]]);
		res = max(res, minn);
	}
	return res;
}
int solve()
{
	int i, tx, ty, ans, now;
	double t;
	ans = cal();
	if(m == 0)
		return ans;
	if(m + w == n)
		return 0;
	for(t = 1e9; t > 1e-4; t *= 0.999)
	{
		tx = randint(w, a.size() - 1);
		ty = randint(0, b.size() - 1);
		swap(a[tx], b[ty]);
		now = cal();
		if(now > ans && !randbool(exp((ans - now) / t)))
			swap(a[tx], b[ty]);
		else
		{
			ans = now;
		}
	}
	return ans;
}
int main()
{
	int i, j, k, x, y, ans;
	cin >> n >> w >> m;
	for(i = 1; i <= n; i++)
	{
		cin >> to[i];
		to[i]++;
	}
	memset(dis, 0x3f, sizeof(dis));
	for(i = 1; i <= n; i++)
	{
		cin >> y;
		dis[i][to[i]] = dis[to[i]][i] = min(dis[to[i]][i], y);
	}
	for(i = 1; i <= n; i++)
		dis[i][i] = 0;
	for(k = 1; k <= n; k++)
	{
		for(i = 1; i <= n; i++)
		{
			for(j = 1; j <= n; j++)
			{
				dis[i][j] = min(dis[i][j], dis[i][k] + dis[k][j]);
			}
		}
	}
	for(i = 1; i <= w; i++)
	{
		cin >> x;
		x++;
		vis[x] = 1;
		a.push_back(x);
	}
	for(i = 1; i <= n; i++)
	{
		if(!vis[i] && a.size() < m + w)
			a.push_back(i);
		else if(!vis[i])
			b.push_back(i);
	}
	auto start = clock();
	ans = 2e9;
	while((clock() - start) / 1.0 / CLOCKS_PER_SEC < 0.7)
		ans = min(ans, solve());
	cout << ans;
	return 0;
}
``````
::::
