这题应该有一车做法，这里给出一个比较笨蛋的做法，目前是最优解 rk2（截止至 2025/6/13）

感谢呕象的[文章](https://www.luogu.com.cn/article/rcmx938z)。让我学习了这类问题的较为通用的一个方法。

对于 k 优问题往往是：从一个（或者多个）起始最优状态开始，通过一个特定的方法逐步向外扩展次优状态。要求这样拓展时没有重复没有遗漏即可。回到这道题来。树上统计问题可以以点分树为框架进行，我们可以将过点 $u$ 的最大路径扔到堆里面去。每次取出最大值令是过 $u$ 的第 $k$ 大路径，那么我们就将第 $(k + 1)$ 大路径给丢进堆里。很显然，这是满足上面不重不漏，并且一定是次优的状态的原则。

问题转化成了如何快速求出对于 $u$ 求出第 $1\sim k$ 大的路径。点分治的时候对于 $u$ 求出 $u$ 到子树中每个点的距离 $d$ 和这个点在 $u$ 的哪个子树内 $c$。抽象出来我们的问题就是求出权值前 $k$ 大的点对 $(i, j)$，点对权值定义为 $d_i + d_j$，点对要求是 $c_i\not= c_j$。

这似乎并不是很困难。仍然是 $k$ 优问题，按照 $d$ 从大到小排序所有点，一个点对 $(i, j)$ 即可刻画一个状态。拓展时我们强制令 $j$ 改变，这样可以保证不重不漏。对于每个点 $i$ 求出最小的 $j$ 有 $j>i, c_j\not= c_i$，将点对 $(i, j)$ 扔进堆里。每次取出后拓展 $j$ 就是求出 $(j, lim]$ 内第一个和 $c_i$ 不同的位置。这还是比较容易的，具体细节请见代码。

代码实现并不精细，有点丑陋，大家见谅啦 qwq
```cpp
#include <bits/stdc++.h>
#define il inline
using namespace std;
const int N = 5e4;
const int inf = 6e8;
il int read() {
	int k = 0;
	char ch = getchar();
	while(ch < '0' || ch > '9') ch = getchar();
	while(ch >= '0' && ch <= '9') {
		k = k * 10 + ch - '0';
		ch = getchar();
	}
	return k;
}
il void write(int x) {
	if(!x) {
		putchar('0');
		return ;
	}
	int tmp[20], len = 0;
	while(x) tmp[++len] = x % 10, x /= 10;
	for(int i = len; i >= 1; i--)
		putchar(char(tmp[i] + '0'));
}
struct edon {
	int c, v;
	bool operator < (const edon &other) const {
		return v > other.v;
	}
};
struct udon {
	int u, v, val;
	bool operator < (const udon &other) const {
		return val < other.val;
	}
};
struct ds {//维护过点 u 的第 k 优
	vector <edon> vec; 
	priority_queue <udon> que;
	vector <int> skip;

	void init() {
		sort(vec.begin(), vec.end());
		for(int i = 0; i < vec.size(); i++)
			skip.push_back(i);

		skip[vec.size() - 1] = vec.size();
//找(j, vec.size() - 1] 内与 c[i] 不一样的点。
//如果 c[j+1]!=c[i] 那就行了，否则就是 c[j +1]=c[j+2] = ... =c[x - 1]!= c[x]
//skip[i] 保存的就是这个 x，代表距离 i 最近的 c[i]!=c[x] 的 x
		for(int i = vec.size() - 2; i >= 0; i--)
			if(vec[i].c != vec[i + 1].c) skip[i] = i + 1;
			else skip[i] = skip[i + 1];
		for(int i = 0; i < vec.size() - 1; i++) {
			int u = i, v = i + 1;
			if(vec[u].c == vec[v].c) v = skip[v];
			if(v < vec.size())
				que.push((udon){u, v, vec[u].v + vec[v].v});
		}
	}
	vector <int> cur;
	il void getnxt() {//下一个
		if(que.empty())
			return ;

		udon fr = que.top(); que.pop();
		cur.push_back(fr.val);

		fr.v++;
		if(fr.v < vec.size()) {
			if(vec[fr.v].c == vec[fr.u].c) fr.v = skip[fr.v];
			if(fr.v < vec.size())
				que.push((udon){fr.u, fr.v, vec[fr.u].v + vec[fr.v].v});
		}
	}
	il int getrnk(int x) {
		if(x < cur.size()) return cur[x];
		else {
			int T = x - cur.size() + 1;
			while(T--) {
				if(que.empty()) break;
				getnxt();
			}
			if(x < cur.size()) return cur[x];
			return -inf;
		}
	}

} D[N + 10];

struct node {
	int to, val;
	node(int T, int V) {
		to = T, val = V;
	}
};
vector <node> gra[N + 10];
bool vis[N + 10];
int n, m;
int remain = n, maxpart = n, root = 0;
int siz[N + 10];
il void getsiz(int u, int fa) {
	siz[u] = 1;
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i].to;
		if(v == fa || vis[v]) continue;
		getsiz(v, u);
		siz[u] += siz[v];
	}
}
il void getroot(int u, int fa) {
	int rest = 0;
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i].to;
		if(v == fa || vis[v]) continue;
		getroot(v, u);
		rest = max(rest, siz[v]);
	}
	rest = max(rest, remain - siz[u]);
	if(rest < maxpart) {
		maxpart = rest;
		root = u;
	}
}

il void getdis(int u, int fa, int dist, int bl, int f) {
	D[f].vec.push_back((edon){bl, dist});
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i].to, w = gra[u][i].val;
		if(v == fa || vis[v]) continue;
		getdis(v, u, dist + w, bl, f);
	}
}
il void calc(int u) {
	D[u].vec.push_back((edon){0, 0});//加入点
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i].to, w = gra[u][i].val;
		if(vis[v]) continue;
		getdis(v, u, w, v, u);
	}
}
il void work(int u) {
	vis[u] = 1;
	calc(u);
	for(int i = 0; i < gra[u].size(); i++) {
		int v = gra[u][i].to;
		if(vis[v]) continue;
		getsiz(v, 0);
		remain = siz[v], maxpart = n, root = 0;
		getroot(v, 0);
		work(root);
	}
}

il void init() {
	priority_queue <udon> que;
	for(int i = 1; i <= n; i++)
		que.push((udon){i, 0, D[i].getrnk(0)});
	// for(int i = 1; i <= n; i++) {
	// 	for(int j = 0; j <= 10; j++)
	// 		cout << D[i].getrnk(j) << ' ';
	// 	cout << endl;
	// 	// que.push((udon){i, 0, D[i].getrnk(0)});
	// }

	int cnt = 0;
	while(!que.empty()) {
		udon fr = que.top(); que.pop();
		write(fr.val), putchar('\n');
		cnt++;
		if(cnt >= m) break;

		que.push((udon){fr.u, fr.v + 1, D[fr.u].getrnk(fr.v + 1)});
	}
}
int main() {
	n = read(), m = read();
	for(int i = 1, x, y, z; i < n; i++) {
		x = read(), y = read(), z = read();
		gra[x].push_back(node(y, z));
		gra[y].push_back(node(x, z));
	}

	remain = n, maxpart = n, root = 0;
	getsiz(1, 0);
	getroot(1, 0);
	work(root);

	for(int i = 1; i <= n; i++)
		D[i].init();
	init();
}
```
