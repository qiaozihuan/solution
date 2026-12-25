提供一种不用图论建模的做法！

不过操作次数相对较劣，最坏是 $2nm$ 的。

由于数据范围，我们不难发现限制是 $2nm$，而旋转、平移操作又是可逆的，因此考虑构造一种中间状态 $I$，从初始网格 $S$ 到终止网格 $T$ 的变化将被可化为 $S \to I \to T$，而由于操作可逆，因此我们只需要找到 $S \to I$ 的方法，$I \to T$ 转化为 $T \to I$ 然后稍加修改操作即可。

如何做呢？我们不妨将所有网格都构造成类似样例图中网格 B 中的模样，因为它看起来就很标准。

具体的，我们先将空白格子移动到左上角（或者左上角的下面一个格子），然后我们要考虑将空白格子往右移动，分类讨论空白格子右边的格子上的字符：

1. `<`，此时直接向右移动即可。
2. `n`，我们如果硬要向右移动，那么会导致所处行数增加，可能会导致中间空出来一些没有处理。但是……

可以证明，当字符为 `n` 时直接向右移动是可以的！

![](https://cdn.luogu.com.cn/upload/image_hosting/poja9lk7.webp)

上图中黑色的线段是我们在 2 中连续向右移动所移动形成的积木，红色的部分是可以依据此推断出一定存在的积木。

我们发现，如果我们硬向右移动，也能保证第一行的这一个位置是横着放的，因此直接向右移动是对的！但是这个时候还要分讨字符是 `u` 的情况，此时向上移动即可，具体证明就是说，我们将类似这样的结构称为下坡结构（也即我们能保证后面的若干列是下坡的结构），无论如何向右移动，不会将下坡结构变为非下坡结构，因此始终合法。

而我们移动到最右边以后，要么在第一行，要么在第二行，读者不妨自证，在第一行就向下移动，在第二行就不动。

分类讨论可以证明始终是下坡结构，来回填即可。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
using un = unsigned;
using ll = long long;
using ull = unsigned long long;
using db = double;
using ldb = long double;
using lll = __int128;
using ulll = unsigned __int128;

const int N = 2005;
int n, m, flag, cnt;
#define pii pair<int, int>
#define x first
#define y second
pii o;
char ch[N][N], tch[N][N];
pii p[N][N];
string ans1, ans2, ans;

void move(string &s, char c, bool f) {
	pii tp, np;
	if (c == 'U') tp = { o.x - 1, o.y };
	else if (c == 'D') tp = { o.x + 1, o.y };
	else if (c == 'L') tp = { o.x, o.y - 1 };
	else tp = { o.x, o.y + 1 };
	np = p[tp.x][tp.y];
	if (!f) s += c;
	else {
		char nc;
		if (np.x == tp.x - 1) nc = 'D';
		if (np.x == tp.x + 1) nc = 'U';
		if (np.y == tp.y - 1) nc = 'R';
		if (np.y == tp.y + 1) nc = 'L';
		s += nc;
	}
	swap(o, p[tp.x][tp.y]);
}

void solve(int n, int m, string &s, bool f) {
	for (int i = 1; i <= n; ++i)
		for (int j = 1; j <= m; ++j)
			cin >> ch[i][j];
	if (n < m) {
		flag = 1;
		for (int i = 1; i <= n; ++i)
			for (int j = 1; j <= m; ++j)
				tch[i][j] = ch[i][j];
		swap(n, m);
		for (int i = 1; i <= n; ++i) {
			for (int j = 1; j <= m; ++j) {
				ch[i][j] = tch[j][i];
				if (ch[i][j] == 'n') ch[i][j] = '<';
				else if (ch[i][j] == 'u') ch[i][j] = '>';
				else if (ch[i][j] == '<') ch[i][j] = 'n';
				else if (ch[i][j] == '>') ch[i][j] = 'u';
			}
		}
	}
	for (int i = 1; i <= n; ++i) {
		for (int j = 1; j <= m; ++j) {
			if (ch[i][j] == 'o') o = { i, j };
			else if (ch[i][j] == 'n') p[i][j] = { i + 1, j };
			else if (ch[i][j] == 'u') p[i][j] = { i - 1, j };
			else if (ch[i][j] == '<') p[i][j] = { i, j + 1 };
			else if (ch[i][j] == '>') p[i][j] = { i, j - 1 };
		}
	}
	while (o.x != 1) move(s, 'U', f);
	while (o.y != 1) move(s, 'L', f);
	while (o.x != n) {
		int bx = o.x;
		while (o.y != m) move(s, 'R', f);
		if (bx == o.x) move(s, 'D', f);
		while (o.y != 1) move(s, 'L', f);
		if (bx + 1 == o.x) move(s, 'D', f);
	}
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> m;
	solve(n, m, ans1, 0), solve(n, m, ans2, 1);
	reverse(ans2.begin(), ans2.end());
	ans = ans1 + ans2;
	if (flag) {
		for (char &ch : ans)
			if (ch == 'L') ch = 'U';
			else if (ch == 'R') ch = 'D';
			else if (ch == 'U') ch = 'L';
			else ch = 'R';
	}
	cout << ans;
	return 0;
}
```
:::
