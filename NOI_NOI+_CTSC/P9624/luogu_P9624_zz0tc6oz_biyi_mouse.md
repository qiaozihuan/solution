把答案分成两类，一种是往左走到 $x_i$ 然后上下走，一种是到 $x_i$ 后在到正半轴的某个 $x_j$，然后再上下走。

第一种好统计，维护一下 $x_i$ 左侧的纵坐标范围和正半轴的比较一下可以 $O(n)$。

对于第二种，贡献为 $2|x_i| + x_j + w$，其中这个 $w$ 是上下走的路程。考虑对于这个上下走的过程，令 $max_0, min_0$ 分别表示 $x_i$ 左侧的点的纵坐标范围，$max_1, min_1$ 为 $x_j$ 右侧点的纵坐标范围。令 $R = \max(max_0, max_1), L = \min(min_0, min_1)$。则 $w = R - L + \min(|R|, |L|)$。分别维护一下 $x_j + R - L + |R|$ 和 $x_j + R - L + |L|$。

维护方式比较复杂，考虑让 $i$ 从左往右，然后拆掉 $\max$ 和 $\min$ 用四个 set 维护。以下以维护第一种值为例。

$s1$ 维护 $max_1 - min_1 + |max_1| + x_j$，$s2$ 维护 $max_1 + |max_1| + x_j$，$s3$ 维护 $-min_1 + x_j$，$s4$ 维护 $x_j$。于是贡献就好计算了。

但当 $i$ 右移时，$max_0$ 可能变大 $min_0$ 可能变小，则 $s1$ 中的元素可能转到 $s2$ 或 $s3$ 或 $s4$，$s2$ 或 $s3$ 中的元素可能转到 $s4$。直接维护复杂度就爆炸了，但我们会发现在 $i$ 右移的过程中会被修改的 $j$ 是单调的，所以就好维护了。

另外，这样只统计了往 $x$ 轴负半轴走的情况，其它情况可以通过旋转坐标轴来便利实现。

写起来细节特别多，很容易写错一个坐标就 RE 了。

