## [Luogu P5633 最小度限制生成树](https://www.luogu.com.cn/problem/P5633)

### **思路部分**

先读题，蛤！

我们要求一棵最小生成树，非常咧简单。

但是这棵树上喃，有一个神秘的点 $s$，欸，这个点咧度数只能为 $k$。

这下就瓜起喽！

仔细想想蛤，如果我们在正常咧最小生成树上，把这个点 $s$ 连的边给**砍掉**，得到了啥子？

一个 **最小生成树森林**，是蛤！

所以喃，我们阔以先求出这个不含 $s$ 的 最小生成树森林，然后再加一些边上去。

找这个森林十分简单蛤！直接对砍掉 $s$ 之后每个连通块跑个 **Kruskal** 就得行喽。

难咧还是啷个**加边**，可以想到蛤，首先我们还是要单独记录下与 $s$ 相连的**所有点**。

（注意蛤，这个时候就要直接 **取最小值去重** 了蛤，不然要出问题！）

在找这个森林的时候喃，顺便将当前这棵树中 **离 $s$ 最近的点** 与 $s$ 连起来，加个权值。

那如果这棵树不止一个点和 $s$ 连通喃？

假设枚举到一个边 $(u, v)$，我们阔以钦定这个离 $s$ 更近咧连通点叫 $u$，另一个叫 $v$ 蛤！

然后这个 $u$ 按照上面咧方法，可能最后就直接和 $s$ 连喽。

但是这个 $v$ 蛤，肯定是不会作为这棵树里头离 $s$ 最近的点来和 $s$ 连喽。

但是它在后头还是可能要被连的蛤，所以我们就得把它记录一哈。

> 我们把所有生成树各自离 $s$ 最近的点连完，发现 $s$ 咧度数还是凑不够的嘛，那就要考虑 $v$ 喽！

记录啥子？

其实就是如果我不连 $(u, v)$ 这个蛤蟆，而是直接连 $(s, v), (s, u)$，我亏了好多？

显然 $(s, u)$ 本身就要连，所以记录咧这个权值实质上就是 $w(s, v) - w(u, v)$ 蛤！

> 这时候就有人要说了噻
>
> 那要是 $u$ 这个点到后头没有被连到 $s$ 上（树里头有比 $u$ 离 $s$ 更近的点），那啷个办？
>
> 莫得关系蛤！考虑我们每次加边咧时候做了一个 **并查集** 的合并，并让离 $s$ 近的点当爸爸
>
> 那就是说喃，如果后头有一个更近的点，加入的时候它就会和当前离 $s$ 最近的点比较
>
> （当前并查集的祖先噻！）
>
> 然后如果比这个点离 $s$ 还要近喽，那就记录这个点，再当它咧爸爸就完事喽
>
> 具体来讲：
>
> 我们有 $u, v, k$ 三个满足 $dis(s, v) > dis(s, u) > dis(s, k)$
>
> 还有 $(s, u), (s, v), (s, k), (u, v), (k, v)$ 五条边边
>
> 那我们就会在枚举到 $(u, v)$ 的时候记录 $v$，让 $u$ 当爸爸。
>
> 然后枚举到 $(k, v)$ 的时候发现喽 $v$ 的爸爸 $u$，比较 $u, k$ 到 $s$ 咧距离，$k$ 更近蛤！
>
> 所以再记录 $u$，让 $k$ 当爸爸就阔以喽！

最后我们就把这森林里头**所有树根**连上 $s$（记住蛤！根一直是树里头离 $s$ 最近的点！）

如果这个时候 $s$ 度数都超了 $k$，那就玩完，根本 Impossible！

如果这个时候 $s$ 度数 **加上前面记录** 的那种 $v$ 咧个数还凑不够 $k$ 喃，也玩完喽，Impossible！ 

其他情况，我们就要把刚刚记录的那一堆点拿出来，看看那个换上之后亏咧少！

排个序蛤，然后一条一条加上，到度数凑够就行。

### 实现部分

听上去很复杂喃，但是实现起来相当的快！

先开个结构体记下边，十分好用

```cpp
struct Edge {
	int u, v, w;
	inline bool operator < (const Edge &a) const {
		return w < a.w;
	}
} E[MAXM << 1];
```

然后打个我们最喜欢咧 **并查集板子**（啷个合并都行蛤，注意 **路径压缩**！）

