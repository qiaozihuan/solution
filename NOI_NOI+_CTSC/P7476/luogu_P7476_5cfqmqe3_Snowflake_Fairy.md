闲话：众所周知校内模拟赛很喜欢搬题，于是我们的 @[CYJian](https://www.luogu.com.cn/user/20782) 就放了 [T1](https://www.luogu.com.cn/problem/P9525) 签，T2 难，T3 签，[T4](https://www.luogu.com.cn/problem/P7476?contestId=271204) 中，[T5](https://www.luogu.com.cn/problem/P6102) 签，然后这个蒟蒻只会 T5。而且还想了 $1.5h$。然后 T1 的贪心以为是假的所以就去梭哈最难的 T2 了。最终分数显然易得。

根据我们的 d** 同学所使用的方法——观察数据范围推测算法时空复杂度，然后由于 T1 数据范围 $1.5\times 10^5$，以为要上数据结构，最后写了 $4.69KB$、$244$ 行的代码，拿了 $0pts$，于是被老师喷了：那我开 $1GB$ 你是不是还要考虑可持久化一下。

## 解题思路

#### 你猜用什么算法喵
以下讨论时间复杂度中的 $n$ 并不代表题目中的 $n$。

但是这道题目用以上方法就不难瞅出大概是 $\mathcal{O}(n \log n)$、$\mathcal{O}(n \log^2 n)$ 或者 $\mathcal{O}(n \sqrt{n})$ 的算法。当然，如果你像某位卡常代师可以把 $8e9$ 的复杂度卡到 $5e8$ 的话，可以考虑考虑 $\log^3$ 做法。

但是一眼 $\mathcal{O}(n \log n)$ 的算法大概率是没有的，毕竟你区间操作带只 $\mathcal{O}(\log)$，而且删除操作一看就很难 $\mathcal{O}(\log)$ 删完。如果您可以 $\mathcal{O}(n \log n)$ 过掉可以告诉我，让我膜拜 ds 大神啊。

所以考虑 $\mathcal{O}(n \sqrt{n})$ 的算法。区间操作很容易想到分块或者莫队，但是区间 $[l, r)$ 跟区间 $[l, r]$ 似乎没有什么联系，所以只能考虑分块，但是显然每个块至少需要排序吧。所以复杂度为 $\mathcal{O}(n \sqrt{n} \log n)$，大概率过不了了。

最后只剩下 $\mathcal{O}(n \log^2 n)$ 的算法（$\mathcal{O}(n)$ 算法一眼不可做）。

看到区间操作首先想差分、数据结构、分块、莫队对吧，但是差分肯定不行，分块之前说明过时间复杂度有问题，莫队正确性有问题。所以只剩下数据结构。那我们再列举一下数据结构：线段树、树状数组、平衡树……剩下的应该没用吧。平衡树支持插入、删除操作，但是区间插入、删除似乎还是有点困难。树状数组看着不太行的样子。酱紫就只剩下线段树了。

WTF，XX线段树怎么维护呢？当然肯定是求助「神」啦。「神」告诉你可以使用**线段树套堆**，于是你恍然大悟。但是你并不会做，于是「神」给你了一份代码。

CODE：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e5 + 10;
struct node {
	int val, maxx = -1;
	priority_queue<int> q;
} tree[N << 2];
inline void push_up(int k) {
	tree[k].maxx = max(tree[2 * k].maxx, tree[2 * k + 1].maxx);
	if (!tree[k].q.empty()) {
		tree[k].maxx = max(tree[k].maxx, tree[k].q.top());
	}
}
inline void update(int k, int l, int r, int x, int y, int z) {
	if (l == x && r == y) {
		tree[k].q.push(z);
		tree[k].maxx = max(tree[k].maxx, z);
		return;
	}
	int mid = (l + r) >> 1;
	if (y <= mid) {
		update(2 * k, l, mid, x, y, z);
	} else if (x > mid) {
		update(2 * k + 1, mid + 1, r, x, y, z);
	} else {
		update(2 * k, l, mid, x, mid, z);
		update(2 * k + 1, mid + 1, r, mid + 1, y, z);
	}
	push_up(k);
}
inline void erase(int k, int l, int r, int x, int y, int z) {
	if (y < l || x > r || tree[k].maxx < z) {
		return;
	}
	if (!tree[k].q.empty() && tree[k].q.top() == z) {
		tree[k].q.pop();
		if (l < x) {
			update(k, l, r, l, x - 1, z);
		}
		if (r > y) {
			update(k, l, r, y + 1, r, z);
		}
		if (l < r) {
			push_up(k);   //。。。改成函数总是好的。
		} else {    //你猜是不是只剩下 l = r 的情况了
			tree[k].maxx = -1;
			if (!tree[k].q.empty()) {
				tree[k].maxx = tree[k].q.top();
			}
		}
		return;
	}
	int mid = (l + r) >> 1;
	erase(2 * k, l, mid, x, y, z);
	erase(2 * k + 1, mid + 1, r, x, y, z);
	push_up(k);
}
inline int query(int k, int l, int r, int x, int y) {
	if (l == x && r == y) {
		return tree[k].maxx;
	}
	int mid = (l + r) >> 1;
	int res = -1;
	if (!tree[k].q.empty()) {
		res = tree[k].q.top();
	}
	if (y <= mid) {
		res = max(res, query(2 * k, l, mid, x, y));
	} else if (x > mid) {
		res = max(res, query(2 * k + 1, mid + 1, r, x, y));
	} else {
		res = max({res, query(2 * k, l, mid, x, mid), query(2 * k + 1, mid + 1, r, mid + 1, y)});
	}
	return res;
}
signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int n, m;
	cin >> n >> m;
	while (m--) {
		int op, l, r;
		cin >> op >> l >> r;
		if (op == 1) {
			int k;
			cin >> k;
			update(1, 1, n, l, r, k);
		} else if (op == 2) {
			int x = query(1, 1, n, l, r);
			if (x != -1) {
				erase(1, 1, n, l, r, x);
			}
		} else {
			cout << query(1, 1, n, l, r) << "\n";
		}
	}
	return 0;
}
```
#### 线段树套堆思路分析
在你的苦苦哀求下，「神」告诉了你具体思路。

**温馨提醒**：这道题的线段树与普通线段树有一点点区别，且在观赏「神」的思路的时候请看完**一个板块**再思考，因为有些问题可能会在**其他操作**中讲到。

「神」说其他题解中说这个思路为**标记永久化**。

$[1, n]$ 每一个位置都有一个可重集合（就是堆）。

- 对于操作 $1$，即在区间 $[l, r]$ 中每一个堆都插入一个数 $k$。那么在线段树每一个点上维护一个堆，代表这个点所管辖的区间中有哪些数。那么在线段树中找到区间 $[l, r]$ 直接在这个点所维护的堆中插入 $k$ 即可。

- 对于操作 $3$，即查询区间 $[l, r]$ 中所有堆中最大数。那么线段树上每一个点再维护一变量 $\text{maxx}$，表示这个点所维护的区间中的所有堆中的最大数。查询的时候直接返回即可。

- 对于操作 $2$，即把区间 $[l, r]$ 中每一个堆都删除一个 $[l, r]$ 的所有堆中的最大数。

显然操作 $2$ 最难处理。那我们可以先手动添加一个操作 $3$，设返回的答案为 $x$，那我们只需要在区间 $[l, r]$ 中每一个堆里面删除一个 $x$。那么我们设线段树上第 $p$ 个点的堆中的最大值为 $v$。

- 当 $v > x$ 时，堆中可能存在 $x$，继续递归处理子区间。
- 当 $v = x$ 时，堆中最大数就是 $x$，直接弹出就好。
- 当 $v < x$ 时，堆中不可能存在 $x$，结束递归。

那么 $v > x$ 的情况最后一定会变成等于或者小于的情况，所以其实我们只用讨论 $v = x$ 时该怎么办就好，但是很显然直接弹出。但是就当你激动地准备提交代码时，惊奇的发现样例过不了，于是你再次请求「神」帮你调试代码，但是「神」告诉你还有一种情况。你诧异至极，顿时如梦初醒。

当 $v = x$ 时，假设 $p$ 所维护的区间为 $[l_1, r_1]$，操作区间为 $[l, r]$，显然 $[l, r] \subset [l_1, r_1]$，是不是发现问题了？你其实把 $[l_1, l) \cup (r, r_1]$ 的 $x$ 都给删除了，不好，怎么办？直接在这两个区间里面用操作 $1$ 加回去就好了，就是这么暴力。

总时间复杂度为 $\mathcal{O}(q \log^2 n)$。

为什么是 $\mathcal{O}(\log^2 n)$ 呢？插入和查询时就不用多说，只需要聊聊删除操作。首先线段树的深度为 $\log n$，并且每次删除都可能会有两个区间的插入操作。但是你会发现中间的那个区间就不用更新了。于是就相当于递归左儿子和右儿子且你遍历的深度越大，那么儿子的深度就越小，平摊一下就差不多总深度为 $\log n$，再算上优先队列的 $\log n$ 就 $\log^2 n$ 了。

**注意：**
1. 别忘了 $\text{maxx}$ 在插入、删除操作的时候需要更新。插入的时候只需要再取 $\max(\rm maxx, k)$。在删除操作中，$v = x$ 时需要将 $\rm maxx$ 重新赋值成堆顶元素再取左右儿子最大值。
2. 注意取堆顶元素时要先判断堆是否为空。
3. 如果堆为空那么这个点的答案为 $\max(-1, \rm maxx_l, maxx_r)$。

具体实现还是看上面的代码吧。~~突然感觉这道紫还挺水的，我赛时怎么没场切呢。~~

如果有错别字可以在讨论区威胁笔者修改。如果有疑问可以绑架作者并打破砂锅问到底。
