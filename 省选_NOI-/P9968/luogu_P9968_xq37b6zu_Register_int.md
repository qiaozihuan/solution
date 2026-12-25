很好暴力题啊，十分甚至九分的好。

首先暴力把每个数的出现位置搞出来。要枚举的区间长度为 $O(\log n)$，之后插入 set 维护，时间复杂度 $O(n\log^2 n)$。要维护下标，用树状数组维护前面被删了几个，用链表维护相对位置即可。

然后考虑询问。我们分成三部分：

- 修改所有会被这个删除操作影响的区间，区间总数 $O(\log^2 n)$，复杂度 $O(\log^3 n)$。
- 删除区间并在树状数组上修改，时间复杂度 $O(\log^2 n)$。
- 处理两端合并后的区间的贡献，区间总数 $O(\log n)$，时间复杂度 $O(\log^2 n)$。

单次复杂度为 $O(\log^3 n)$。实际上，只有 $O\left(\dfrac{n}{\log n}\right)$ 个询问的答案不是 $-1$，所以复杂度为 $O(n\log^2 n)$。

那么实际上复杂度已经对了，但是交上去你会发现寄在很前面的点。本地测一下，1e6 会跑 12.3s，其中 10s 是由前面的预处理贡献的！

那么还是 set 的插入太慢了。加一个玄学优化：把 set 换成 vector，vector 的从后端插入常数是 set 的 0.1 倍，而且任意插入删除的时间与 set 差不多！并且，将 set 的元素均摊到每个位置上，set 的大小也会很小。此时，vector 全方位碾压 set，极限数据能卡到 1.8s。然后就能过了。

# AC 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 1e6 + 10;

int n, c[MAXN]; char s[MAXN];

inline 
void add(int k) {
	for (int i = k; i <= n; i += i & -i) c[i]++;
}

inline 
int ask(int k) {
	int res = 0;
	for (int i = k; i; i &= i - 1) res += c[i];
	return res;
}

vector<int> p[MAXN]; bool del[MAXN];

int pre[MAXN], nxt[MAXN], cnt;

int main() {
	scanf("%d%s", &n, s + 1);
	for (int i = 0; i < n; i++) nxt[i] = i + 1;
	for (int i = 2; i <= n + 1; i++) pre[i] = i - 1;
	for (int i = 1; i <= n; i++) {
		if (s[i] == '0') continue;
		for (int j = i, x = 0; j <= n; j++) {
			x = x << 1 | (s[j] == '1');
			if (x > n) break; p[x].emplace_back(i);
		}
	}
	for (int i = 1; i <= n; i++) {
		if (p[i].empty()) { puts("-1 0"); continue; }
		int x = *p[i].begin(), len = __lg(i) + 1, h = x, t = x;
		printf("%d %u\n", x - ask(x), p[i].size());
		for (int j = 0; pre[h] && j <= 30; h = pre[h], j++);
		for (int j = 0; j < len; t = nxt[t], j++) del[t] = 1;
		for (int j = h, f; j != t; j = nxt[j]) {
			if (s[j] == '0') continue; f = 0;
			for (int k = j, x = 0; k; k = nxt[k]) {
				f |= del[k], x = x << 1 | (s[k] == '1');
				if (x > n) break; if (x > i && f) {
					auto it = lower_bound(p[x].begin(), p[x].end(), j);
					if (it != p[x].end() && *it == j) p[x].erase(it);
				}
			}
		}
		for (int j = x; j != t; j = nxt[j]) {
			add(j), nxt[pre[j]] = nxt[j], pre[nxt[j]] = pre[j];
		}
		if (del[h]) continue;
		for (int j = h; j != t; j = nxt[j]) {
			if (s[j] == '0') continue;
			for (int k = j, x = 0; k; k = nxt[k]) {
				x = x << 1 | (s[k] == '1');
				if (x > n) break; if (x > i) {
					auto it = lower_bound(p[x].begin(), p[x].end(), j);
					if (it == p[x].end() || *it != j) p[x].insert(it, j);
				}
			}
		} 
	}
}
```
