观察这个代码跟 dijkstra 的区别。

注意到一个点 $v$ 入队后它的权值都是不会改变的直到它弹出来。考虑利用这一个性质将这份代码的时间复杂度卡到指数级别。我们可以将一个结构反复嵌套来卡爆这个程序。那这个结构是什么呢？

我们要让最短路最后才弹出来，这样才能让时间复杂度顶到上限，考虑这样一个结构：

![](https://cdn.luogu.com.cn/upload/image_hosting/zt73tghb.png)

其中，$1 \to 2 \to 3 \to 4$ 显然是最短路。但是在这份程序里，它会将 $dis_3$ 更新为 $9999$，从而无法在优先队列先弹出。

将这个结构嵌套，显然我们要将 $1 \to 3$ 这条边的权值比后面的总和大，这样才能让他最后弹出，形成类似于递归的结构。

说一下细节，直接让权值 $w \leftarrow 1000000$，然后依次除以 $2$ 减 $1$ 即可。注意我们不能直接嵌套 $33$ 个子结构卡满，这样值域会爆。我们可以先嵌套一部分的点，后面就造一个菊花，边权为 $1$。比如这幅图，我们可以让 $1 \to 3$ 的边权为 $w$，$2 \to 4$ 的边权为 $\left \lfloor \frac{w}{2} \right \rfloor$，然后将 $w$ 除以 $2$ 减 $1$，进入下一个子结构。

```cpp
#include <bits/stdc++.h>
#define ft first
#define sd second
#define endl '\n'
#define pb push_back
#define md make_pair
#define gc() getchar()
#define pc(ch) putchar(ch)
#define umap unordered_map
#define pque priority_queue
using namespace std;
typedef double db;
typedef long long ll;
typedef unsigned long long ull;
typedef __int128 bint;
typedef pair<int, int> pii;
typedef pair<pii, int> pi1;
typedef pair<pii, pii> pi2;
const ll INF = 0x3f3f3f3f;
const db Pi = acos(-1.0);
inline ll read()
{
	ll res = 0, f = 1; char ch = gc();
	while (ch < '0' || ch > '9') f = (ch == '-' ? -1 : f), ch = gc();
	while (ch >= '0' && ch <= '9') res = (res << 1) + (res << 3) + (ch ^ 48), ch = gc();
	return res * f;
}
inline void write(ll x)
{
	if (x < 0) x = -x, pc('-');
	if (x > 9) write(x / 10);
	pc(x % 10 + '0');
}
inline void writech(ll x, char ch) { write(x), pc(ch); }
struct Edge {
	int u, v, w;
} edge[1005];
int main()
{
//	freopen("spfa.in", "w", stdout);
	int k = read();
	int n = 100, m = 12, ecnt = 0, w = 1e6;
	for (int i = 1; i <= m; i++)
	{
		edge[++ecnt] = {i * 3 - 2, i * 3 - 1, 1};
		edge[++ecnt] = {i * 3 - 2, i * 3, w};
		edge[++ecnt] = {i * 3 - 1, i * 3, 1};
		edge[++ecnt] = {i * 3 - 1, i * 3 + 1, w / 2};
		edge[++ecnt] = {i * 3, i * 3 + 1, 1};
		w = w / 2 - 1;
	}
	for (int i = 3 * m + 2; i <= n; i++)
	{
		edge[++ecnt] = {3 * m + 1, i, 1};
	}
	writech(n, ' '), writech(ecnt, '\n');
	for (int i = 1; i <= ecnt; i++) writech(edge[i].u, ' '), writech(edge[i].v, ' '), writech(edge[i].w, '\n');
	return 0;
}

```
