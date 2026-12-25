一道优质的超多细节概率 $dp$，调了一下午。

首先设 $M$ 为当前手牌数，当前准备打出一张面值为 $V$ 的牌。发现打出这张牌之后的新 $M$ 为 $M - 1 + V$ 即 $M + (V - 1)$，所以面值为 $V$ 的牌价值为 $V - 1$。

然后，得出一个很显然的结论：面值为 $1$ 的牌是没有贡献的。所以我们可以先考虑面值为 $0$，$2$，$3$ 的牌（~~你猜为什么要加先？~~）。

设 $f(r_0,r_2,r_3)$ 为当前还剩 $r_0$ 张 $0$ 牌，$r_2$ 张 $2$ 牌，$r_3$ 张 $3$ 牌的采用最优策略时的获胜概率。设 $sum = r_0 + r_2 + r_3$，$t = r_1$ 下面我们来进行转移：

情况 $1$：已经将非 $1$ 牌取尽
 $f(0,0,0) = 1$

情况 $2$：过程中牌还未被取尽，而手中没有牌，即 $1 - (a_0 - r_0) + (a_2 - r_2) + 2(a_3 - r_3) \le 0$，那么 $f(r_0,r_2,r_3) = 0$。

情况 $3$：$f(r_0,r_2,r_3)=
\frac{t}{sum + t}f(r_0,r_2,r_3)
+\frac{r_0}{sum + t}f(r_0-1,r_2,r_3)
+\frac{r_2}{sum + t}f(r_0,r_2-1,r_3)
+\frac{r_3}{sum + t}f(r_0,r_2,r_3-1)$

发现情况 $3$ 的式子中竟然含有 $t$，但进行移项，可以将 $t$ 消去，原式变为：$f(r_0,r_2,r_3)=
+\frac{r_0}{sum}f(r_0-1,r_2,r_3)
+\frac{r_2}{sum}f(r_0,r_2-1,r_3)
+\frac{r_3}{sum}f(r_0,r_2,r_3-1)$

最终的答案就是 $f(a_0,a_2,a_3)$ 吗？（~~是吧是吧~~）

显然不是，我们还要考虑 $1$ 牌位置的影响。
我们在可以算出取完所有非 $1$ 牌后最终手上所剩的牌 $W = 1 - a_0 + a_2 + 2a_3$。

如果 $W > 0$，那么牌堆一定能被取完，所以 $ans = f(a_0,a_2,a_3)$。

如果 $W = 0$，那么只有当牌堆最后一张为非 $1$ 牌才能被取完，所以 $ans = \frac{N - a_1}{N}f(a_0,a_2,a_3)$。

如果 $W < 0$，那么牌堆一定取不完，所以 $ans = 0$。

实现上我们发现数组开不下，其实只要将任意一维给滚动一下就行。

时间复杂度为 $O((n_0+1)(n_2+1)(n_3+1))$ 平均为 $O((\frac{N}{3})^3)$ 可以通过。

code：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 1.5e3 + 10;
int n,k,a[4];
double pre[maxn][maxn],f[maxn][maxn],sum;
signed main()
{
	cin >> n >> k;
	for(int i = 0;i <= k;i++)
		cin >> a[i];
	int l = a[0] + a[2] + a[3];
	int s = a[2] + a[3] * 2 - a[0];
	if(l > 0)
	{
		for(int i = 0;i <= a[3];i++)
		{
			for(int j = 0;j <= a[2];j++)
			{
				for(int k = 0;k <= a[0];k++)
				{
					int x = i + j + k;
					double val = 0.0;
					if(x == 0)
					{
						val = 1.0;
					}
					else
					{
						int w = 1 + s - i * 2 - j + k;
						if(w > 0)
						{
							val = 0.0;
							if(k > 0)
							{
								val += f[j][k - 1] * k / (1.0 * x);
							}
							if(j > 0)
							{
								val += f[j - 1][k] * j / (1.0 * x);
							}
							if(i > 0)
							{
								val += pre[j][k] * i / (1.0 * x);
							}
						}
					}
					f[j][k] = val;
					
				}
			}
			swap(f,pre);
		}
		/*for(int i = 0;i <= a[2];i++)
		{
			for(int j = 0;j <= a[0];j++)
			{
				cout << pre[i][j] << " ";
			}
			cout << "\n";
		}*/
		//cout << pre[a[2] - 1][a[0]] << " " << pre[a[2]][a[0] - 1] << "\n";
		if(a[0] > 0)
			sum += pre[a[2]][a[0] - 1] * a[0] * 1.0 / (1.0 * l);
		if(a[2] > 0)
			sum += pre[a[2] - 1][a[0]] * a[2] * 1.0 / (1.0 * l);
		if(a[3] > 0)
			sum += f[a[2]][a[0]] * a[3] * 1.0 / (1.0 * l);
	}
	else
	{
		cout << 1.0 << "\n";
		return 0;
	}
	double ans;
	if(s >= 0)
		ans = sum;
	else if(s == -1)
		ans = l * 1.0 * sum / (1.0 * n);
	else
		ans = 0.0;
	printf("%.12lf\n",ans);
	return 0;
}
```
