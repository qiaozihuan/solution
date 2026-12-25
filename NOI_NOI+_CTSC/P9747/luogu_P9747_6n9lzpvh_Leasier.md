~~2log 开 $n, q \leq 2 \times 10^6$ + 7s 是不是有点离谱了（~~

额，正解不是这个啊，那没事了。

------------

首先考虑如何判定一个长度 $> 1$ 的区间是否合法。

下面设 $x$ 表示一开始这个区间的按位或。

- Observation 1：若合法，最终区间里每个数都是 $x$。

证明：操作不会改变这个区间的按位或。

- Observation 2：若一开始区间内没有 $x$，则无解。

证明：最终区间内每个数必须在一开始出现过。

- Observation 3：若一开始区间内存在两个 $x$，则一定合法。

证明：我们每次可以选择两个区间，使得其中一个包含两个 $x$，另一个包含一个 $x$，进行操作使得只包含一个 $x$ 的区间包含两个 $x$，最终达成目标。

- Observation 4：若一开始区间内存在一个 $x$，合法条件为 $x$ 前面的数按位或起来等于 $x$ 或者 $x$ 后面的数按位或起来等于 $x$。

证明：若满足，我们可以新造出一个 $x$ 并转化为 Observation 3 中的情况；否则，我们选择的区间必然包含 $x$，则我们只能移动 $x$ 而不能造出 $x$。

考虑枚举左端点 $l$，则区间按位或相同且长度 $1$ 的右端点可以划分出 $O(\log w)$ 个右端点 $[r_1, r_2]$，于是我们可以模拟上面的结论得出 $O(n \log w)$ 个合法区间 $[x, [l, r]]$ 表示 $\forall i \in [l, r]$，$[x, i]$ 均合法。

对于询问 $L, R$，我们需要知道 $\forall [x, [l, r]], x \leq L, l \leq R$ 时 $\min(R, r) - L + 1$ 的最大值。

离线下来用 BIT 维护单点修改、前缀 $\max$，再用一棵线段树维护区间赋值、单点查询即可。

时间复杂度为 $O(\sum (n \log w + q) \log n)$。

