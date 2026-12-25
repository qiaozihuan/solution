验题人垃圾做法，大量借鉴了出题人题解。

我们往所有行前加一个 $0$ 节点，问题便转化为：给定一个 $n+1$ 个点的完全图，要求选出 $n$ 条链，使得每条链的长度为 $1,2,\cdots,n$ 且从 $0$ 连出的 $n$ 条边都属于不同的链。下文为方便讨论，将所有点的编号 $+1$。

$n$ 为偶数时方案一定形如 $1\leadsto2,1\leadsto3,\cdots,1\leadsto n$。于是我们可以简单构造奇数时的情况：再往里面加一个点 $n+1$，将所有的链尾扩展到 $n+1$, 再加上 $1 \rarr n+1$ 这条边，我们就得到了 $n+1$ 时的方案。

所以我们只需要构造 $n$ 为偶数时的情况即可。考虑递归构造，在 $n$ 的基础上构造 $n+2$ 时的方案。不妨设点 $i$ 为长度为 $i-1$ 的链的链尾，这时我们往里面加入两个点 $A,B$。

一个粗略的想法是这样的：

$$\begin{aligned}&1\rarr B\\&1\rarr A\rarr n\\&1\leadsto n\rarr B\rarr A\\&1\leadsto2\rarr A\rarr 3\\&1\leadsto3\rarr B\rarr 2\\&\vdots\end{aligned}$$

![](https://cdn.luogu.com.cn/upload/image_hosting/8cwuminr.png)

也就是说我们利用多出来的两个点，将原来的每条路径的长度增加 $2$，并构造新的长为 $1$ 和 $2$ 的路径。

这个构造方案有一个很大的问题，就是可能有 $3$ 在 $1\leadsto2$ 出现过这种情况，所以直接这样构造并不成立。（但是能做 $t=1$，时间复杂度 $O(n^2)$）

所以我们需要把中间的操作改一下，使得在 $1\leadsto k\rarr A/B\rarr u$ 的时候 $u$ 不在 $1\leadsto k$ 中。我们就是要对每个 $k$ 找到这样的 $u$，找到一个合理的匹配方案 $k\rarr u$。

为了方便理解我们的目标，再画一张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/c8yo7jbb.png)

上图就表示了其中一种匹配方式。注意 $1$ 也参与了匹配。

具体地，匹配方案为 $1\rarr4,2\rarr3,3\rarr5,4\rarr2,5\rarr6$，匹配链为 $1\rarr4\rarr2\rarr3\rarr5\rarr6$。

对于每个点 $i$，我们求出不在 $1\leadsto i$ 中的所有点构成的集合 $S_i$。显然 $|S_i|=n-i$。

显然要按集合大小从小到大匹配。所以我们从 $n-1$ 开始匹配，每次对于当前点 $i$ 找出来一个还没用过的 $u_i$，然后匹配 $i\rarr u_i$。

因为 $|S_i|=n-i$，匹配到 $i$ 时剩余点数 $t\geq |S_i|-(n-i-1)=1$， 一定存在还没用过的 $u_i$。

然而这个方法有一点小问题，就是可能会出现奇环。具体地，如果我们匹配了 $u\rarr v\rarr w\rarr u$ 这样的奇环，那么是不能通过 $A, B$ 完成匹配的。

