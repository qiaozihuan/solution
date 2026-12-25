方法：树剖 + 遍历线段树。

将题目给定的区间 $[x,y]$ 利用树剖 + 普通线段树分解为线段树上的节点，注意不是权值线段树。我们在得到的每个节点添加一个 $z$，也就是目标救济粮，代表 **线段树以该节点为根的子树的所有叶子** 都分配到了一袋救济粮 $z$。

可以发现这是线段树每个节点唯一需要存储的内容，因此我们可以直接开个 `vector` 数组当作线段树。

处理完所有操作后，**前序遍历线段树**。

首先我们开个桶 $co[N]$ 代表当前各个种类救济粮的数量。每当遍历到一个节点，我们将这个节点存储的所有 $z$ 全部取出，然后令 `co[z]++`，同时更新当前数量最多的救济粮种类。然后分别前往该节点的左右儿子，直到抵达叶子节点，输出当前数量最多的救济粮种类。

当然，也需要**回溯**。再次遍历该节点存储的所有 $z$，并使 `co[z]--`。同时回溯当前数量最多的救济粮种类。代码如下：

```cpp
void dfs(int l, int r, int p, int c) // p代指最多的救济粮的数量，c代表最多的救济粮的种类
{
	int cur = magic(l, r), mid = l + r >> 1; // cur 代表当前节点下标
	for(int u : b[cur]) // 遍历存储的所有 z
	{
		co[u]++;
		// 更新答案
		if(co[u] > p) p = co[u], c = u;
		else if(co[u] == p) c = min(u, c);
	}
	if(l == r) ans[rk[l]] = c; // 抵达叶子节点，记录答案
	else dfs(l, mid, p, c), dfs(mid + 1, r, p, c); // 否则进入子节点
	for(int u : b[cur]) co[u]--; // 回溯
}
```

可以发现线段树上，每个节点存储的信息仅会对其所有后代生效，因为向上离开该节点前总是会回溯。也就是子节点不对父节点产生影响。

复杂度分析：首先，树剖能将树上的一条路径分解为 $\mathcal{O}(\log N)$ 个 $id$ 连续的区间，而线段树又能将一个区间分解为树上的 $\mathcal{O}(\log N)$ 个节点。因此一条路径最终会被分解为 $\mathcal{O}(\log^2N)$ 个线段树上的节点。总共有 $M$ 次操作，因此此处时空复杂度均为 $\mathcal{O}(M\log^2N)$。最后遍历线段树时，我们遍历了每个节点一次，遍历了之前存储下来的信息，每个两次，因此时间复杂度为 $\mathcal{O}(N+M\log^2N)$

总CODE:

```cpp
#include <bits/stdc++.h>
using namespace std;
#define rem(A, ...) \
	{ \
		vector ${__VA_ARGS__}; \
		A.erase(remove_if(A.begin(), A.end(), [&](auto &T) { return find($.begin(), $.end(), T) != $.end(); }), A.end()); \
	}
using vint = vector<int>;
inline constexpr int magic(int x, int y) { return x + y | x != y; } // 两倍空间线段树技巧
constexpr int ar = 100100;
int n, m, t, x, y, zl, zr, z, co[ar]{}, ans[ar], rk[ar];
struct s
{
	int id, hs = 0, siz = 1, dp, fa, top;
	vint o;
} a[ar];
int dfs1(int cur, int fa, int dp)
{
	a[cur].dp = dp, a[cur].fa = fa;
	if(fa) rem(a[cur].o, fa); // 删除指向父亲的边
	int ma = 0;
	for(int u : a[cur].o)
	{
		int siz = dfs1(u, cur, dp + 1);
		if(siz > ma) a[cur].hs = u, ma = siz;
		a[cur].siz += siz;
	}
	return a[cur].siz;
}
void dfs2(int cur, int top)
{
	static int id = 1;
	if(!top) top = cur;
	a[cur].top = top;
	a[cur].id = id++;
	rk[id - 1] = cur;
	if(!a[cur].hs) return;
	dfs2(a[cur].hs, top);
	for(int u : a[cur].o)
	{
		if(u == a[cur].hs) continue;
		dfs2(u, 0);
	}
}
// 以上都是树剖环节
vint b[ar * 2]; // 线段树节点
vector<pair<int, int>> q;
void declpath(int x, int y) // 将路径分解为区间，存储至 q
{
	q.clear();
	int l, r;
	while(a[x].top != a[y].top)
	{
		if(a[a[x].top].dp > a[a[y].top].dp)
		{
			l = a[a[x].top].id, r = a[x].id;
			x = a[a[x].top].fa;
		}
		else l = a[a[y].top].id, r = a[y].id, y = a[a[y].top].fa;
		q.emplace_back(l, r);
	}
	q.emplace_back(min(a[x].id, a[y].id), max(a[x].id, a[y].id));
}
void ins(int l, int r) // 根据 zl 和 zr 更新线段树
{
	int cur = magic(l, r);
	if(zl <= l && r <= zr) return b[cur].emplace_back(z), ({});
	if(l > zr || r < zl) return;
	int mid = l + r >> 1;
	ins(l, mid), ins(mid + 1, r);
}
void dfs(int l, int r, int p, int c) // p代指最多的救济粮的数量，c代表最多的救济粮的种类
{
	int cur = magic(l, r), mid = l + r >> 1; // cur 代表当前节点下标
	for(int u : b[cur]) // 遍历存储的所有 z
	{
		co[u]++;
		// 更新答案
		if(co[u] > p) p = co[u], c = u;
		else if(co[u] == p) c = min(u, c);
	}
	if(l == r) ans[rk[l]] = c; // 抵达叶子节点，记录答案
	else dfs(l, mid, p, c), dfs(mid + 1, r, p, c); // 否则进入子节点
	for(int u : b[cur]) co[u]--; // 回溯
}
auto &so$ve()
{
	cin >> n;
	cin >> m;
	for(int i = 1; i < n; i++) cin >> x >> y, a[x].o.emplace_back(y), a[y].o.emplace_back(x);
	dfs1(1, 0, 0);
	dfs2(1, 1);
	int x, y, w;
	while(m--)
	{
		cin >> x >> y >> w;
		declpath(x, y);
		for(auto [l, r] : q) // 将分解得到的区间插入线段树
		{
			assert(l <= r);
			zl = l, zr = r, z = w;
			ins(1, n);
		}
	}
	dfs(1, n, 0, 0);
	for(int i = 1; i <= n; i++) cout << ans[i] << endl;
	/*






	*/
	return cout;
}

decltype(stoi("")) main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	int t = 1;
#ifdef MULTI_TEST
	cin >> t;
#endif
	while(t--)
	{
		so$ve();
		t ? cout << endl : cout;
	}
}
```

另外，代码中出现的将线段树节点编号方法可以让线段树只需要两倍空间。`({})` 应该是 g++ 内最短的 `void` 类型变量。

Bonus: [P1600 [NOIP 2016 提高组] 天天爱跑步](https://www.luogu.com.cn/problem/P1600)
方法几乎一样
