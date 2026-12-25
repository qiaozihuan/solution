游记节选。

### P10240 [THUSC 2021] 搬东西

套路题，考场奇怪贪心状物 5pts。

分析题意，两维问题：

- 物品数量最多。

- 物品字典序最大。

考虑第一问，很显然是一个物品价值均为 1（即数量）的 01 背包，可以退化为贪心问题，按重量从小到大排序后能选就选选择即可，很简单，因为以后要删除元素，这里使用 `multiset` 实现，这样就可以求出当前轮选取的物品个数 $len$。

```cpp
multiset<int> Darr;//【栋】态数组,自【栋】排序
inline void Greedy() { //第一问贪心求解 
  int Sum = 0; len = 0;
  for (auto val : Darr) {
    if (Sum + val > m) break;
    Sum += val, ++len;//物品个数++
  }
}
```
	
接下来考虑第二问：

这一问看到字典序，想到按位的去处理当前应当选择编号为多少的物品，反正第一问求出了会删除多少个数，总数 $O(N)$，只要把按位处理的时间复杂度控制在 $O(f(x))$ 以内，总时间就是 $O(N \times f(x))$ 的。

有一个考场没有想明白的性质：在**原序列**（未按权值排序）上，我们可以去**二分**查找最靠右的可以选择进入删除序列的物品。这是有单调性的（后面会说）。

设当前枚举到了第 $i$ 位（已经选择了 $i - 1$ 个物品），当前轮必须取 $len$ 个物品（第一问贪心求出的）。当前轮最多还能再搬运 $limit$ 重量的物品，二分到的物品下标为 $mid$，则判断条件为：

> **在下标区间 $[mid,n]$ 中且未被之前取走的物品中重量前 $len - i + 1$ 小的重量和小于等于 $limit$。**

为什么是这样呢？因为一个物品可以选当且仅当选择了它后存在一种选走物品方案是合法的（重量和小于等于 $limit$ 且选择了 $len$ 个物品）。这里采用先合法再最优的思想：选取后面可选的物品（如果你接下来选择的物品编号甚至比当前 $mid$ 小，这个 $mid$ 毫无意义，因为第二问本质是使最小值最大）中权值和最小的 $len - i + 1$ 个，如果连最小和都大了，则绝对没有其它方案可以合法，更别提更优秀了。

至于单调性，显然可选下标区间越大（$mid$ 越靠右），那么其最小值和就会更小，更容易存在合法解。

发现判断就是一个带修（单点修改）指定下标区间前 $k$ 小值之和，**带修主席树**即可。

实现细节：找到一个物品后，把它从 `multiset` 中删除，主席树中权值置为无穷，不影响后续贡献即可。运行错误大概率是 `multiset` 删除不存在元素或主席树空间开小导致的。

$\tt AC\ Code$

```cpp
#include<bits/stdc++.h>

#define REP(i, l, r) for (int i = l; i <= r; ++i)
#define PER(i, l, r) for (int i = l; i >= r; --i)
#define ll long long
#define ull unsigned long long

using namespace std;

const int N = 1e5 + 7;
const int V = 1e9;
const int ll inf = 1e16 + 7;

#define int long long

namespace wyy {
	int n, m, arr[N], num[N], Rt[N], len = 0;
	struct Node {int val, id;} Gre[N]; 
	bool cmp(Node a, Node b) {return a.val == b.val ? a.id < b.id : a.val < b.val;}
	multiset<int> Darr;//栋态数组 
	inline void Greedy() {//第一问贪心求解 
		int Sum = 0; len = 0;
		for (auto val : Darr) {
			if (Sum + val > m) break;
			Sum += val, ++len;
		}
	} struct chairman_tree{
		struct Wyy {
			int lc, rc, cnt;
			ll sum;
#define ls(x) tr[x].lc
#define rs(x) tr[x].rc
			Wyy() {lc = rc = sum = cnt = 0;}
		}tr[N * 300]; int trc = 0;
		inline void pushup(int x) {
			tr[x].cnt = tr[ls(x)].cnt + tr[rs(x)].cnt;
			tr[x].sum = tr[ls(x)].sum + tr[rs(x)].sum;
		} inline void update(int &x, int old, int l, int r, int now, int c) {
			x = ++trc, tr[x] = tr[old];
			if (l == r) {
			 	tr[x].cnt += c, tr[x].sum += l * c;
			 	return;
			} int mid = (l + r) >> 1;
			if (now <= mid) update(ls(x), ls(old), l, mid, now, c);
			else update(rs(x), rs(old), mid + 1, r, now, c); 
			pushup(x);
		} inline void Modify(int x, int now, int c) {
			for (int i = x; i <= n; i += i & -i) update(Rt[i], Rt[i], 1, V, now, c);
		} int now[N], pre[N]; 
		inline ll Ask(int l, int r, int kth) {
			int tot = 0;
			REP(i, 1, now[0]) tot += tr[now[i]].cnt;
			REP(i, 1, pre[0]) tot -= tr[pre[i]].cnt;
			if (tot < kth) return inf;
			if (l == r) return l * kth;
			int mid = (l + r) >> 1, tmp = 0, sum = 0;
			REP(i, 1, now[0]) tmp += tr[ls(now[i])].cnt;
			REP(i, 1, pre[0]) tmp -= tr[ls(pre[i])].cnt;
			if (kth <= tmp) {	
				REP(i, 1, now[0]) now[i] = ls(now[i]);
				REP(i, 1, pre[0]) pre[i] = ls(pre[i]);
				return Ask(l, mid, kth);
			} REP(i, 1, now[0]) sum += tr[ls(now[i])].sum, now[i] = rs(now[i]);
			REP(i, 1, pre[0]) sum -= tr[ls(pre[i])].sum, pre[i] = rs(pre[i]);
			return Ask(mid + 1, r, kth - tmp) + sum;
		} inline ll Kth(int L, int R, int kth) {
			now[0] = pre[0] = 0;
			int cnt = 0;
			for (int i = L - 1; i; i -= i & -i) pre[++pre[0]] = Rt[i], cnt -= tr[Rt[i]].cnt;
			for (int i = R    ; i; i -= i & -i) now[++now[0]] = Rt[i], cnt += tr[Rt[i]].cnt;
			return Ask(1, V, kth);
		}
	}T;
	signed main() {//0~30pts
		cin >> n >> m;int Max = 0;
		REP (i, 1, n) cin >> arr[i], Max = max(Max, arr[i]),
					  T.Modify(i, arr[i], 1), //加入贡献 
					  Darr.insert(arr[i]);
		int Ans = 0;
		while (!Darr.empty()) {// 暴力枚举每一轮，势能分析 O(N) 
			Greedy(); int ylen = len, limit = m;
			//cout << "------\n";
			REP(i, 1, len) { 
				//按位枚举 
				int l = 1, r = n, Res = 0;
				while (l <= r) {
					int mid = (l + r) >> 1;
					if (T.Kth(mid, n, ylen) <= limit) l = mid + 1, Res = mid;
					else r = mid - 1; 
				} --ylen, limit -= arr[Res];
				Darr.erase(Darr.find(arr[Res])); 	
				T.Modify(Res, arr[Res], -1);//删去该点 
				arr[Res] = inf;
			} ++Ans;
		} cout << Ans << '\n';
		return 0;
	}
} 
signed main() {
//	freopen("pban.in", "r", stdin);
//	freopen("pban.out", "w", stdout);
//	ios::sync_with_stdio(false);
//	cin.tie(0), cout.tie(0);
	wyy::main(); 
	return 0;
}
```
