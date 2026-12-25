# P3566 [POI2014] KLO-Bricks 题解
## 题意
[题目传送门](https://www.luogu.com.cn/problem/P3566)

给定一些砖块和他们的数量，求把所有砖块排成一排，且相邻两砖块两两不同的任意一个合法方案。其中，一行的头和尾已经确定。
## 思路
用贪心策略，每次先取数量最多的那种砖块。

可是要是最后一个砖块与倒数第二个重合了呢？

于是，在有两种相同数量砖块的前提下，优先选与最后一个给定砖块种类相同的那种砖块。

要是在这种情况下都不合法，就直接结束了。

所以考虑使用优先队列。

每次都取前两个，若第一个不行就取第二个。$ans_{sum}=ans_{sum-1}$ 的情况最后再判。
## 代码
```cpp
#include <cstdio>
#include <queue>
using namespace std;
int k, P, Q, x, sum;
int ans[1000001];
struct node {
	int col, num;
	bool operator < (const node &a) const {
		if (num == a.num) return a.col == Q; // 与最后一个颜色相同的优先选
		return num < a.num; // 数量多的优先选
	}
};
int main() {
	scanf("%d%d%d", &k, &P, &Q);
	if (k == 1) // 一定要特判！
		return scanf("%d", &x),
			   printf("%d", x == 1 && P == 1 && Q == 1), 0;
	priority_queue <node> q;
	for (int i = 1; i <= k; i++) {
		scanf("%d", &x);
		sum += x; // 求总和
		if (i == P) x--; // 用掉了一个
		if (i == Q) x--; // 用掉了一个
		if (x < 0) // 没有足够砖块，肯定不行
			return printf("0"), 0;
		if (x) q.push({i, x});
	}
	ans[1] = P, ans[sum] = Q;
	for (int i = 2; i < sum; i++) {
		node x = {0, 0};
		node y = {0, 0};
		if (!q.empty())
			x = q.top(),
			q.pop();
		if (!q.empty())
			y = q.top(),
			q.pop();
		if (x.col == ans[i - 1]) { // 第一个不合法
			if (!y.num) // 只有一种砖块了，不行
				return printf("0"), 0;
			ans[i] = y.col, y.num--; // 用砖块
		} else {
			if (!x.num)
				return printf("0"), 0;
			ans[i] = x.col, x.num--;
		}
		if (x.num) q.push(x); // 重新进队列
		if (y.num) q.push(y); // 重新进队列
	}
	if (ans[sum - 1] == ans[sum])
		return printf("0"), 0; // 特判
	for (int i = 1; i < sum; i++)
		printf("%d ", ans[i]);
	printf("%d", ans[sum]); // 坑输出格式
	return 0;
}
```
