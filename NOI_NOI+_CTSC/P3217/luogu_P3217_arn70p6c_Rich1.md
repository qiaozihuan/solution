#### ~~非正解~~
本来我想找个 vector 存每条线段的中点，找个 map 建立中点到以该点为中点的点对集合，遍历就完事。好吧，妥妥的近乎 $O(n^4)$ 的~~暴力~~。
### 正解
根据两条对角线**长度相等且互相平分**的四边形是矩形这个定理，刚才用中点为分类依据有问题，那就选择以**点与点连线的长度**为分类依据。

实际上，构造中点聚集在几个点的数据很容易（大家看中点坐标公式，分析一下其本质），但长度都相等的数据很难，所以除非人为，随机数据不可能卡掉。

#### 实现正解
首先枚举所有的连线，此时通过两个端点，可以算出我们需要的长度，中点坐标这些信息。

现在我们想让长度相同的连线靠在一起，中点相同的也靠在一起。考虑排序，控制小于号的返回值即可。

即第一关键字是**连线长度**，第二关键字是**中点横坐标**，第三关键字是**中点纵坐标**。

那么遍历所有边，每条边向后所有**长度相等且中点坐标相同**的连线均有可能更新答案。

#### 几点注意事项

1. 十年 OI 一场空，不开 long long 见祖宗（对应代码 flag1）。
2. 最好中点不除以 2，连线长度不开根号，避免浮点数带来的精度丢失（对应代码 flag2）。
3. 注意输出**非负整数**（对应代码 flag3）。
#### 疑问解答
Q：倒数第六行为什么是`ans = max(ans, (int)sqrt(t1 * t2));`？

A：$\sqrt{a} \times \sqrt{b} = \sqrt{a \times b}$ ，我在最后开根号的。

```cpp
//P3217 [HNOI2011] 数矩形
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef long double ldb;
#define int ll//flag1
#define double ldb
const int N = 1510;
int n;
struct point {
	int x, y;
} p[N];
struct line {
	point start, end, mid;//首，尾，中点
	int len;//长度的平方  flag2
	//第一关键字是长度，第二关键字是中点横坐标，第三关键字是中点纵坐标
	bool operator < (const line &b) const {//排序的小于号
		if(len != b.len) return len < b.len;
		if(mid.x != b.mid.x) return mid.x < b.mid.x;
		return mid.y < b.mid.y;
	}
} l[N * N >> 1];
int num;
int dis(point a, point b) {//算距离的平方  flag2
	return (a.x - b.x) * (a.x - b.x) + 
		   (a.y - b.y) * (a.y - b.y);
}
int ans;
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; ++i)
		cin >> p[i].x >> p[i].y;
	for(int i = 1; i <= n; ++i)//枚举每一条连线
	{
		for(int j = i + 1; j <= n; ++j)
		{
			l[++num].start = p[i];
			l[num].end = p[j];
			l[num].mid = {p[i].x + p[j].x, p[i].y + p[j].y};//flag2
			l[num].len = dis(p[i], p[j]);
		}
	}
	sort(l + 1, l + num + 1);//排序
	for(int i = 1; i <= num; ++i)
	{
		for(int j = i + 1; true; ++j)
		{
			//排过序保证单调了，直接break就好
			if(l[j].len != l[i].len) break;//长度不等不行
			if(l[j].mid.x != l[i].mid.x) break;//中点横坐标不等不行
			if(l[j].mid.y != l[i].mid.y) break;//中点纵坐标不等也不行
			double t1 = dis(l[i].start, l[j].start);//大家画图理解
			double t2 = dis(l[i].start, l[j].end);
			ans = max(ans, (int)sqrt(t1 * t2));//flag3
		}
	}
	cout << ans;
	return 0;
}
```
部分神犇嫌弃速度慢，可以采用 fread 快读（优化一半的时间），将不等号改写成异或等卡常措施。为了可读性，本蒟蒻就不再演示和带坏众人了。

放在最后的是，这是本蒟蒻的第**一**篇题解，缺点望众人海涵并指出。有疑问请在评论区提出。
