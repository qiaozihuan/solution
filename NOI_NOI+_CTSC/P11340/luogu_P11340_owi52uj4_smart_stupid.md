某次友谊赛考了这道题，然后我们发现这道题之前考过几乎一样的弱化版。

如果在某个场地中，$i$ 比 $j$ 强，在另一个场地中，$j$ 比 $k$ 强，那么 $i$ 就一定可以通过某种方式打败 $k$。

![](https://cdn.luogu.com.cn/upload/image_hosting/sgxy7bow.png)

如图，红色是 $i$，绿色是 $j$，蓝色是 $k$，那么在第一个场地中，$i$ 一定可以通过某种方式打败所有黄线后的人。由于在第三个场地中，所有黄线及以后的人数量和第一个场地中所有黄线及以后的人数量相等，所以一定有一个人，在第三个场地中为黄线及以后，在第一个场地中为黄线及以前。

所以对于每一个人，我们求出一个区间 $[i,j]$ 为他在三个场地中最靠前排名和最靠后排名，然后问题转化成能否有若干个区间并在一起使得这些区间包含 $1$ 到 $x$，这个可以使用线段树实现，一种实现方法为对于每一个区间，往线段树上 $[i,j - 1]$ 区间加 $1$，然后线段树二分判断 $[1,x-1]$ 是否有 $0$，后面的部分可以每一次 $[x,n]$ 区间加 $1$，然后判断整棵线段树有没有 $0$。每一次修改只会修改 $O(1)$ 个区间，所以复杂度为 $O(N\log N)$。

我的代码很长，一共 2.2k。

```

int n, q, a[4][100100];
int idx[4][100100];
struct node{
	int l, r, minn, tag;
} t[400100];
void pushtag(int p) {
	if (t[p].l < t[p].r) {
		t[p * 2].minn += t[p].tag, t[p * 2].tag += t[p].tag;
		t[p * 2 + 1].minn += t[p].tag, t[p * 2 + 1].tag += t[p].tag;
	}
	t[p].tag = 0;
}
void maketree(int l, int r, int p) {
	t[p].l = l, t[p].r = r;
	if (l < r) {
		int mid = (l + r) / 2;
		maketree(l, mid, p * 2);
		maketree(mid + 1, r, p * 2 + 1);
	}
}
void add(int l, int r, int x, int p) {
	if (t[p].tag) pushtag(p);
	if (l <= t[p].l && t[p].r <= r) {
		t[p].minn += x, t[p].tag += x;
		return;
	}
	if (l > t[p].r || r < t[p].l) return;
	add(l, r, x, p * 2);
	add(l, r, x, p * 2 + 1);
	t[p].minn = min(t[p * 2].minn, t[p * 2 + 1].minn);
}
pair<int, int> getrange(int i) {
	int minn = min({idx[1][i], idx[2][i], idx[3][i]});
	int maxx = max({idx[1][i], idx[2][i], idx[3][i]});
	return {minn, maxx};
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= 3; i++) {
		for (int j = 1; j <= n; j++) {
			cin >> a[i][j];
			idx[i][a[i][j]] = j;
		}
	}
	maketree(1, n, 1);
	for (int i = 1; i <= n; i++) {
		pair<int, int> temp = getrange(i);
		if (temp.first < temp.second) {
			add(temp.first, temp.second - 1, 1, 1);
		}
	}
	while (q--) {
		int op;
		cin >> op;
		if (op == 1) {
			int x;
			cin >> x;
			add(min({idx[1][x], idx[2][x], idx[3][x]}), n, 1, 1);
			if (t[1].minn > 0) cout << "DA\n";
			else cout << "NE\n";
			add(min({idx[1][x], idx[2][x], idx[3][x]}), n, -1, 1);
		}
		else {
			int p, a, b;
			cin >> p >> a >> b;
			pair<int, int> temp = getrange(a);
			if (temp.first < temp.second) add(temp.first, temp.second - 1, -1, 1);
			temp = getrange(b);
			if (temp.first < temp.second) add(temp.first, temp.second - 1, -1, 1);
			
			swap(idx[p][a], idx[p][b]);
			
			temp = getrange(a);
			if (temp.first < temp.second) add(temp.first, temp.second - 1, 1, 1);
			temp = getrange(b);
			if (temp.first < temp.second) add(temp.first, temp.second - 1, 1, 1);
		}
	}
	return 0;
}
```
