其实个人感觉这关思路不难，难在代码实现。

---

**首先**，联系[这一道题](https://www.luogu.com.cn/problem/P1884)，我们先把所有方格坐标离散化了。

```cpp
sort(cx + 1, cx + totx + 1);
sort(cy + 1, cy + toty + 1);
cntx = unique(cx + 1, cx + totx + 1) - cx - 1;
cnty = unique(cy + 1, cy + toty + 1) - cy - 1;
memset(d, 0, sizeof(d));
for (ll i = 1; i <= n; i++) {
	ll x1 = lower_bound(cx + 1, cx + cntx + 1, X[i]) - cx;
	ll x2 = lower_bound(cx + 1, cx + cntx + 1, X[i] + C[i]) - cx;
	ll y1 = lower_bound(cy + 1, cy + cnty + 1, Y[i]) - cy;
	ll y2 = lower_bound(cy + 1, cy + cnty + 1, Y[i] + C[i]) - cy;
}
```

不同的是，本题外侧空白也能走，所以想到再加一个超大的方格。

```cpp
cx[++totx] = -1;
cx[++totx] = 10001;
cy[++toty] = -1;
cy[++toty] = 10001;
```

**其次**，想想如何在离散化的格子内判断相邻的格子是否要越过边界。这里我想的方法是用差分+前缀给每个格子加一个**随机值**。若两个格子的累加值相等，就认为之间无边框；否则就是有边框的（似乎是哈希的思想？）。

```cpp
mt19937_64 rng(12345);
int main() {
	cin >> n;
	for (ll i = 1; i <= n; i++) {
		r[i] = rng();
	}
    //此处省略一万字
    for (ll i = 1; i <= n; i++) {
		ull a = r[i]; //随机值
		ll x1 = lower_bound(cx + 1, cx + cntx + 1, X[i]) - cx;
		ll x2 = lower_bound(cx + 1, cx + cntx + 1, X[i] + C[i]) - cx;
		ll y1 = lower_bound(cy + 1, cy + cnty + 1, Y[i]) - cy;
		ll y2 = lower_bound(cy + 1, cy + cnty + 1, Y[i] + C[i]) - cy;
		d[x1][y1] += a; //差分
		d[x1][y2] -= a;
		d[x2][y1] -= a;
		d[x2][y2] += a;
	}
    memset(v, 0, sizeof(v));
	for (ll i = 1; i <= cntx; i++) { //前缀和
		for (ll j = 1; j <= cnty; j++) {
			v[i][j] = d[i][j] + v[i - 1][j] + v[i][j - 1] - v[i - 1][j - 1];
		}
	}
```

**然后**，顺便求出起点和终点对应离散化后的哪个格子。分别二分一下横坐标和纵坐标就可以了。

```cpp
ll si = upper_bound(cx + 1, cx + cntx + 1, sx) - cx - 1;
ll sj = upper_bound(cy + 1, cy + cnty + 1, sy) - cy - 1;
ll ti = upper_bound(cx + 1, cx + cntx + 1, tx) - cx - 1;
ll tj = upper_bound(cy + 1, cy + cnty + 1, ty) - cy - 1;
```

**最后**，有了起点终点，再跑一遍最短路即可。此处直接广搜即可。

```cpp
while (!q.empty()) {
	P u = q.front();
	q.pop_front();
	if (u.x == ti && u.y == tj) {
		cout << dis[u.x][u.y] << endl;
	    return 0;
	}
	for (ll k = 0; k < 4; k++) {
		ll ni = u.x + dx[k], nj = u.y + dy[k];
		if (ni >= 1 && ni < cntx && nj >= 1 && nj < cnty && dis[ni][nj] == -1) {
			P next;
			next.x = ni;
			next.y = nj;
			if (v[u.x][u.y] == v[ni][nj]) {
				dis[ni][nj] = dis[u.x][u.y];
				q.push_front(next);
			} else {
				dis[ni][nj] = dis[u.x][u.y] + 1;
				q.push_back(next);
			}
		}
	}
}
```

这里基本就做完了。其它部分和其它题解是差不多的，只有判断联通的部分使用了随机化（并且速度还蛮快的）。
