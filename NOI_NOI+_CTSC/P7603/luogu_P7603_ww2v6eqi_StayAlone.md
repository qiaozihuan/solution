虽然看到 zak 最新发布的 [二进制警报器](https://www.luogu.com.cn/article/gz6wr8e3)，但还是记录一下这个原始形态。

### 题意

维护两个操作：

1. 给此刻监视 $x$ 的质因数的警报器加 $y$；
2. 增加一个警报器，监视 $x$ 的质因数。当该警报器的值达到 $y$ 时报警。

强制在线。

### 思路

令 $k=\omega(n)\leq 6$。

每增加一个警报器，就在这 $\omega(x)$ 个位置上设定阈值 $\lceil\frac{y}{\omega(x)}\rceil$。根据抽屉原理，警报器报警时，一定存在某个位置上的值达到阈值。

当某个位置达到阈值，就暴力重构。每次 $y$ 都变为原来的 $\frac{\omega(x)-1}{\omega(x)}$，则重构总次数为 $\mathcal O(q\log_{\frac{k}{k-1}} V)$。

使用优先队列维护阈值，引入时间戳懒惰删除，重构和修改的复杂度是 $\mathcal O(k\log q)$。

忽略分解质因数，总时间复杂度 $\mathcal O(qk\log q\log V)$。

刚开始试图用 set 写，慢了八倍。

[AC record](https://www.luogu.com.cn/record/202767445)

```cpp
int n, m, lst, mip[MAXN], vis[MAXN]; ll tag[MAXN];

struct node {
	ll val; int id, t;
	
	il bool operator < (const node &p) const {
		return val > p.val;
	}
}; priority_queue <node> q[MAXN];
unsigned op, x, y, X[MAXN];
ll Y[MAXN]; vector <int> ans, D[MAXN];

il void brute(int i, int t) {
	int x = X[i];
	if (vis[i]) for (auto v : D[x]) Y[i] += tag[v];
	ll d = (max(Y[i], 0ll) + D[x].size() - 1) / D[x].size();
	if (!d) return vis[i] = -1, ans.eb(i), void();
	for (auto v : D[x]) {
		q[v].emplace(node{d - tag[v], i, t});
		Y[i] -= tag[v];
	} vis[i] = t;
}

int main() {
	read(n, m);
	rep1(i, 1, n) {
		mip[i] = i;
		rep1(j, 2, sqrt(i)) if (i % j == 0) {
			mip[i] = j;
			break;
		}
	} int cnt = 0;
	rep1(i, 1, n) {
		int t = i;
		while (t > 1) D[i].eb(mip[t]), t /= mip[t];
		D[i].resize(unique(begin(D[i]), end(D[i])) - begin(D[i]));
	}
	rep1(i, 1, m) {
		read(op, x, y); y ^= lst;
		if (op == 0) {
			for (auto v : D[x]) tag[v] -= y;
			for (auto v : D[x]) {
				while (q[v].size() && q[v].top().val + tag[v] <= 0) {
					auto [val, id, t] = q[v].top();
					if (vis[id] == t) brute(q[v].top().id, i);
					q[v].pop();
				}
			} sort(begin(ans), end(ans));
			printf("%d ", lst = ans.size());
			for (auto v : ans) printf("%d ", v); puts("");
			ans.clear();
		} else ++cnt, X[cnt] = x, Y[cnt] = y, brute(cnt, i);
	}
	return 0;
}
```
