# 模拟退火笔记 / 题解：P7218 [JOISC 2020] 伝説の団子職人

### [JOISC 2020] 伝説の団子職人 题解

模拟退火。

由于白色团子只能在团子串的中间，所以预处理在四个方向上存在可行串团子方案的白色团子 $w$。

```cpp
int sk[MAXN][MAXN];
// (Skewer) sk_i 表示 w_i 位置的团子有没有被串起来
// 对于白色团子 (W) sk_i 有五个值: 0 表示没有被串 1 表示横串 (-) 2 表示竖串 (|) 3 表示右上对角串 (/) 4 表示右下对角串 (\)
// 对于粉绿团子 (P/G) sk_i 有两个值：0 或 1 表示有没有被串起来 

...

bool IsLegal(int xx, int yy, int d)
// d: 1 表示横串 (-) 2 表示竖串 (|) 3 表示右上对角串 (/) 4 表示右下对角串 (\)
{
	if (d == 1)
	{
		if (sk[xx][yy - 1] || sk[xx][yy + 1]) return false;
		if (mp[xx][yy - 1] == 'P' && mp[xx][yy + 1] == 'G') return true;
		if (mp[xx][yy - 1] == 'G' && mp[xx][yy + 1] == 'P') return true;
		return false;
	}
	else if (d == 2)
	{
		
		if (sk[xx - 1][yy] || sk[xx + 1][yy]) return false;
		if (mp[xx - 1][yy] == 'P' && mp[xx + 1][yy] == 'G') return true;
		if (mp[xx - 1][yy] == 'G' && mp[xx + 1][yy] == 'P') return true;
		return false;
	}
	else if (d == 3)
	{
		if (sk[xx - 1][yy + 1] || sk[xx + 1][yy - 1]) return false;
		if (mp[xx - 1][yy + 1] == 'P' && mp[xx + 1][yy - 1] == 'G') return true;
		if (mp[xx - 1][yy + 1] == 'G' && mp[xx + 1][yy - 1] == 'P') return true;
		return false;
	}
	else
	{
		if (sk[xx + 1][yy + 1] || sk[xx - 1][yy - 1]) return false;
		if (mp[xx + 1][yy + 1] == 'P' && mp[xx - 1][yy - 1] == 'G') return true;
		if (mp[xx + 1][yy + 1] == 'G' && mp[xx - 1][yy - 1] == 'P') return true;
		return false;
	}
}

...

int main()
{
	...
	for (int i = 1; i <= r; i++)
	{
		for (int j = 1; j <= c; j++)
		{
			if (mp[i][j] == 'W')
			{
				for (int d = 1; d <= 4; d++)
				{
					if (IsLegal(i, j, d))
					{
						w[++n].x = i, w[n].y = j;
						break;
					}
				}
			}
		}
	}
	...
}
```

每次退火随机选择一个没有被串起来的白色团子 $w_i$，随机在四个方向上选择一个可行的串团子方案，无论当前方案下的粉绿团子是否已在其他团子串里，强行以当前方案把 $w_i$ 串起来，也就是说，如果当前方案的粉绿团子已经在其他的团子串里了就打开其他的团子串。

此时可能存在由于被打开的粉绿团子不在串里，其又可以被其他八个方向上相邻的白色团子串起来的情况，所以我们统计转移到新状态对答案的贡献，如果为正接受新状态，如果为负按温度和贡献概率接受新状态。

由于是提答一直退火直到答案到达优秀线阈值即可。

```cpp
const int AC_THRESHOLD = 47220;
// AC_THRESHOLD:
// #1: 47220; #2: 41980; #3: 51390; #4: 19120; #5: 48620; #6: 46500

while (res < AC_THRESHOLD)
{
    SA();
}
```

### 关于模拟退火

用退火作为这个玄学算法的名字是非常贴切的。现实中退火是一种金属热加工工艺，详见下：

> 指的是将金属缓慢加热到一定温度，保持足够时间，然后以适宜速度冷却。（摘自百度百科）

模拟退火是一种随机化算法，适用于解决一些方案数多且有多组解的问题。每一次退火时转移状态并计算当前新方案的答案，如果更优保持状态并更新答案；否则结合与当前最优解的相似度、当前温度等因素选择性地保持状态或回到上一状态。也就是说，随着退火的进行，状态会越来越趋于稳定。

实现方面，有一个初始温度 $T$，温度衰减系数 $d$（通常是一个很接近 $1$ 的浮点数，我喜欢命名为 `TDR` 意为 Temprature Drop Ratio），终止温度 $T_0$（通常是一个很小的接近 $0$ 的浮点数），每次退火后温度冷却为 $T' = dT$。

在当前答案不优于已有最优解时，常用 $e^{\frac{-\Delta}{T}}$ 作为保持状态的概率（$\Delta$ 表示当前状态答案与当前最优解的相似度，$\Delta > 0$）。

### 模拟退火的一些技巧

- 模拟退火的架构如下
```cpp
const double TMP = 1;		// 初始温度
const double TDR = 0.999;	// 温度衰减系数
const double EPS = 1e-6;	// 终止温度

int Attempt()...
void SA()
{
	double t = TMP;
	while (t > EPS)
	{
		... 				// 随机转移状态
		int calc = Attempt(...);
		if (calc < res)
		{
			res = calc;
		}
		else
		{
			double delta, seed; ...
			if (delta > seed)
			{
				...
			}
		}
		...
		t *= TDR;
	}
}
```

- 可以使用 `clock()` 获取当前程序的运行时间，以达到在时限内尽可能多次模拟退火的次数。
```cpp
const double TIME_LIMIT = 0.75;
while ((double)clock() / CLOCKS_PER_SEC < TIME_LIMIT)
{
	SA();
}
```

- 可以这样随机生成一个浮点数。
```cpp
double Rd()
{
	return (double)rand() / RAND_MAX;
}
```

- 可以这样设置概率选择是否接受当前状态。
```cpp
double delta = exp(-(double)(calc - res) / t);
double seed = Rd();
if (delta > seed) {...}
```

- 为了追求更高质量的随机，可以使用 mt19937。

- 调试时可以使用固定随机数种子来控制答案的相对稳定。

- 为了使得到的解更有质量，可以在模拟退火结束后，以当前温度在得到的解附近多次随机状态，尝试得到更优的解。（摘自 OI Wiki）

- 有时函数的峰很多，模拟退火难以跑出最优解。此时可以把整个值域分成几段，每段跑一遍模拟退火，然后再取最优解。（摘自 OI Wiki）

希望能帮到各位，请多指教！
