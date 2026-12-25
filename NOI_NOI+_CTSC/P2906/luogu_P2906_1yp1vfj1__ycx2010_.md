### 思路

首先将曼哈顿距离换成切比雪夫距离，原来坐标系上的点 $(x,y)$，换成 $(x+y,x-y)$，距离计算公式为 $\max(x_1 - x_2,y_1 - y_2)$。

然后将所有的点按照横坐标为第一关键字，纵坐标为第二关键字排序，使用双指针，当指针 $i$ 指在某个点时，指针 $j$ 指在最左边的满足 $|x_i - x_j|\leq C$ 的点上。

记录一个 multiset 维护 $[j,i)$ 之间的所有点的纵坐标。

每次将 $i$ 与 multiset 中纵坐标比它大的最接近它的点及纵坐标比它小的最接近它的点应并查集连接。

于是就可以用并查集解决了。

### 代码

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
using namespace std;

const int N = 1e5 + 10;
int p[N];

int find(int x) {return p[x] == x ? x : p[x] = find(p[x]);}

void merge(int x, int y) {
	x = find(x), y = find(y);
	if (x == y) return;
	p[x] = y;
}

int main() {
	int n, c;
	scanf("%d%d", &n, &c);
	vector<pair<int, int>> v;
	for (int i = 1; i <= n; i ++ ) p[i] = i;
	for (int i = 0; i < n; i ++ ) {
        int x, y;
		scanf("%d%d", &x, &y);
		v.push_back({x + y, x - y});
	}
	sort(v.begin(), v.end());
	multiset<pair<int, int>> s;
	for (int i = 0, j = 0; i < n; i ++ ) {
		while (j < i && v[i].fi - v[j].fi > c) {
			s.erase(s.find({v[j].se, j}));
			j ++ ;
		}
        if (s.size()) {
            auto it = s.lower_bound({v[i].se, i});
            if (it != s.end() && abs((*it).fi - v[i].se) <= c) merge(i + 1, (*it).se + 1);
            if (it != s.begin()) {
                -- it;
                if (abs((*it).fi - v[i].se) <= c) merge(i + 1, (*it).se + 1);
            }
        }
        s.insert({v[i].se, i});
	}
	int ans = 0, cnt = 0;
	vector<int> w(n + 1);
	for (int i = 1; i <= n; i ++ ) w[find(i)] ++ ;
	for (int i = 1; i <= n; i ++ ) {
		if (find(i) == i) {
			ans = max(ans, w[i]);
			cnt ++ ;
		}
	}
	printf("%d %d", cnt, ans);
	return 0;
}

```
