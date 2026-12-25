扫描线经典题。

## 做法分析

这里求的是曼哈顿距离内最大覆盖权值，当然我们可以把曼哈顿距离理解成覆盖区间是一个斜着 $45^\circ$ 的正方形，然后转 $45^\circ$ 做扫描线。

这里介绍一种转换的方法。

考虑转化一下曼哈顿距离，对于 $(x_1, y_1) \to (x_2, y_2)$ 的距离，设 $dx = x_1 - x_2, dy = y_1 - y_2$，可以推：

$$
\begin{aligned}dis &= |dx| + |dy|  \\    &= \max(-dx, dx) + \max(-dy, dy)  \\     &= \max(-dx-dy, -dx+dy, dx-dy, dx+dy) \\    &= \max(|dx + dy|, |dx - dy|)  \\    &= \max(|(x_1 - y_1) - (x_2 - y_2)|, |(x_1 + y_1) - (x_2 + y_2)|)\end{aligned}
$$

注意到我们把曼哈顿距离的计算形式变换成了**比切雪夫距离**的计算形式。那么，在新的坐标系中，我们另 $(x-y, x+y)$ 表示 $(x, y)$，则问题就转化成了在平面直角坐标中找一个坐标，使得**比切雪夫距离小于等于 $k$ 的范围中权值之和最大**。

#### 这个是一个经典 trick，曼哈顿距离与比切雪夫距离相互转换。

画一下图我们就能发现，每一个转化后的点 $(u, v)$，如果选定的点能够覆盖到这个点，当且仅当选定的点的坐标在区间 $[(u - k, v - k), (u + k, v + k)]$ 中。

我们再转化一下，对于每一个点 $(u, v)$，可以转化成一个区间 $[(u, v), (u + 2k, v + 2k)]$，权值为自身权值，求选定的点在某个坐标时，其权值之和最大时多少，即为原题答案。

这样，题目就转化成了 P1502，扫描线板子了。

::::success[AC CODE]
```cpp
#include<iostream>
#include<algorithm>
using namespace std;
const int N = 6e6+5;
struct node
{
	int x, y, val;
}a[N];
struct Segment
{
	int x, y1, y2, val;
}seg[N];
class sgt
{
	struct node
	{
		int maxx, tag;
	}tree[N << 2];
	int lson(int id)
	{
		return id << 1;
	}
	int rson(int id)
	{
		return (id << 1) | 1;
	}
	void push_up(int id)
	{
		tree[id].maxx = max(tree[lson(id)].maxx, tree[rson(id)].maxx);
	}
	void addtag(int id, int d)
	{
		tree[id].maxx += d;
		tree[id].tag += d;
	}
	void push_down(int id)
	{
		if(tree[id].tag == 0)
			return;
		addtag(lson(id), tree[id].tag);
		addtag(rson(id), tree[id].tag);
		tree[id].tag = 0;
	}
public:
	void update(int id, int pl, int pr, int x, int y, int d)
	{
		if(x <= pl && pr <= y)
		{
			addtag(id, d);
			return;
		}
		push_down(id);
		int mid = pl + pr >> 1;
		if(x <= mid)
			update(lson(id), pl, mid, x, y, d);
		if(mid + 1 <= y)
			update(rson(id), mid+1, pr, x, y, d);
		push_up(id);
	}
	int query()
	{
		return tree[1].maxx;
	}
}T;
int main()
{
	int n, k, i, x, y, z, ans=0;
	cin >> n >> k;
	for(i = 1; i <= n; i++)
	{
		cin >> z >> x >> y;
		a[i].x = x - y + 2e6;
		a[i].y = x + y;
		a[i].val = z;
	}
	k *= 2;
	for(i = 1; i <= n; i++)
	{
		seg[i * 2 - 1] = (Segment){a[i].x, a[i].y, a[i].y + k, a[i].val};
		seg[i * 2] = (Segment){a[i].x + k, a[i].y, a[i].y + k, -a[i].val};
	}
	sort(seg+1, seg+1+n+n, [](Segment x, Segment y){
		if(x.x != y.x)
			return x.x < y.x;
		return x.val > y.val;
	});
	for(i = 1; i <= n + n; i++)
	{
		T.update(1, 0, 6e6, seg[i].y1, seg[i].y2, seg[i].val);
		ans = max(ans, T.query());
	}
	cout << ans;
	return 0;
}
``````
::::
