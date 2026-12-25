# P5544 题解

众所周知本题的数据在各种 Hack 大神下已经变得比较强力，所以我们考虑在不进行换种子、特意调参数等操作的情况下使用模拟退火通过本题。

说人话：现在的数据远不足以卡掉我，甚至不需要特殊种子就能过。

### 题目思路

看到这种不好求的东西，首先考虑随机化，因为我不会计算几何。另外观察到圆心确定时，半径需要尽可能大才能更优，所以本题我们只需要重点关注圆心位置即可。

各种随机化算法中，比较好用的就是模拟退火了。用简单的语言介绍下：“退火”是一种金属处理工艺，通过缓慢降温让金属材料的性能更优；而“模拟退火”就是模拟缓慢降温的过程，不断减弱新解的随机程度，最终跳出局部最优，达到全局最优。

通过以上描述，我们可以发现模拟退火的大体思路框架：

1. 确定初始温度、温度下降率、终止温度；
2. 依据当前温度生成新解（对于本题就是新的圆心坐标）；
3. 设计一个好用的估价函数（这是所有随机化题目的核心），然后依据一定规则判断保留旧解或采用新解；
4. 在题目时限内反复模拟退火，用尽可能多的退火次数避免偶然性。

这里关于是否接受新解的规则为：记新解、旧解的分数分别为 $ S'$、$S$，若 $ \Delta E = S' - S > 0$，即新解优于旧解，则直接接受；否则，以 $ e^{\frac {\Delta E} T} $ 的概率接受新解。

我们发现，$\Delta E \le 0 $ 时，$e^{\frac {\Delta E} T} \le 1 $ 恒成立，且此时 $ \frac {\Delta E} T $ 越接近 $ 0$，$e^{\frac {\Delta E} T} $ 越接近 $ 1$。当 $ \Delta E = 0 $ 时，$e^{\frac {\Delta E} T} = 1$，必定接受新解。

通过以上分析，我们发现模拟退火的答案优劣与估价函数关系极大。而在本题中，若我们只以“当前圆心下最优半径能消灭的敌人数量”为估价函数，则会出现大量分数为 $ 0 $ 的区域，很难获得优解。

我们发现在圆心移动的过程中，如果圆外离的比较近的地方有一个敌人，我们移动一小段距离就可能将其消灭，增加答案；反之，若距离该圆最近的敌人极远，则该点一定不优。所以最终，若当前圆心下最优半径消灭敌人数量为 $ c$，圆外最近敌人距离为 $ d$（若所有敌人均在圆内则 $ d = 0$），最终的估价函数一定是 $ k \cdot c - d $ 的形式。

考虑到 $ c $ 的增加能带来的收益远大于 $ d $ 的减小，故一定要满足 $ k > 0 $ 且要让 $ c $ 增加的收益明显盖过 $ d $ 减小的收益，考虑到本题的坐标绝对值 $ \le 2 \times 10 ^ 4$，可以取 $ k = 1000 $ 左右。

### 题目代码

我取了至少三个随机种子，并取了若干个 $ 800 \sim 1500 $ 的 $ k $ 值，均可通过本题。因此，我认为该估价函数可以稳定通过本题。

::::success[P5544 [JSOI2016] 炸弹攻击1]
```cpp
int n , m;
double R;
pair < pair < int , int > , int > a[15];
pair < double , double > b[1005];
double dist(double a , double b , double c , double d)
{
	return sqrt((a - c) * (a - c) + (b - d) * (b - d));
}
double maxr(double a , double b , double r1 , double c , double d)
{
	return dist(a , b , c , d) - r1;
}
int calc(double x , double y)
{
	double r = 1e18;
	for(int i = 1 ; i <= n ; i++)
	{
		r = min(r , maxr(a[i].first.first , a[i].first.second , a[i].second , x , y));
	}
	r = min(r , R);
	int cnt = 0;
	for(int i = 1 ; i <= m ; i++)
	{
		cnt += dist(x , y , b[i].first , b[i].second) <= r + 1e-8;
	}
	return cnt;
}
double grade(double x , double y)
{
	double r = 1e18;
	for(int i = 1 ; i <= n ; i++)
	{
		r = min(r , maxr(a[i].first.first , a[i].first.second , a[i].second , x , y));
	}
	r = min(r , R);
	double mindis = 1e18;
	for(int i = 1 ; i <= m ; i++)
	{
		if(dist(x , y , b[i].first , b[i].second) > r)
		{
			mindis = min(mindis , dist(x , y , b[i].first , b[i].second));
		}
	}
	return calc(x , y) * 1000 - (mindis == 1e18 ? 0.0 : mindis);
}
mt19937 rnd(0);
int ans;
void simulate_cooling(double x , double y)
{
	pair < double , double > now = make_pair(x , y);
	ans = max(ans , calc(now.first , now.second));
	double best = grade(now.first , now.second);
	double T = 1e4;
	double delta = 0.995;
	while(T > 1e-10)
	{
		uniform_real_distribution < > dis(-1.0 , 1.0);
		double xp = now.first + dis(rnd) * T;
		double yp = now.second + dis(rnd) * T;
		double newscore = grade(xp , yp);
        double del = newscore - best;
		if(del > 0)
        {
			now = make_pair(xp , yp);
            best = newscore;
			ans = max(ans , calc(xp , yp));
        }
        else if(exp(del / T) >= uniform_real_distribution < > (0 , 1.0) (rnd))
		{
			now = make_pair(xp , yp);
            best = newscore;
			ans = max(ans , calc(xp , yp));
		}
		T *= delta;
	}
}
signed main()
{
	read(n , m , R);
	for(int i = 1 ; i <= n ; i++)
	{
		read(a[i].first.first , a[i].first.second , a[i].second);
	}
	double avx = 0 , avy = 0;
	for(int i = 1 ; i <= m ; i++)
	{
		read(b[i].first , b[i].second);
		avx += b[i].first;
		avy += b[i].second;
	}
	simulate_cooling(avx / m , avy / m);
    while(clock() <= CLOCKS_PER_SEC * 0.95)
	{
        int i = rnd() % m + 1;
		simulate_cooling(b[i].first , b[i].second);
	}
	printnl(ans);
	return 0;
}
```

::::