```cpp
#define int long long

const int N = 200010;
int T, n;
int maxv[N], minv[N];
struct Node { 
	int x, y; 
	bool operator < (const Node &t) const { return x < t.x || x == t.x && y < t.y; }
} p[N];
vector<Node> neg, pos; 

IL int cost(int maxv, int minv) {
	if (maxv < minv) return 0;
	return maxv - minv + min(abs(maxv), abs(minv));
}

IL int cover(int max0, int min0, int max1, int min1) {
	if (max1 > max0 && min1 < min0) return 1;
	else if (min1 < min0 && max1 <= max0) return 2;
	else if (max1 > max0 && min1 >= min0) return 3;
	else return 4;
}

LL calc() {
	neg.clear(), pos.clear();
	// for (int i = 0; i <= n + 10; i ++) maxv[i] = -INF, minv[i] = INF;
	for (int i = 1; i <= n; i ++)
		if (p[i].x < 0) neg.push_back(p[i]);
		else if (p[i].x > 0) pos.push_back(p[i]);
	int n1 = neg.size(), n2 = pos.size(); 
	if (!n1 && !n2) return 0;
	sort(neg.begin(), neg.end()); sort(pos.begin(), pos.end());
	pos.push_back({4 * (LL)INF, 0});

	if (!n1 && !n2) return 0;
	if (!n1) return INF;
	if (!n2) {
		int lmax = -INF, lmin = INF;
		LL res = INF;
		for (int i = 0; i < n1; i ++) {
			res = min(res, -neg[i].x + cost(lmax, lmin));
			lmax = max(lmax, neg[i].y); lmin = min(lmin, neg[i].y);
		}
		res = min(res, cost(lmax, lmin));
		return res;
	}

	maxv[n2] = -INF, minv[n2] = INF;
	for (int i = n2 - 1; i >= 0; i --) {
		maxv[i] = max(maxv[i + 1], pos[i].y); 
		minv[i] = min(minv[i + 1], pos[i].y); 
	}

	int lmax = -INF, lmin = INF, res = INF;
	for (int i = 0; i < n1; i ++) {
		res = min(res, abs(neg[i].x) + cost(max(maxv[0], lmax), min(minv[0], lmin)));
		lmax = max(lmax, neg[i].y), lmin = min(lmin, neg[i].y); 
	}
	res = min(res, cost(max(lmax, maxv[0]), min(lmin, minv[0])));

	multiset<int> s1, s2, s3; 
	int s4 = pos[n2 - 1].x; lmax = -INF, lmin = INF;
	res = min(res, -2ll * neg[0].x + pos[n2 - 1].x); 
	for (int i = 1; i < n2; i ++) s1.insert(maxv[i] - minv[i] + abs(maxv[i]) + pos[i - 1].x);
	if (s1.size()) res = min(res, -2ll * neg[0].x + (*s1.begin()));

	int l1 = n2, l2 = n2, llmax = -INF, llmin = INF;
	for (int i = 0; i < n1; i ++) {
		lmax = max(llmax, neg[i].y); lmin = min(llmin, neg[i].y);
		while (l1 > 1) {
			int t = cover(lmax, lmin, maxv[l1 - 1], minv[l1 - 1]);
			if (t == 1) break;
			l1 --;
			if (t != 4) s1.erase(s1.find(maxv[l1] - minv[l1] + abs(maxv[l1]) + pos[l1 - 1].x));
			if (t == 2) s2.insert(-minv[l1] + pos[l1 - 1].x);
			if (t == 3) s3.insert(maxv[l1] + abs(maxv[l1]) + pos[l1 - 1].x);
		}
		while (l2 > 1) {
			int t = cover(lmax, lmin, maxv[l2 - 1], minv[l2 - 1]);
			if (t != 4) break;
			int lt = cover(llmax, llmin, maxv[l2 - 1], minv[l2 - 1]); 
			l2 --;
			s4 = pos[l2 - 1].x;
			if (lt == 1) s1.erase(s1.find(maxv[l2] - minv[l2] + abs(maxv[l2]) + pos[l2 - 1].x));
			if (lt == 2) s2.erase(s2.find(-minv[l2] + pos[l2 - 1].x));
			if (lt == 3) s3.erase(s3.find(maxv[l2] + abs(maxv[l2]) + pos[l2 - 1].x));
		}
		int ld = (i == n1 - 1 ? 0 : -neg[i + 1].x); 
		if (s1.size()) res = min(res, 2ll * ld + (*s1.begin()));
		if (s2.size()) res = min(res, 2ll * ld + (*s2.begin()) + lmax + abs(lmax));
		if (s3.size()) res = min(res, 2ll * ld + (*s3.begin()) - lmin);
		res = min(res, 2ll * ld + lmax - lmin + abs(lmax) + s4);
		llmax = lmax, llmin = lmin;
		// assert(l2 >= l1);
	}

	s1.clear(), s2.clear(), s3.clear(); s4 = pos[n2 - 1].x, lmax = -INF, lmin = INF;
	l1 = n2, l2 = n2, llmax = -INF, llmin = INF;
	for (int i = 1; i < n2; i ++) s1.insert(maxv[i] - minv[i] + abs(minv[i]) + pos[i - 1].x);
	if (s1.size()) res = min(res, -2ll * neg[0].x + (*s1.begin()));

	for (int i = 0; i < n1; i ++) {
		lmax = max(llmax, neg[i].y); lmin = min(llmin, neg[i].y);
		while (l1 > 1) {
			int t = cover(lmax, lmin, maxv[l1 - 1], minv[l1 - 1]);
			if (t == 1) break;
			l1 --;
			if (t != 4) s1.erase(s1.find(maxv[l1] - minv[l1] + abs(minv[l1]) + pos[l1 - 1].x));
			if (t == 2) s2.insert(-minv[l1] + abs(minv[l1]) + pos[l1 - 1].x);
			if (t == 3) s3.insert(maxv[l1] + pos[l1 - 1].x);
		}
		while (l2 > 1) {
			int t = cover(lmax, lmin, maxv[l2 - 1], minv[l2 - 1]);
			if (t != 4) break;
			int lt = cover(llmax, llmin, maxv[l2 - 1], minv[l2 - 1]); 
			l2 --;
			s4 = pos[l2 - 1].x;
			if (lt == 1) s1.erase(s1.find(maxv[l2] - minv[l2] + abs(minv[l2]) + pos[l2 - 1].x));
			if (lt == 2) s2.erase(s2.find(-minv[l2] + abs(minv[l2]) + pos[l2 - 1].x));
			if (lt == 3) s3.erase(s3.find(maxv[l2] + pos[l2 - 1].x));
		}
		int ld = (i == n1 - 1 ? 0 : -neg[i + 1].x); 
		if (s1.size()) res = min(res, 2ll * ld + (*s1.begin()));
		if (s2.size()) res = min(res, 2ll * ld + (*s2.begin()) + lmax);
		if (s3.size()) res = min(res, 2ll * ld + (*s3.begin()) - lmin + abs(lmin));
		res = min(res, 2ll * ld + lmax - lmin + abs(lmin) + s4);
		llmax = lmax, llmin = lmin;
	}
	return res;
}

void solve() {
	n = read(); LL ans = 1e18;
	for (int i = 1; i <= n; i ++) p[i] = {read(), read()};
	ans = min(ans, calc());
	for (int i = 1; i <= n; i ++) p[i].x = -p[i].x;
	ans = min(ans, calc());
	for (int i = 1; i <= n; i ++) swap(p[i].x, p[i].y);
	ans = min(ans, calc());
	for (int i = 1; i <= n; i ++) p[i].x = -p[i].x;
	ans = min(ans, calc());
	printf("%lld\n", ans);
}

signed main() {
	T = read();
	while (T --) solve();
	return 0;
}
```
