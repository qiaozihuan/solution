# P7153 [USACO20DEC] Square Pasture G-题解

模拟赛遇到的题目。

![](https://cdn.luogu.com.cn/upload/image_hosting/yqabql7q.png)

这太同梯度了！


## 简要题意

给定 $N$ 头奶牛在二维平面上的坐标 $(x_i, y_i)$，每个 $x_i$、$y_i$ 都互不相同。现在 Farmer John 想要在平面上画一个**边与坐标轴平行的正方形围栏**，这个正方形可以选取任意边长、任意位置（允许坐标为负），要求正方形内部（包括边界）所包含的奶牛形成一个子集。问：通过选择不同的正方形，能得到多少个不同的奶牛子集（包括空集）？

## 题目分析
### 问题的转化
我们其实在数：有多少个不同的子集，存在一个正方形能正好包住这些牛。暴力枚举子集显然不可，考虑枚举正方形。对于每个子集，只考虑包含这些点的最小的正方形，这样就不会多算。

枚举矩形的方法可以先做做[这个题目](https://www.luogu.com.cn/problem/P8783)。

如果要枚举正方形，正方形的特征有什么？边长和位置。

一个经典的 trick 是，我们考虑通过枚举固定枚举正方形最左的点，并且不断扩展最右的点。这样，我们既能确定当前正方形框架的边长，也可以确定它的位置。

当然，我们应当先对所有点按 $x$ 进行排序，我们考虑通过枚举固定正方形最左的点，并且不断扩展最右的点，这样确定了正方形的边长 `len` 为横坐标之差。

那本身这两个点作为左右边界时，这个正方形合不合法？我们就关注这两个点的纵坐标，如果两个端点的纵向差大于 `len`，则无法在该宽度下形成正方形包住两端点。

到了这里，你可能会疑惑，为什么这样枚举左右边，枚举正方形，和所有牛子集有什么关系？

枚举所有牛子集，就是枚举所有任何能包住每个牛子集的正方形，因为排完序后，对于固定的左右边界，只要我们枚举所有可能的下边界，并保证正方形能够包住该区间内的所有牛，那我们就枚举完了所有横坐标在 $[x_L, x_R]$ 中的正方形牛子集。

遍历了所有 $(i, j)$ 组合（即所有左右边界），对应每个 $(i,j)$ 又枚举了所有可能的下边界，这就覆盖了所有可能的 $[x_L, x_R] × [y_L, y_R]$ 组合。

每一个可能包住某些牛的正方形，在这三层循环 $(i, j, k)$ 中都会出现一次。这样事实上也就是去掉了一维，把二维问题转化为了一维问题。

### 由正方形到子集的枚举
我们考虑下面这幅图，其中黄色是枚举到的左右点：

![](https://cdn.luogu.com.cn/upload/image_hosting/vj4l2v9y.png)

我们要考虑枚举一个"最下面的点"（图中的绿色点），我们先判断它合不合法（我们钦定它代表的正方形一定要包括左右边界），然后：

我们终归是要考虑子集的，由这幅图可以发现，上下边界均是浮动的，因为下方的点已经固定，我们考虑通过上边界，来确定不同的奶牛子集。

### 上边界的处理
如何枚举所有可能的上边界，从而一一对应不同的牛子集呢？我们考虑求出上边界的范围。 

设当前在 $x$ 轴方向固定了左右边界对应的点集，统计出了这些点的所有 $y$ 坐标并排序为：  
$$
a_1 < a_2 < \cdots < a_{cnt}\,.
$$  
令下边界取 $a_k$，此时正方形的几何上边界最小也要达到两端点中最高牛的 $y$ 坐标：
$$
y_{\max} = \max(y_i, y_j)\,,
$$  
否则连最高那头牛都包不进来；同时几何上边界不能超过： 
$$
y_{\mathrm{down}} + \mathrm{len} = a_k + (x_j - x_i)\,,
$$  
否则就违背了正方形边长恰为 $x_j - x_i$ 的要求。

因此，对于固定的 $k$，所有合法的上边界 $y_{\mathrm{up}}$ 都必须满足：
$$
\max\bigl(a_{k-1} + \mathrm{len} + 1,\;y_{\max}\bigr)\;\le\;y_{\mathrm{up}}\;\le\;a_k + \mathrm{len}\,,
$$
其中  
- 下界取 $\max(a_{k-1}+\mathrm{len}+1,\,y_{\max})$ 是为了避免和前一个下边界（$a_{k-1}$）所统计的上边界重复；  
- 上界取 $a_k+\mathrm{len}$ 则保证了正方形的边长不变。  

在已排序的数组 $a$ 上，我们可以用二分来快速找到这两个端点在数组中的索引，记作：  
$$
\text{upmn}=\max\bigl(\,\mathrm{lower\_bound}(a,\,\max(a_{k-1}+\mathrm{len}+1,\,y_{\max})),\;1\bigr),\quad
\text{upmx}=\mathrm{upper\_bound}(a,\,a_k+\mathrm{len})-1.
$$  
那么索引区间 $[\text{upmn},\text{upmx}]$ 中的每一个值，都对应一个不同的上边界 $a_t$，从而生成一个不同的正方形，也就对应一个不同的牛子集。该下边界 $a_k$ 一共贡献了 $\max(0,\;\text{upmx}-\text{upmn}+1)$ 种子集。

重复这一过程，对所有 $(i,j)$ 枚举的左右边界，以及所有 $k$ 枚举的下边界，累加贡献数，即可统计出去重前的总数。

### 答案的统计
需要交换横纵坐标，再跑一次。因为每个完美对称的正方形（上下边界恰好相距 $len$，且落在牛点坐标上）在以 $x$ 枚举和以 $y$ 枚举两次统计中都会被重复计数一次，我们用一个额外计数 `sam` 记录这类情况，最终答案为  
$$
\text{ans} - \frac{\text{sam}}{2} + 1.
$$  
其中，空集也算作一种子集。

## 代码实现

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define db double
#define pii pair<int,int>
#define mp make_pair
#define fi first
#define se second
const int N = 210;
int n;
struct node
{
	int x, y;

} p[N];
bool operator< (node a, node b)
{
	return a.x < b.x;
}
int a[N], cnt;
int ans, sam;

void solve()
{
	for (int i = 1; i <= n; i++)
	{
		int cnt = 0;
		a[0]=-0x3f3f3f3f;
		for (int j = i; j <= n; j++)
		{
			a[++cnt] = p[j].y;
			int len = p[j].x - p[i].x;
			if (len < abs(p[j].y - p[i].y)) continue;
			sort(a + 1, a + cnt + 1);
			int ymx = max(p[j].y, p[i].y);
			int ymn = min(p[j].y, p[i].y);
			for (int k = 1; k <= cnt; k++)
			{
				if (a[k] > ymn || a[k] + len < ymx) continue;
				//最矮的那头牛在正方形外面
				//正方形太矮，连最高的牛都包不住
				int upmx = upper_bound(a + 1, a + cnt + 1, a[k] + len) - a - 1;
				int upmn;
				if (a[k - 1] + len + 1 >= ymx) upmn = upper_bound(a + 1, a + cnt + 1, a[k - 1] + len + 1) - a - 1;
				else upmn = upper_bound(a + 1, a + cnt + 1, ymx) - a - 1;
				ans += upmx - upmn + 1;
				if (a[upmx] - a[k] == len) sam++;
			}
		}
	}
	// 这里有离散化的思想
}


int main()
{
	cin >> n;
	for (int i = 1; i <= n; i++)
	{
		cin >> p[i].x >> p[i].y;
	}
	sort(p + 1, p + n + 1);
	solve();
	for (int i = 1; i <= n; i++)
	{
		swap(p[i].x, p[i].y);
	}
	sort(p + 1, p + n + 1);
	solve();
	cout << ans - sam / 2 + 1 << endl;
	return 0;
}
```
