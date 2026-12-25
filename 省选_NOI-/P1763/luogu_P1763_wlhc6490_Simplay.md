# 使用朴素 DFS 的因数拆分法

题目的目标很明确，我们需要把一个形如 $\frac{a}{b}$ 的分数转换为不同单位分数之和。但是分母的上限超大，直接枚举单位分数分母的话，时间复杂度肯定会爆炸。那我们转而尝试分析一下这些分母之间的关系。

仔细看题目举的例子：

$$
\frac{19}{45} = \frac{1}{5} + \frac{1}{6} + \frac{1}{18}
$$

如果我们把这三个分数通分一下呢？

$$
\frac{38}{90} = \frac{18}{90} + \frac{15}{90} + \frac{5}{90}
$$

可以看出，这三个分母都是 $90$ 的**因数**。而 $90$ 是 $45$ 翻了 $2$ 倍得到。

接下来考虑一般的情况：

$$\frac{a}{b} = \frac{1}{x_1} + \frac{1}{x_2} + \frac{1}{x_3} + ...$$

如果所有分母的最小公倍数是 $kb$，那么通分后，这个式子就变成：


$$
\frac{ka}{kb} = \frac{\frac{kb}{x_1}}{kb} + \frac{\frac{kb}{x_2}}{kb} + \frac{\frac{kb}{x_3}}{kb} + ...
$$

通分后的分子也依然是 $kb$ 的因数。如果只看分子呢？

$$
ka = \frac{kb}{x_1} + \frac{kb}{x_2} + \frac{kb}{x_3} + ...
$$

可以看出，等式的左边是 $ka$，右边加的那一连串全都是整数，且均为 $kb$ 的因数。

那么原问题就变成，找到一个合适的 $k$，先求出 $kb$ 的**因数**序列，然后从序列中选择**尽量少**的数，使之总和为 $ka$ ，且转换回单位分数后，**最大的分母尽可能小**。

---
那么接下来的思路就很清晰了。

还是拿题目中的 $\frac{19}{45}$ 举例子。$a$ 是 $19$，$b$ 是 $45$。

当 $k$ 取 $2$ 时，$kb$ 为 $90$ ，$ka$ 为 $38$。

$kb$ 可以分解出因数：$90, 45, 30, 18, 15, 10, 9, 6, 5, 3, 2, 1$

用 DFS 找到序列中 $18, 15, 5$ 这三个因数，加起来恰为 $38$，

这样就得到一个解：

$$\frac{18}{90}+\frac{15}{90}+\frac{5}{90} = \frac{1}{5}+\frac{1}{6}+\frac{1}{18}$$

这样埃及分数问题就转化为**整数拆分问题**。由于因数的个数非常有限，用朴素的 DFS 就能解决。

---

### 求 $kb$ 的因数序列

首先从 $1$ 到不知道多少（我试出上限取 $b \times 20$ 时可以 AC ），枚举 $k$ 的大小。对于每一个 $k$，分解 $kb$ 的因数，从大到小排序，就可以把这个序列送去 DFS 了。

```cpp
    for(k = 1; k <= b * 20; k++)
	{
		// 给bk分解因数
		int bk = b * k;
		factor_cnt = 0; 
		int facsum = 0;
		for(int i = 1; i < a * k && i * i <= bk; i++)
		{
			// 只有大于a*k的因数是有用的
			if(bk % i == 0)
			{
				factor[factor_cnt++] = i;
				if(bk / i < a * k)
				{
					factor[factor_cnt++] = bk / i;
				}
			}
		}
		sort(factor, factor + factor_cnt, cmp);
		
		int fc = 0;
		for(int i = 0; i < factor_cnt; i++)
		{
			factor[fc ++] = factor[i];
			while(i < factor_cnt && factor[i] == factor[fc]) i++;
		}
		factor_cnt = fc;
		dfs(0, a * k, 0);
	}
```


