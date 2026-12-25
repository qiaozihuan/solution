## 题意

共 $n$ 头奶牛，分布在二维平面。

两只奶牛的曼哈顿距离不超过 $C$，即 $|X_i - x_i| + |Y_i - y_i| \leq C$。将两只奶牛合并入一个【群】。

如果两个群有同样的奶牛，那么合并两个【群】。

给定奶牛的位置和距离 $C$，确定【群】的数量和最大的【群】中的奶牛数量。

## 思路

看到这里，你们想到什么？

二维平面？最近点？最远点？很显然的思路，我们想到一种暴力数据结构 K-D Tree。

如果你不知道 K-D Tree 是什么，那么我推荐一下我的[博客](https://www.luogu.com.cn/article/pg2fiq96) /kk。

对于此题来说，具体操作如下：

1. 暴力建出 $n$ 个点的 K-D Tree。
2. 对于每一个点，我们进入树中查询，对于距离 $\le c$ 的点，我们使用并查集合并到一起。

主要部分：

```c++
void query (i64 u, i64 v) noexcept {
	if (!u) return;
	
	i64 d = Dis (u, v);
	if (d <= c) s[find (u)] = find (v);
	
	query (tree[u].ls, v), query (tree[u].rs, v);
}
```

这样的复杂度为 $O(n^2)$，并未发挥到 K-D Tree 的作用，所以我们需要加上剪枝函数。

剪枝 1：

如果左右子树内的**最小**值比 $c$ 小，说明子树内有需要更新的点，就继续递归。否则返回。

这个思路类似于[平面最近点对](https://www.luogu.com.cn/problem/P1429)。

于是，代码长这样：

```c++
inline i64 getmin (i64 x, i64 v) noexcept {
	i64 res = 0;
	if (tree[v].x < tree[x].l) res += tree[x].l - tree[v].x;
	if (tree[v].x > tree[x].r) res += tree[v].x - tree[x].r;
	if (tree[v].y < tree[x].d) res += tree[x].d - tree[v].y;
	if (tree[v].y > tree[x].u) res += tree[v].y - tree[x].u;
	return res;
}

void query (i64 u, i64 v) noexcept {
	if (!u) return;
	
	i64 d = Dis (u, v), lv = getmin (tree[u].ls, v), rv = getmin (tree[u].rs, v); /*查找的点到左右两边子树的最小值*/
	if (d <= c) s[find (u)] = find (v);
	
	if (lv <= c) query (tree[u].ls, v);
	if (rv <= c) query (tree[u].rs, v);
}
```

期望得分：86pts。

剪枝 2：

如果左右子树内的**最大**值都比 $c$ 小，那么说明整颗子树是可以合并到一起的。

直接取出子树内的点，暴力合并到一起，并打一个 Tag ，使得后面不需要再次遍历即可。

```c++
inline i64 getmin (i64 x, i64 v) noexcept {
		i64 res = 0;
		if (tree[v].x < tree[x].l) res += tree[x].l - tree[v].x;
		if (tree[v].x > tree[x].r) res += tree[v].x - tree[x].r;
		if (tree[v].y < tree[x].d) res += tree[x].d - tree[v].y;
		if (tree[v].y > tree[x].u) res += tree[v].y - tree[x].u;
		return res;
	}
	
	inline i64 getmax (i64 k, i64 v) noexcept {
		i64 l = tree[k].l, r = tree[k].r, u = tree[k].u, d = tree[k].d, x = tree[v].x, y = tree[v].y;
		return std::max ({std::abs (l - x) + std::abs (d - y), std::abs (l - x) + std::abs (u - y),
						  std::abs (r - x) + std::abs (d - y), std::abs (r - x) + std::abs (u - y)});
	}
	
	void query (i64 u, i64 v) noexcept {
		if (!u) return;
		
		i64 d = Dis (u, v), lv = getmin (tree[u].ls, v), rv = getmin (tree[u].rs, v);
		if (d <= c) s[find (u)] = find (v);
		
		if (vis[u]) return; /*子树内的点被合并到一起，没必要一个个合并*/
		
		if (getmax (u, v) /*子树内距离查找的点最远的点的距离*/ <= c) {
			num = 0; Get (u); i64 tv = find (v); /*暴力拿出来*/
			for (i32 i = 1; i <= num; i++)
				s[find (del[i])] = tv; /*直接合并*/
			vis[u] = 1; /*打上标记*/
			return;
		}
		
		if (lv <= c) query (tree[u].ls, v);
		if (rv <= c) query (tree[u].rs, v);
	}
```

期望得分：100pts。

****

最大的点跑了 $321ms$ 完全可过。

时间复杂度接近 $O(n\sqrt n)$ 但是并不是正确解法，应该可以被卡到 $O(n^2)$。

[Code](https://www.luogu.com.cn/record/194826508)