![](https://cdn.luogu.com.cn/upload/image_hosting/nzqmskag.png)

但是实际上问题不大。不仅可以避免奇环，进一步地，我们总是能避免出现环！下面是证明。

首先需要发现，当前匹配后可能成环的，最多只有一个点。这是因为要成环，需要有一条匹配链 $u_1\rarr u_2\rarr\cdots u_k\rarr i$，而因为是匹配（每个点只有一个出度和最多一个入度），这样的链是唯一的。那么可能匹配成环的也只有 $u_1$ 这一个点。

（下面的图的有向边表示匹配关系）
![](https://cdn.luogu.com.cn/upload/image_hosting/g66rfsl1.png)

第二条性质是，可供当前点选择的点，除去会连成环的，还有至少一个。
这是因为上面 $u_k\rarr i$ 这个匹配使用了 $i$ 这个点，而当前点不出现在自己的 $S$ 集合中。这样剩下的点数 $t\geq |S_i|-((n-i-1)-1)=2$，这条性质就是正确的。

这样我们在匹配的时候维护连通性，保证一定不会出现环即可。容易发现这样构造出的匹配链一定形如 $1\rarr u_1\rarr\cdots\rarr u_k\rarr n$，因为 $1$ 没有入度，$n$ 没有出度。

得到合法匹配之后，我们直接从 $1$ 开始沿匹配链构造，再加上 $1\rarr B,n\rarr B\rarr A$ 两条链，就成功得到 $n+2$ 时的构造了！

因为要遍历 $S_i$，总时间复杂度 $O(n^3)$，考虑优化。

容易发现，当 $n$ 为 $p-1$，其中 $p$ 为质数时，我们存在一个十分简单的构造方法：

$$
\begin{aligned}
&1\rarr(1+1)\bmod n+1\rarr(1+2)\bmod n+1\leadsto(1+c_1)\bmod n+1\\
&1\rarr(1+2)\bmod n+1\rarr(1+4)\bmod n+1\leadsto(1+2c_2)\bmod n+1\\
&\vdots\\
&1\rarr(1+(n-1))\bmod n+1\rarr(1+2(n-1))\bmod n+1\leadsto(1+(n-1)c_{n-1})\bmod n+1\\
\end{aligned}
$$

其中 $c_i$ 为最小的满足 $1+i(c_i+1)\bmod n+1=0$ 的正整数。这是符合要求的，因为链尾与逆元对应，所以互不相等。并且不同的链上两点间距不同，可以保证每条边只选一次。所以递归时碰到这种 $n$ 直接构造即可，时间复杂度 $O(n^2V)$，其中 $V$ 是 $n$ 以内最大的素数间距。

# AC 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 4e3 + 10;

inline 
bool isp(int n) {
	if (~n & 1) return n == 2;
	for (int i = 3; i <= n / i; i += 2) if (n % i == 0) return 0;
	return 1;
}

int fa[MAXN];

int find(int k) {
	return k == fa[k] ? k : fa[k] = find(fa[k]);
}

vector<int> c[MAXN];

int p[MAXN], suf[MAXN], t[MAXN], nxt[MAXN];

bool vis[MAXN], ban[MAXN];

inline 
void cons_p(int n) {
	c[0].push_back(1), *suf = 1; 
	for (int i = 1, k; i < n; i++) {
		k = 0;
		for (int j = 1; j; j = (j + i) % (n + 1), k++) c[i].push_back(j);
		p[k - 1] = i, suf[k - 1] = n + 1 - i;
	}
}

void solve(int n) {
	if (n == 2) {
		p[1] = 1, suf[0] = 1, suf[1] = 2;
		c[0].push_back(1), c[1].push_back(1), c[1].push_back(2);
		return ;
	}
	if (isp(n + 1)) return cons_p(n);
	solve(n -= 2);
	for (int i = 1; i <= n; i++) fa[i] = i, vis[i] = 0;
	for (int i = n - 2, u; ~i; i--) {
		u = suf[i];
		for (int j = 1; j <= n; j++) ban[j] = 0;
		for (int v : c[p[i]]) ban[v] = 1;
		for (int v = 1; v <= n; v++) {
			if (vis[v] || ban[v] || find(u) == find(v)) continue;
			fa[find(u)] = find(v), nxt[u] = v, vis[v] = 1; break;
		}
	}
	for (int j = 1, u = 1; j < n; j++, u = nxt[u]) {
		for (int i = 0; i < n - 1; i++) {
			if (u != suf[i]) continue;
			c[p[i]].push_back(n + 2 - (j & 1)), c[p[i]].push_back(nxt[u]);
			t[i + 2] = nxt[u]; break;
		}
	}
	suf[n + 1] = n + 1, c[p[n - 1]].push_back(n + 2), c[p[n - 1]].push_back(n + 1);
	for (int i = n; ~i; i--) p[i + 2] = p[i]; *p = n, p[1] = n + 1;
	for (int i = 2; i <= n; i++) suf[i] = t[i]; *suf = 1, suf[1] = n + 2;
	c[n].push_back(1), c[n + 1].push_back(1), c[n + 1].push_back(n + 2);
}

int n, ans[MAXN][MAXN];

int main() {
	scanf("%d%*d", &n), n++;
	if (n & 1) {
		solve(n - 1);
		for (int i = 0; i < n - 1; i++) c[i].push_back(n);
		for (int i = n - 1; i; i--) p[i] = p[i - 1];
	} else solve(n);
	for (int i = 1; i < n; i++) {
		for (int x : c[p[i]]) if (x > 1) printf("%d ", x - 1); puts("");
	}
}
```
