分析一下，若 $(a, b)$ 为答案，对于任意 $(a', b')$ 则都应该有 $ax+by\ge a'x+b'y$。移向，钦定某些值的正负，可以得到：
- $y > 0, a < a'$ 则 $-\dfrac{x}{y}\ge \dfrac{b - b'}{a-a'}$。
- $y > 0, a > a'$ 则 $-\dfrac{x}{y}\le \dfrac{b - b'}{a - a'}$。

$y < 0$ 同理。这告诉我们对于 $y > 0$ 合法的一定满足右边的点和它的斜率最大值不超过 $s$，和左边的点斜率最小值不小于 $s$。自然的最优解显然只能在一个上凸壳上。同理，$y<0$ 最优解只能在一个下凸壳上。

于是问题变成在线维护两个凸壳，查询在上面二分即可。在线维护区间形成凸壳？这也太难了。注意首先因为只要求最大值，所以并不要求把完整的凸壳次序给建立出来，因此可以拆分成几个子区间的凸壳合并起来。线段树维护，每一个节点存放区间内的点形成的凸壳。当加入一个点后，计算对于所有以此为区间右端点的线段树节点上的凸壳。因为每个节点只会被计算一次，所以总共的时间复杂度是 $O(n\log^2 n)$ 的。每次查询就是找子区间，二分出答案，也是 $O(n\log^2 n)$ 的。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 4e5;
inline int decode(int x, long long lastans) {    
    return x ^ (lastans & 0x7fffffff);
}
inline int ls(int x) {
	return x * 2;
}
inline int rs(int x) {
	return x * 2 + 1;
}

struct node {
	int x, y;
	bool operator < (const node &other) const {
		if(x != other.x) return x < other.x;
		else return y > other.y;
	}
} dot[N + 10];

int sta[N + 10], top = 0;
vector <node> up[N * 4 + 10];
vector <node> bo[N * 4 + 10];
void push_up(int now, int s, int t) {
	vector <node> f;
	for(int i = s; i <= t; i++)
		f.push_back(dot[i]);
	sort(f.begin(), f.end());
	top = 0;
	for(int i = 0; i < f.size(); i++) {
		while(top > 1) {
			int t1 = sta[top];
			int t2 = sta[top - 1];
			if(1ll * (f[i].y - f[t1].y) * (f[i].x - f[t2].x)
			> 1ll * (f[i].y - f[t2].y) * (f[i].x - f[t1].x))
				top--;
			else break;
		}
		sta[++top] = i;
	}
	for(int i = 1; i <= top; i++) up[now].push_back(f[sta[i]]);
	top = 0;
	for(int i = 0; i < f.size(); i++) {
		while(top > 1) {
			int t1 = sta[top];
			int t2 = sta[top - 1];
			if(1ll * (f[i].y - f[t1].y) * (f[i].x - f[t2].x)
			< 1ll * (f[i].y - f[t2].y) * (f[i].x - f[t1].x))
				top--;
			else break;
		}
		sta[++top] = i;
	}
	for(int i = 1; i <= top; i++) bo[now].push_back(f[sta[i]]);
}
void ins(int pos, int s, int t, int now) {
	if(s == t) {
		push_up(now, s, t);
		return ;
	}
	int mid = (s + t) >> 1;
	if(pos <= mid) ins(pos, s, mid, ls(now));
	else ins(pos, mid + 1, t, rs(now));
	if(t == pos) push_up(now, s, t);
}
ll qry(int ql, int qr, int s, int t, int now, int x, int y) {
	if(ql <= s && t <= qr) {
		if(y > 0) {
			int L = 1, R = (int)up[now].size() - 1, pos = 0;
			while(L <= R) {
				int mid = (L + R) >> 1;
				if(1ll * y * (up[now][mid].y - up[now][mid - 1].y) >
				1ll * (-x) * (up[now][mid].x - up[now][mid - 1].x)) L = mid + 1, pos = mid;
				else R = mid - 1;
			}
			return max(1ll * x * up[now][0].x + 1ll * y * up[now][0].y,
			1ll * x * up[now][pos].x + 1ll * y * up[now][pos].y);
		}
		else if(y < 0) {
			int L = 1, R = bo[now].size() - 1, pos = 0;
			while(L <= R) {
				int mid = (L + R) >> 1;
				if(1ll * y * (bo[now][mid].y - bo[now][mid - 1].y) >=
				1ll * (-x) * (bo[now][mid].x - bo[now][mid - 1].x)) L = mid + 1, pos = mid;
				else R = mid - 1;
			}
			return max(1ll * x * bo[now][0].x + 1ll * y * bo[now][0].y,
			1ll * x * bo[now][pos].x + 1ll * y * bo[now][pos].y);
		}
		else {
			int w1 = up[now][up[now].size() - 1].x;
			int w2 = up[now][0].x;
			return max(1ll * w1 * x, 1ll * w2 * x); 
		}
	}
	int mid = (s + t) >> 1;
	if(ql > mid) return qry(ql, qr, mid + 1, t, rs(now), x, y);
	if(qr <= mid) return qry(ql, qr, s, mid, ls(now), x, y);
	return max(qry(ql, qr, s, mid, ls(now), x, y),
	qry(ql, qr, mid + 1, t, rs(now), x, y));
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int n; char ch;
	cin >> n >> ch;
	int tot = 0;
	ll last = 0;
	for(int i = 1; i <= n; i++) {
		char opt;
		cin >> opt;
		if(opt == 'A') {
			int x, y; cin >> x >> y;
			if(ch != 'E') x = decode(x, last), y = decode(y, last);
			dot[++tot] = (node){x, y};
			ins(tot, 1, n, 1);
		}
		else {
			int x, y, l, r;
			cin >> x >> y >> l >> r;
			if(ch != 'E')
				x = decode(x, last), y = decode(y, last),
				l = decode(l, last), r = decode(r, last);
			last = qry(l, r, 1, n, 1, x, y);
			cout << last << endl;
		}
	}
}
```
