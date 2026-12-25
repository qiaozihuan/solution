事实上这是一道数学题，看了题解区大佬的题解后也是会了，写一篇题解详细讲一下......
## $Part 0$ 前置知识
### $Part$ $ 0.1$ 两平面向量是否有交点
求两个平面向量 $( \{ x_1, y_1 \}, \{x_2, y_2 \})$ 和 $( \{ x_3, y_3 \}, \{x_4, y_4 \})$ 是否有交点。

方便起见，记两个向量为 $（A, B）$ 和 $(C, D)$。

两个平面向量的充分必要条件就是，$A, B$ 在 $(C, D)$ 所在直线 两侧 而且 $C, D$ 在 $(A, B)$ 所在直线的两侧。

举例说明：分辨 $C$ 与直线 $AB$ 的位置关系，首先计算叉乘
$$\vec{AB} \times \vec{AC} = (x_1 - x_3) \times (y_2 - y_3) - (x_2 - x_3) \times (y_2 - y_3)$$
记这个值为 $x$
- $x > 0$，$C$ 在直线 $AB$ 一侧
- $x < 0$，$C$ 在直线 $AB$ 另一侧
- $x = 0$，$C$ 在直线 $AB$ 上

所以若 $C$ 和 $D$ 所求出的 $x$ 符号相反，则说明它们在 $AB$ 两侧。
### $Part$ $0.2$ 如何求一个点是否在多边形内
- 射线法，对于一个点，引一条不通过任何一个顶点的射线，若这条射线与多边形形成偶数个交点，那么此点在多边形外，否则在多边形中。

因为数据不是特别强，我们并不需要真的弄出一条射线使得不通过任何一个顶点，事实上，可以设一个无穷远的点 $(1, inf)$ 即可。
## $Part$ $1$ 找出图中的多边形
注意到 **两个栅栏只有在他们的端点才会相遇。每个栅栏在两个端点接触其他的两个栅栏。**，那么我们可以 $O(n ^ 2)$ 枚举每一个栅栏与哪个栅栏在端点相交，用一个标记记录这个栅栏是否已经属于某一个多边形。
### $Part$ $1.1$ 记录一个新的多边形
假如现在我们找到了一个不属于任何一个多边形的栅栏，那么就从这个栅栏开始构造新的多边形，每次找到与它顶点相连的栅栏，找到之后只需要求每个点引的射线与多边形的交点奇偶性并把这个栅栏的标记改为已属于一个多边形即可。这时候我们可以单写一个函数来找与它相连的栅栏。
### $Part$ $1.2$ 寻找与一个栅栏相连的栅栏
其实这个部分没有什么难的，有两个魔鬼细节需要注意。

我们每次寻找与之相连的栅栏需要找前一个栅栏的后一个端点，不然可能会出现一个栅栏后面接了两个不同的栅栏。那么这和时候需要注意如果一个栅栏的后一个端点和另一个不属于任何一个多边形的栅栏的后一个端点一样时，需要将另外一个栅栏翻转（方便之后的操作）
## $Part$ $2$ 判断一个多边形中的点的个数
一个很显然的点，就是 **在同一个多边形中的点，引的射线到与所有多边形的交点的奇偶性是一样的**，所以对于每个点，我们可以开一个数组记录其引的射线的所有多边形的交点的奇偶性
### $Part$ $2.1$ 求交点的奇偶性
在新建一个多边形的过程中，我们就可以求出它引的射线与当前边是否有交点，有的话奇偶性取反就好了。
### $Part$ $2.2$ 排序
这个排序是非常重要的，以为它并不是按照一个常规的方式排序，它按照对每个多边形的交点的奇偶性排序，因为
> 在同一个多边形中的点，引的射线到与所有多边形的交点的奇偶性是一样的

那么这道题就做完了
## $Part$ $3$ 代码
```cpp
#include <iostream>
#include <algorithm>
#include <array>
#define Pii pair<int, int>
using namespace std;
const int NR = 1010;
struct Node 
{
	bool flag;
	Pii p0, p1;
} a[NR];
struct Point
{
	Pii p;
	array<bool, NR> vis;
	bool operator < (const Point & pp) const { return vis < pp.vis; }
} p[NR];
int n, m, ans;
Pii operator - (const Pii &a, const Pii &b) { return {a.first - b.first, a.second - b.second}; } 
int operator * (const Pii &a, const Pii &b) 
{
	long long v = 1LL * a.first * b.second - 1LL * a.second * b.first;
	if (v > 0) return 1;
	else if (v == 0) return 0;
	else return -1;
}
bool is_Foc(Pii a, Pii b, Pii c, Pii d)
{
	return ((b - a) * (c - a)) * ((b - a) * (d - a)) < 0 &&
		     ((d - c) * (a - c)) * ((d - c) * (b - c)) < 0;
}

int find(int x)
{
    for (int i = 1; i <= n; i++)
	{
    	if (i == x) continue;
            if (a[x].p1 == a[i].p1 || a[x].p1 == a[i].p0)
			{
				if (a[x].p1 == a[i].p1) swap(a[i].p0, a[i].p1);
				return i;
			}
    }
    return 0;
}

void make_new(int s)
{
	for (int i = s; !a[i].flag; i = find(i))
	{
		a[i].flag = true;
		for (int j = 1; j <= m; j++)
			p[j].vis[s] ^= is_Foc(p[j].p, {1, 1e9}, a[i].p0, a[i].p1);
	}
//	cout << '\n';
}
int main()
{
	cin >> n >> m;
	for (int i = 1; i <= n; i++)
		cin >> a[i].p0.first >> a[i].p0.second >> a[i].p1.first >> a[i].p1.second;
	for (int i = 1; i <= m; i++)
		cin >> p[i].p.first >> p[i].p.second;
	int cnt = 0;
	for (int i = 1; i <= n; i++)
		if (!a[i].flag) make_new(i), cnt++;
//	cout << cnt << '\n';
	sort(p + 1, p + m + 1);
	int sum = 1;
	for (int i = 2; i <= m; i++)
	{
		if (p[i].vis == p[i - 1].vis) sum++; 
		else sum = 1;
		ans = max(ans, sum);
	}
//	for (int i = 1; i <= n; i++)
//	{
//		for (int j = 1; j <= m; j++)
//			cout << p[i].vis[j] << ' ';
//		cout << '\n';
//	}
	cout << ans << '\n';
	return 0;
}
```
