考虑 $n=1000$ 暴力怎么做：先求出最小生成树保证联通，然后贪心地在非树边中选择 $m-(n-1)$ 条边权最小的边。

考虑优化这个过程：

1. 求最小生成树
    - 当点权全部非负的时候，把所有点连向点权最小的点是最优的，此时任何的微调都会使答案变大。
    - 当点权全部非正的时候，负负得正，把所有点权都取相反数后转化为点权全部非负的情况计算。
    - 当边权有正有负的时候，尽量选择正点权和负点权相乘得到一个更小的负数边权。
      - 此时不可能有正正连边或负负连边，不妨设 $a_u,a_v\geq 0$ 且 $u,v$ 连边，那么断开这条边后 $u,v$ 中至少有一个点所在连通块中存在负数点（设 $u$ 所在连通块中存在 $a_w<0$），此时连接 $w,v$，总边权更小，与原树是最小生成树矛盾。![](https://cdn.luogu.com.cn/upload/image_hosting/zwp8rdev.png)
      - 一个正数尽量连接一个更小的负数，因此所有非负点权和最小负数点权连边。
      - 一个负数尽量连接一个更大的正数，因此所有负数点权和最大正数点权连边。
      - 此时已经连了 $2(n-1)+1=n-1$ 条边，再连任何一条边都会形成环，最小生成树求解完成。
  2. 选择 $m-(n-1)$ 条边权最小的边
      - 就是在所有的 $a_i\times a_j$ 中寻找前 $m-(n-1)$ 小的，只不过提前去掉了 $n-1$ 个值（最小生成树边）。
    - 这个问题可以使用**堆 + $k$ 路归并**解决。
      - 把所有 $a_i$ 从小到大排序（为了输出时的编号正确，记录 $idx_i$ 表示排序后第 $i$ 个数的原始下标，输出时把排序后的下标转换成原始下标），那么对于一个固定的 $a_i$，当 $j$ 单调递增时 $a_i\times a_j$ 是单调的（$a_i$ 为正时递增，$a_i$ 为负时递减）。把所有 $a_i\times a_j$ 按照 $i$ 分组。
      - 一开始把所有组的最小值放进小根堆，每次取出堆顶，把对应组别的下一个最小值放进堆中。因此，堆中的元素要记录数值、组别号、组内排名三个信息。
      - 如果 $(i,j)$ 是树边，不添加这条边作为答案，也不计数，但是需要把该组别的下一状态入队。判断 $(i,j)$ 是否是树边可以自行选用常数较小的做法（我写 `map` 会超时，但因为我对 $a_i$ 进行了排序，树边的分布是有规律的，按照树边的分布规律进行 $O(1)$ 判断）。

时间复杂度为 $O(n\log n+m\log n)$，瓶颈在于排序和处理 $k$ 路归并，最多处理 $m-(n-1)+(n-1)=m$ 条边，堆的大小规模是 $O(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N = 1e6 + 10;
const int M = 1e6 + 10;
int n, m, idx[N]; ll a[N]; // idx 下标映射数组，a 点权数组
bool cmpa(int x, int y) { // 用于排序 idx 数组得到下表映射
	return a[x] < a[y];
}
int ecnt; pair<int, int> e[M]; // 记录答案
struct Node { // k 路归并的单个元素
    // id 组别号；rk 组内排名（其实 rk 就是 j，并不从 1 开始）
    // dt (delta) 组内递增则为 +1，组内递减则为 -1，每次下标 += dt 即可找到下一个最小值（最小值逐渐变大）
    // 由于 a[id] * a[rk] 就是对应的边权，所以无需单独记录，每次需要时直接计算
	int id, rk, dt;
	bool operator < (const Node &rhs) const {
		return (a[id] * a[rk]) > (a[rhs.id] * a[rhs.rk]);
	}
	Node (int a, int b, int c) {
		id = a; rk = b; dt = c;
	}
};
int main() {
	ios::sync_with_stdio(0); cin.tie(0);
	cin >> n >> m;
	bool pos = 1, neg = 1; // 判断是否全非负 / 全非正
	for (int i = 1; i <= n; i ++) {
		cin >> a[i];
		idx[i] = i;
		if (a[i] < 0) pos = 0;
		if (a[i] > 0) neg = 0;
	}
	if (neg) // 全负，则转为正数
		for (int i = 1; i <= n; i ++)
			a[i] *= -1ll;
	ll ans = 0; ecnt = 0;
	sort(idx + 1, idx + n + 1, cmpa);
	sort(a + 1, a + n + 1);
	
	priority_queue<Node> heap;
	if (pos || neg) {
		for (int i = 2; i <= n; i ++) { // 最小点权 <-> 其余点
			ans += a[1] * a[i];
			e[++ecnt] = {idx[1], idx[i]};
		}
        // i = 1 时全部都是树边，所以第 1 组不用添加
		for (int i = 2; i < n; i ++) {
			heap.push(Node{i, i + 1, 1}); // 第 i 组，组内递增，从 a[i] * a[i + 1] 开始
		}
		int cnt = 0; // 已经找到了 cnt 条边
		while (cnt < (m - (n - 1))) {
			bool found = 0;
			while (!found) {
				auto cur = heap.top(); heap.pop();
                // 无需进行判断，因为只有 [1, j] 是树边，刚刚没有添加第一组，添加的所有边都是非树边
				ans += a[cur.id] * a[cur.rk]; // 更新总边权
				e[++ecnt] = {idx[cur.id], idx[cur.rk]}; // 记录答案
				found = 1;
				if (cur.rk + cur.dt >= 1
				&& cur.rk + cur.dt <= n) { // 将下一个状态入队
					cur.rk += cur.dt;
					heap.push(cur);
				}
			}
			cnt ++;
		}
	} else {
		int pos = lower_bound(a + 1, a + n + 1, 0) - a; // 找到第一个非负数位置
		for (int i = pos; i <= n; i ++) {
			ans += a[1] * a[i];
			e[++ecnt] = {idx[1], idx[i]}; // 所有非负点权向最小负权点连边
		}
		for (int i = 2; i < pos; i ++) {
			ans += a[i] * a[n];
			e[++ecnt] = {idx[i], idx[n]}; // 所有负数点权向最大正权点连边
		}
		for (int i = 1; i < n; i ++) {
			if (a[i] < 0)
				heap.push(Node{i, n, -1}); // a[i] 为负数，第 i 组内递减，dt = -1
			else
				heap.push(Node{i, i + 1, 1}); // a[i] 为正数，第 i 组内递增，dt = +1
		}
		int cnt = 0; // 已经找到了 cnt 条边
		while (cnt < (m - (n - 1))) {
			bool found = 0;
			while (!found) {
				auto cur = heap.top(); heap.pop();
                // 根据所有树边的分布规律 (1, [pos, n]), ([1, pos - 1], n) 判断是否属于树边
				if (!((cur.id == 1 && cur.rk >= pos) || (cur.rk == n && cur.id <= pos - 1))) {
					ans += a[cur.id] * a[cur.rk];
					e[++ecnt] = {idx[cur.id], idx[cur.rk]};
					found = 1; // 找到非树边
				}
				if (cur.rk + cur.dt > cur.id
				&& cur.rk + cur.dt <= n) { // 无论边是否合法，都应该把下一个状态入队
					cur.rk += cur.dt;
					heap.push(cur);
				}
			}
			cnt ++;
		}
	}
	cout << ans << "\n";
	for (int i = 1; i <= ecnt; i ++)
		cout << e[i].first << " " << e[i].second << "\n";
	return 0;
}
```