代码：
```cpp
#include <algorithm>
#include <unordered_map>
#include <vector>
#include <cstdio>

using namespace std;

const int N = 2e6;

namespace BIT {
	int tree[N + 7];
	
	inline void init(int n){
		for (register int i = 1; i <= n; i++){
			tree[i] = 0;
		}
	}
	
	inline int lowbit(int x){
		return x & (-x);
	}
	
	inline void update(int n, int x, int k){
		while (x <= n){
			tree[x] = max(tree[x], k);
			x += lowbit(x);
		}
	}
	
	inline int get_max(int x){
		int ans = 0;
		while (x > 0){
			ans = max(ans, tree[x]);
			x -= lowbit(x);
		}
		return ans;
	}
}

const int M = 8e6 + 7;

namespace SegmentTree {
	typedef struct {
		int l;
		int r;
		int tag;
	} Node;
	
	Node tree[M];
	
	void build(int x, int l, int r){
		tree[x].l = l;
		tree[x].r = r;
		tree[x].tag = 0;
		if (l == r) return;
		int mid = (l + r) >> 1;
		build(x * 2, l, mid);
		build(x * 2 + 1, mid + 1, r);
	}
	
	void assign(int x, int l, int r, int k){
		if (l <= tree[x].l && tree[x].r <= r){
			tree[x].tag = k;
			return;
		}
		int mid = (tree[x].l + tree[x].r) >> 1;
		if (l <= mid) assign(x * 2, l, r, k);
		if (r > mid) assign(x * 2 + 1, l, r, k);
	}
	
	int get_val(int x, int pos){
		if (tree[x].tag != 0) return tree[x].tag;
		if (tree[x].l == tree[x].r) return 0x7fffffff;
		if (pos <= ((tree[x].l + tree[x].r) >> 1)) return get_val(x * 2, pos);
		return get_val(x * 2 + 1, pos);
	}
}

typedef long long ll;

typedef struct Segment_tag {
	int x;
	int l;
	int r;
	Segment_tag(){}
	Segment_tag(int x_, int l_, int r_){
		x = x_;
		l = l_;
		r = r_;
	}
} Segment;

typedef struct {
	int id;
	int l;
	int r;
} Query;

const int K = 21 + 1, P = 6e7 + 7;
int _log2[N + 7], a[N + 7], val[K][N + 7], ans[N + 7];
Segment seg[P];
Query query[N + 7];
unordered_map<int, int> mp;
vector<int> v[N + 7];

bool operator <(const Segment a, const Segment b){
	return a.x > b.x;
}

bool operator <(const Query a, const Query b){
	return a.l > b.l;
}

inline void init1(){
	_log2[0] = -1;
	for (register int i = 1; i <= N; i++){
		_log2[i] = _log2[i / 2] + 1;
	}
}

inline void init2(int n){
	int m = _log2[n];
	for (register int i = 1; i <= n; i++){
		val[0][i] = a[i];
	}
	for (register int i = 1; i <= m; i++){
		int id = i - 1, t1 = n - (1 << i) + 1, t2 = 1 << id;
		for (register int j = 1; j <= t1; j++){
			val[i][j] = val[id][j] | val[id][j + t2];
		}
	}
}

inline int read(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

inline int find(int x, int pos){
	vector<int>::iterator it = lower_bound(v[x].begin(), v[x].end(), pos);
	return it == v[x].end() ? 0x7fffffff : *it;
}

void write(int n){
	if (n >= 10) write(n / 10);
	putchar(n % 10 + '0');
}

int main(){
	int t = read(), id = read();
	init1();
	for (register int i = 1; i <= t; i++){
		int n = read(), q = read(), id = 0, cnt = 0;
		mp.clear();
		for (register int j = 1; j <= n; j++){
			a[j] = read();
			if (!mp.count(a[j])){
				id++;
				mp[a[j]] = id;
				v[id].clear();
			}
			v[mp[a[j]]].push_back(j);
		}
		init2(n);
		for (register int j = 1; j <= n; j++){
			int cur_val = a[j];
			seg[++cnt] = Segment(j, j, j);
			for (register int k = j + 1; k <= n; ){
				int nxt = k;
				cur_val |= a[k];
				for (register int l = _log2[n - k]; l >= 0; l--){
					if (nxt + (1 << l) <= n && (cur_val | val[l][nxt + 1]) == cur_val) nxt += 1 << l;
				}
				if (mp.count(cur_val)){
					int fst = find(mp[cur_val], j);
					if (j == fst){
						int pos = j, t = 0;
						for (register int l = _log2[nxt - j]; l >= 0; l--){
							if (pos + (1 << l) <= nxt && (t | val[l][pos + 1]) < cur_val){
								t |= val[l][pos + 1];
								pos += 1 << l;
							}
						}
						if (pos < nxt) seg[++cnt] = Segment(j, pos + 1, nxt);
					} else if (fst != 0x7fffffff){
						int pos = j - 1, t = 0;
						for (register int l = _log2[fst - j + 1]; l >= 0; l--){
							if (pos + (1 << l) < fst){
								t |= val[l][pos + 1];
								pos += 1 << l;
							}
						}
						if (t == cur_val){
							seg[++cnt] = Segment(j, fst, nxt);
						} else if (fst < nxt){
							pos = fst;
							t = 0;
							for (register int l = _log2[nxt - pos]; l >= 0; l--){
								if (pos + (1 << l) <= nxt && (t | val[l][pos + 1]) < cur_val){
									t |= val[l][pos + 1];
									pos += 1 << l;
								}
							}
							if (pos < nxt) seg[++cnt] = Segment(j, pos + 1, nxt);
						}
					}
				}
				k = nxt + 1;
			}
		}
		sort(seg + 1, seg + cnt + 1);
		for (register int j = 1; j <= q; j++){
			query[j].id = j;
			query[j].l = read();
			query[j].r = read();
		}
		sort(query + 1, query + q + 1);
		BIT::init(n);
		SegmentTree::build(1, 1, n);
		for (register int j = n, k = 1, l = 1; j >= 1; j--){
			while (k <= cnt && seg[k].x == j){
				BIT::update(n, seg[k].r, seg[k].r - j + 1);
				if (seg[k].l < seg[k].r) SegmentTree::assign(1, seg[k].l, seg[k].r - 1, j);
				k++;
			}
			while (l <= q && query[l].l == j){
				ans[query[l].id] = max(BIT::get_max(query[l].r), query[l].r - SegmentTree::get_val(1, query[l].r) + 1);
				l++;
			}
		}
		for (register int j = 1; j <= q; j++){
			write(ans[j]);
			putchar('\n');
		}
	}
	return 0;
}
```
