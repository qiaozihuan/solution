## 题解：P5787 二分图 /【模板】线段树分治

线段树分治的思想是把一个区间 $[l,r]$ 划分成 $\log (r-l+1)$ 个区间。              

例如此题，可以把时间轴当做区间处理。              

第一步，划分区间。

可以使用普通线段树的递归处理。

代码：
```cpp
void I(int i, int l, int r, int tl, int tr) {
  if (tl <= l && r <= tr) {
    e[i].push_back({x, y});
  } else {
    int m = l + r >> 1;
    if (tl <= m) {
      I(i << 1, l, m, tl, tr);
    }
    if (tr > m) {
      I(i << 1 | 1, m + 1, r, tl, tr);
    }
  }
}

```
其中 `e` 为 `vector` 进行储存。

第二步，加入区间。

也就加入一条边。

二分图的判定可以使用带权并查集维护。           

1. 当一条边的两个端点已经在同理连通块内，则需要其到根节点距离的奇偶性不同。
2. 否则合并两个连通块，更新距离。

因为需要考虑到下一步为删除区间。

但是并查集不能使用路径压缩，不然删除时，会将多个节点的距离修改，导致时间退化。

所以只能使用按秩合并。

代码：
```cpp
for (E i : e[i]) {
		Pii x = R(i.x), y = R(i.y);
		if (x.first != y.first) {
			if (t[x.first] > t[y.first]) {
				swap(x.first, y.first);
			}
			f[x.first] = y.first, d[x.first] = x.second ^ y.second ^ 1;
			t[y.first] = max(t[y.first], t[x.first] + 1);
		} else {
			ans &= x.second ^ y.second;
		}
	}
```
第三步，删除区间。

由于不好直接删除一条边，可以转换成回滚掉更新的答案。         

所以需要使用一个数组存储更新前的答案以便回滚。         

为了方便，我直接把 `e` 数组变成回滚数组。

代码：
```cpp
for (E &i : e[i]) {
		Pii x = R(i.x), y = R(i.y);
		if (x.first != y.first) {
			if (t[x.first] > t[y.first]) {
				swap(x.first, y.first);
			}
			i = {x.first, y.first, t[y.first]};
			f[x.first] = y.first, d[x.first] = x.second ^ y.second ^ 1;
			t[y.first] = max(t[y.first], t[x.first] + 1);
		} else {
			ans &= x.second ^ y.second;
		}
	}
	if (l == r) {
		cout << (ans ? "Yes\n" : "No\n");
	} else {
		int m = l + r >> 1;
		C(i << 1, l, m, ans), C(i << 1 | 1, m + 1, r, ans);
	}
	for (E i : e[i]) {
		if (i.t) {
			f[i.x] = d[i.x] = 0;
			t[i.y] = i.t;
		}
	}
```

时间复杂度：

划分区间时，相当于线段树操作的区间加，时间为 $O(n\log n)$。           

对于每一条边，都会查询两次并查集，时间为 $O(n\log  n \log n)$。            

空间复杂度：

线段树本身需要 $O(n)$ 的空间，

由于每一条边都会划分成 $\log (r-l+1)$ 个区间，所以空间为 $O(n\log n)$。