之后先跳到读入处理，我们只直接连端点莫得 $s$ 的边，其他边 **取最小去重**。

```cpp
for (int i = 1; i <= M; ++ i) {
    cin >> u >> v >> w;
    if (u == S) Val[v] = min(Val[v], w);
    else if (v == S) Val[u] = min(Val[u], w);
    else Add_Edge(u, v, w);
}
```

最重点的东西来了蛤！魔改 **Kruskal** ，先是**找森林**的部分！

```cpp
sort(E + 1, E + tot + 1); // 边权排序！
for (int i = 1; i <= tot; ++ i) {
    fu = F(E[i].u), fv = F(E[i].v); // 找爸爸噻！
    if (fu == fv) continue; // 在一个家头就跳过

    if (Val[fu] > Val[fv]) swap(fu, fv); // 找到离 s 更近的 u
    f[fv] = fu, Ans += E[i].w; // 合并！然后直接连上 (u, v)
    if (Val[fv] < 1e9) V.push_back(Val[fv] - E[i].w);  // 记录远点的 v 蛤！
}
```

然后加边

```cpp
int Deg = 0; // 记录度数噻！
for (int i = 1; i <= N; ++ i) {
    if (f[i] != i || i == S) continue; // 非生成树根 / 源点 都不是要找的对象蛤！
    if (Val[i] > 1e9) exit(!bool(cout << "Impossible" << endl)); // 不连通喽！
    ++ Deg, Ans += Val[i]; // 直接，连，吧
}
// 判断度数可以凑得到不？
if (Deg > K || Deg + V.size() < K) exit(!bool(cout << "Impossible" << endl));
sort(V.begin(), V.end()); // 按亏得最少咧排序
for (int i = 0; i < K - Deg; ++ i) Ans += V[i]; // 凑齐度数蛤！

return Ans;
```

就结束喽！

**最后放个完整的代码，非常的规范！**

### **完整代码**

```cpp
#include <bits/stdc++.h>

const int MAXN = 50005;
const int MAXM = 500005;

using namespace std;

struct Edge {
	int u, v, w;
	inline bool operator < (const Edge &a) const {
		return w < a.w;
	}
} E[MAXM << 1];

int tot;

inline void Add_Edge (int u, int v, int w) {
	E[++ tot] = {u, v, w};
}

int f[MAXN], s[MAXN], Val[MAXN];

inline void Init (int N) {
	for (int i = 1; i <= N; ++ i) f[i] = i, s[i] = 1;
}

inline int F (int u) {
	return u == f[u] ? u : f[u] = F(f[u]);
}

inline void Merge (int u, int v) {
	u = F(u), v = F(v);
	if (u == v) return;
	if (s[u] < s[v]) swap(u, v);
	f[v] = u, s[u] += s[v];
}

int N, M, S, K;

inline int Kruskal (int Ans = 0, int Cnt = 0) {
	sort(E + 1, E + tot + 1), Init(N);
	int fu, fv;
	vector <int> V;
	
	for (int i = 1; i <= tot; ++ i) {
		fu = F(E[i].u), fv = F(E[i].v);
		if (fu == fv) continue;
		if (Val[fu] > Val[fv]) swap(fu, fv);
		f[fv] = fu, Ans += E[i].w;
		if (Val[fv] < 1e9) V.push_back(Val[fv] - E[i].w); 
	}
	int Deg = 0;
	for (int i = 1; i <= N; ++ i) {
		if (f[i] != i || i == S) continue;
		if (Val[i] > 1e9) exit(!bool(cout << "Impossible" << endl));
		++ Deg, Ans += Val[i];
	}
	if (Deg > K || Deg + V.size() < K) exit(!bool(cout << "Impossible" << endl));
	sort(V.begin(), V.end());
	for (int i = 0; i < K - Deg; ++ i) Ans += V[i];
	return Ans;
}

int u, v, w;

int main () {
	
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	memset(Val, 63, sizeof Val);
	
	cin >> N >> M >> S >> K;
	
	for (int i = 1; i <= M; ++ i) {
		cin >> u >> v >> w;
		if (u == S) Val[v] = min(Val[v], w);
		else if (v == S) Val[u] = min(Val[u], w);
		else Add_Edge(u, v, w);
	}
	
	cout << Kruskal() << endl;
	return 0;
}
```
