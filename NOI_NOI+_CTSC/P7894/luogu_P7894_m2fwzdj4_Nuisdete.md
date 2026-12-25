周赛凉心 F 题，不接受反驳。

发现用棋子一个一个跳过不动棋难以维护，考虑直接维护出来跳到哪些地方就是死路，同时维护出在这个地方最多能跳的次数。

手玩一些例子可以发现一个有趣的事实，会走到死路的那些位置一定紧挨着某个不动棋的一段区间，比如以 $0$ 代表空位置，$1$ 代表不动棋，$2$ 代表会走到死路的位置，那么它们的位置关系就像这样：

```text
... 2 2 1 2 2 2 0 0 2 2 2 2 2 1 2 2 1 2 2 2 ... 
```

而且我们还可以发现另一个有趣的事实，一个不动棋两端的区间中会走到死路的位置实际是关于这个不动棋对称的（较短区间的长度范围内）。

那么考虑维护两个队列，分别代表两个不动棋之间会走到死路的左区间和右区间以及它们的终点是在哪个不动棋之前。

容易发现，从 $[i - 2, i - 1]$ 这个区间维护到 $[i - 1, i]$ 这个区间后，根据对称性，左区间队列变成右区间队列，右区间队列变成左区间队列，但是因为区间长度的限制，可能会有区间从队头或队尾出队，同时也可能有区间从队头或队尾入队，而位置偏移量可以额外对每个队列维护一个 $tag$。

维护队列的同时，我们把询问离线下来对应到每个不动棋区间里，然后从左右队列中分别二分查找它在哪个区间中（如果左右区间都有就将答案取 $\min$，如果都没有就说明能跳过第一个不动棋），然后根据终点计算答案即可。

时间复杂度 $\mathcal{O}(n + q \log x)$。

代码细节较多，建议找到一组数据进行调试。

```cpp
# include <cstdio>
# include <cassert>
# include <utility>
# include <algorithm>

# define int long long

# define fst first
# define sec second

using std::min;

typedef std::pair<int, int> Pii;

const int MAXN = 3e6 + 5;

int n, m;
int x[MAXN << 1];
int ans[MAXN << 1];

int tag[2];
Pii Q[MAXN << 1];

Pii que[2][MAXN << 1];
Pii *hd[2] = { que[0] + MAXN, que[1] + MAXN }, *tl[2] = { que[0] + MAXN, que[1] + MAXN };

int binary(int x, int L, int R, int num, int k) {
	int ans = MAXN;
	int l = 0, r = tl[k] - hd[k] - 1;
	while (l <= r) {
		int mid = l + r >> 1;
		Pii *t = hd[k] + mid;
		int a = L + (t == hd[k] ? 1 : ((*(t - 1)).fst + tag[k]) + 1), b = L + ((*t).fst + tag[k]);
		if (x > b) l = mid + 1;
		else if (x < a) r = mid - 1;
		else { ans = min(ans, num - (*t).sec); break; }
	}
	l = 0, r = tl[k ^ 1] - hd[k ^ 1] - 1;
	while (l <= r) {
		int mid = l + r >> 1;
		Pii *t = hd[k ^ 1] + mid;
		int a = R - ((*t).fst + tag[k ^ 1]), b = R - (t == hd[k ^ 1] ? 1 : ((*(t - 1)).fst + tag[k ^ 1]) + 1);
		if (x > b) r = mid - 1;
		else if (x < a) l = mid + 1;
		else { ans = min(ans, num - (*t).sec); break; }
	}
	return ans == MAXN ? num - 1 : ans;
}

signed main() {
	
	scanf("%lld %lld", &n, &m);
	for (int i = 1; i <= n; ++i) scanf("%lld", &x[i]); x[n + 1] = x[n] + 3 * (x[n] - x[n - 1]);
	for (int i = 1; i <= m; ++i) scanf("%lld", &Q[i].fst), Q[i].sec = i;
	std::sort(Q + 1, Q + m + 1, [&] (const Pii& A, const Pii& B) {
		return A.fst < B.fst;
	});
	int p = 1;
	while (Q[p].fst < x[1] && p <= m) ans[ Q[p].sec ] = 0, ++p;
	while (Q[p].fst < x[2] && p <= m) ans[ Q[p].sec ] = 1, ++p;
	for (int i = 3; i <= n + 1; ++i) { // k 是左区间，k ^ 1 是右区间
		int k = i & 1;
		int l1 = x[i - 1] - x[i - 2] - 1, l2 = x[i] - x[i - 1] - 1;
		if (l1 < l2) {
			*(--hd[k ^ 1]) = { -tag[k ^ 1], i }, tag[k ^ 1] += l2 - l1;
		}
		if (l1 > l2) {
			int tmp = 0;
			while (hd[k] != tl[k] && x[i - 1] + (*(tl[k] - 1)).fst + tag[k] >= x[i]) 
				tmp = (*(tl[k] - 1)).sec, tl[k] --;
			
			if ((hd[k] == tl[k] && x[i - 1] < x[i] - 1 || hd[k] < tl[k] && x[i - 1] + (*(tl[k] - 1)).fst + tag[k] < x[i] - 1) && tmp)
				*tl[k] ++ = { x[i] - x[i - 1] - 1 - tag[k], tmp };
			
			tag[k ^ 1] -= l1 - l2;
			while (hd[k ^ 1] != tl[k ^ 1] && (*hd[k ^ 1]).fst + tag[k ^ 1] <= 0)
				hd[k ^ 1] ++;
		}
		while (Q[p].fst < x[i] && p <= m) ans[ Q[p].sec ] = binary(Q[p].fst, x[i - 1], x[i], i, k), ++p;
	}
	for (int i = 1; i <= m; ++i) printf("%lld\n", ans[i]);
	
	return 0;
}

```