$kb$ 的因数总是成对出现。如果 $i$ 是 $kb$ 的因数，那么 $\frac{kb}{i}$ 也是 $kb$ 的因数。当然，平方根要单独考虑。最后给因数序列排序。

由于 $kb$ 的平方根远大于其因数序列的长度，排序的时间可以忽略不计。

求 $kb$ 因数的时间复杂度为 $O(\sqrt{kb})$，数量级约为 $10^3$。外层 $k$ 的循环，数量级也为 $10^3$。两数相乘，总时间复杂度也完全够用。

---

### DFS 整数拆分

我们已经得到了一个目标值 $ka$，还有一串整数序列，从大到小依次递减。现在需要在这串整数序列中找到尽可能少的数，凑出 $ka$ 的值。数的个数相同时，最小的数要尽可能大。

我只写了一个剪枝条件：即使把后面的数全选了也够不到 $ka$ ，那就剪枝。这样， DFS 的时间复杂度也不会大到哪去。

```cpp
void dfs(int depth, int remaining, int last_idx)
{
	if (remaining == 0)
	{
        // 找到解，更新最优解
        if(max_depth == 100 || depth < max_depth || b * k / tmp[depth - 1] < ans[max_depth - 1])
        {
	        for(int i = 0; i < depth; i++)
				ans[i] = b * k / tmp[i];
			max_depth = depth; 
		}
        return;
    }
    if (depth == max_depth) return;
    
    for (int i = last_idx; i < factor_cnt; i++)
	{
        if (factor[i] > remaining) continue;  // 太大
        if (factor[i] * (max_depth - depth) < remaining) break; // 太小，剪枝
        
        tmp[depth] = factor[i];
        dfs(depth + 1, remaining - factor[i], i + 1); // i+1 保证不重复
    }
}
```

完整代码如下：

```cpp
#include<stdio.h>
#include<string.h>
#include<algorithm>
using namespace std;

int a, b;
int ans[100], tmp[100];
int factor[10000];
int factor_cnt;
int k; // 分母翻倍数 
int max_depth = 100;// 最大搜索深度 

void dfs(int depth, int remaining, int last_idx)
{
	if (remaining == 0)
	{
        // 找到解，更新最优解
        if(max_depth == 100 || depth < max_depth || b * k / tmp[depth - 1] < ans[max_depth - 1])
        {
	        for(int i = 0; i < depth; i++)
				ans[i] = b * k / tmp[i];
			max_depth = depth; 
		}
        return;
    }
    if (depth == max_depth) return;
    
    for (int i = last_idx; i < factor_cnt; i++)
	{
        if (factor[i] > remaining) continue;  // 太大
        if (factor[i] * (max_depth - depth) < remaining) break; // 太小
        
        tmp[depth] = factor[i];
        dfs(depth + 1, remaining - factor[i], i + 1); // i+1 保证不重复
    }
}

int cmp(int a, int b)
{
	return a > b;
}

int main()
{
	
	scanf("%d%d", &a, &b);
	if(b % a == 0)
	{
		printf("%d", b / a);
		return 0;
	}

	for(k = 1; k <= b * 20; k++)
	{
		// 给kb分解因数
		int kb = b * k;
		factor_cnt = 0; 
		int facsum = 0;
		for(int i = 1; i < a * k && i * i <= kb; i++)
		{
			// 只有大于a*k的因数是有用的
			if(kb % i == 0)
			{
				factor[factor_cnt++] = i;
				if(kb / i < a * k)
				{
					factor[factor_cnt++] = kb / i;
				}
			}
		}
		sort(factor, factor + factor_cnt, cmp);
		
		int fc = 0;
		for(int i = 0; i < factor_cnt; i++)
		{
			factor[fc ++] = factor[i];
			while(i < factor_cnt && factor[i] == factor[fc]) i++;
		}
		factor_cnt = fc;
		dfs(0, a * k, 0);
	}
	for(int i = 0; i < max_depth; i++)
		printf("%d ", ans[i]);
	return 0;
}
```
