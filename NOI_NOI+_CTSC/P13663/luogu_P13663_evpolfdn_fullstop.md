第一篇紫题题解，记录一下。

[题目传送门](https://www.luogu.com.cn/problem/P13663)

[博客查看](https://www.cnblogs.com/fullstop/articles/23548969)

# 正文

## 题目大意

假定我们现在已经执行到了第 $i$ 步，构成了一颗树 $T_i$，现在分析一下求什么。

首先，对于某个节点 $u$ 有一个权值 $f_u = \operatorname{mex}\{f_v \mid v \in T_u\}$，并且当节点 $v$ 为叶子节点时 $f_v = 0$。

其次，对于当前的树 $T_i$ 来说，我们需要求一个值 $\sum_{j = 1}^{i} a_j \times f_j$。

## 题目分析

先考虑一下这个 $f_u$ 它到底是个什么，很显然，对于 $T_u$ 这棵树中，他所有的节点的 $f_v$ 一定是一个连续的数值，所以可以稍微转换一下 $f_u = \max_{v\in T_u} f_v$，也就是当前这棵树 $T_u$ 内最深的一个叶子节点到点 $u$ 的距离。

那我们维护的 $f_u$ 就是当前某一个节点 $u$ 为根的子树的**最大深度**减去当前这个节点**本身的深度**。

自己的深度好维护，直接就是在它的父节点上加一。

考虑如何解决子树内**最大深度**，一个美好的想法就是，在当前新加入的节点 $i$ 开始往上走，直到走到一个节点 $u$ 使得它原本的**最大深度**大于了 $dep_i$ 就停止更新，显而易见这样的算法会被链卡成 $\mathcal{O}(q^2)$。

既然是向上找到树顶，一段链处理，我们可以轻易的想到树链剖分，但是向上找第一个满足的这个过程也是 $\mathcal{O}(\log q)$ 级别的，总时间复杂度为 $\mathcal{O}(q \log q)$，但是这里的数据范围确是 $q \le 5  \times 10^6$。显然时间复杂度不是很正确，这个时候就可以引入我的想法了（其实是不会正解的树剖写法）。

### $\mathcal{O}(q \ \alpha(q))$ 的算法

考虑直接先把原树建出来，之后考虑每一个节点的贡献。

我们选定一个节点 $u$ 考虑它在什么时候会将自己的节点权值 $a_u$ 累加到答案当中。如果此时新加入的点 $i$ 在 $u$ 的子树内，并且它是子树这个深度中**编号最小**的节点。

不妨想到，对于新加入的节点 $i$，影响它的也就只有**同一层**中，比它编号小的节点。对于每一个同层中编号比它小的节点，能影响到的也就是两个节点的 LCA，往上走，当前新加入的节点 $i$ 也就没法让它的权值更新在答案中了。

说到这里，我们要求的就变成了每一次加入一个节点 $i$ 后，求**同一层深度**中，所有编号比 $i$ 小的**深度最大**的 LCA，然后将 $i$ 的父节点到满足条件 LCA 的更深一层的所有节点权值累加进答案（注：LCA 本身的权值已经被节点编号更小的加过一遍了）。

现在的复杂度的瓶颈就在如何求这个 LCA 了。首先有一个很神奇的性质，对于某一层深度的节点 $u$ 来讲，左右任意一边离它位置更近的节点一定比同侧离它更远的 LCA 更深。转换一下，要求的也就变成了同一深度中，按树的形态左右两边每一侧第一个编号比他小的节点，然后选取 LCA 更深的节点。

考虑一下这个 LCA 怎么求，正常在线的方法肯定是不行的了，毕竟 $\mathcal{O}(q \log q)$ 大抵因该是跑不过的。这就要引出一个非常妙的解法 Tarjan 离线求 LCA。时间复杂度为 $\mathcal{O}(q \ \alpha(q))$。具体的看代码。

# code

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
using namespace std;

char buf[1<<20], *p1, *p2;
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1<<20, stdin)), *p1++)

inline int read(){
	int x = 0, f = 1;
	char ch = gc();
	while(ch < '0' || ch > '9'){
		if(ch == '-')f = -1;
		ch = gc();
	}
	while('0' <= ch && ch <= '9'){
		x = (x << 1) + (x << 3) + (ch - '0'); // x = x * 10 + ch - '0'
		ch = gc();
	}
	return x * f;
}

inline void write(int x){
	if(x < 0)putchar('-'), x = -x;
	if(x > 9)write(x / 10);
	putchar(x % 10 + '0');
}

// 快读快写，没什么好说的

const int N = 5e6 + 5, mod = 1e9 + 7;

int n, a[N];

int fa[N], dep[N], max_dep;
// fa[i]：节点 i 的父亲
// dep[i]：节点 i 的深度，根节点深度为 1
// max_dep：最大深度

ll pref[N], ans;
// pref[i]：从根到节点 i 的 a 值前缀和
// ans：累计答案

int edge_head[N], edge_nxt[N], edge_to[N], edge_cnt;
// 链式前向星存树边

inline void add_edge(int u, int v){
	edge_nxt[++edge_cnt] = edge_head[u];
	edge_head[u] = edge_cnt;
	edge_to[edge_cnt] = v;
} // 添加一条有向边

int dfn[N], dfn_cnt;
int dep_head[N], dep_nxt[N], dep_tail[N];

/*
    第一遍 dfs：
    1. 计算深度 dep
    2. 计算根到当前节点的前缀和 pref
    3. 计算 dfs 序 dfn
    4. 把同一深度的节点按 dfs 序串起来
*/
inline void dfs1(int u, int f){
	dep[u] = dep[f] + 1;
	max_dep = max(max_dep, dep[u]);

	pref[u] = pref[f] + a[u];

	dfn[u] = ++dfn_cnt;

	// 把 u 插入到深度 dep[u] 的链表中
	if (dep_head[dep[u]] == -1) {
		dep_head[dep[u]] = u;
		dep_tail[dep[u]] = u;
		dep_nxt[u] = -1;
	} else {
 		dep_nxt[dep_tail[dep[u]]] = u;
		dep_tail[dep[u]] = u;
		dep_nxt[u] = -1;
	}

	// 递归遍历所有儿子
	for(int e = edge_head[u];e != -1; e = edge_nxt[e]){
		int v = edge_to[e];
		dfs1(v, u);
	}
}

int Lv[N], Rv[N], best_anc[N];
int q_head[N<<1], q_nxt[N<<1], q_to[N<<1], q_info[N<<1], q_cnt;
int arr[N], k;
stack<int>stk;

int anc[N], dsu[N];
bool vis[N];

// 并查集查找，带路径压缩
inline int find(int x){
	if(x == dsu[x])return x;
	dsu[x] = find(dsu[x]);
	return dsu[x];
}

/*
    第二遍 dfs：Tarjan 离线求 LCA
    这里树上询问已经全部挂到 q_head 中。
*/
inline void dfs2(int u){
	dsu[u] = anc[u] = u;

	// 先递归处理所有儿子
	for(int e = edge_head[u];e != -1;e = edge_nxt[e]){
		int v = edge_to[e];
		dfs2(v);

		// 子树 v 处理完后，把 v 所在集合合并到 u 上
		dsu[find(v)] = anc[find(u)] = u;
	}

	// 标记 u 已经访问完
	vis[u] = 1;

	int lca, v;

	// 处理挂在 u 上的询问
	for(int e = q_head[u];e != -1;e = q_nxt[e]){
		int que = q_to[e]; // 询问的另一个端点

		// 如果另一个端点还没访问完，暂时不能求 LCA
		if(!vis[que]) continue;

		// Tarjan 求 LCA：当前询问的 LCA 是 anc[find(que)]
		lca = anc[find(que)];
		v = q_info[e]; // 这个询问用来更新节点 v 的 best_anc

		// 取深度最大的 LCA
		if(dep[lca] > dep[best_anc[v]])
			best_anc[v] = lca;
	}
}

int main(){
	n = read();
	n += 1;
	a[1] = read();

	// 初始化
	for(int i = 1;i <= n;i ++){
		vis[i] = anc[i] = dsu[i] = Lv[i] = Rv[i] = 0;
		q_head[i] = dep_head[i] = edge_head[i] = -1;
	}

	// 读入节点 2 ~ n 的父亲和权值，并建树
	for(int i = 2;i <= n;i ++){
		fa[i] = read();
		a[i] = read();
		add_edge(fa[i], i);
	}

	max_dep = fa[1] = dfn_cnt = pref[0] = dep[0] = 0;

	// 第一遍 dfs：预处理深度、前缀和、dfs 序、同层链表
	dfs1(1, 0);

	q_cnt = 0;

	/*
		对每一层分别处理：
		1. 取出该层所有节点 arr[1..k]
		2. 用单调栈求每个节点左边最近的、编号更小的同层节点 Lv
		3. 用单调栈求每个节点右边最近的、编号更小的同层节点 Rv
		4. 对每个 u，如果 Lv[u] 存在，就产生询问 (u, Lv[u])
		   如果 Rv[u] 存在，就产生询问 (u, Rv[u])
		   这些询问用来求 LCA，并更新 best_anc[u]
	*/
	for(int d = 1;d <= max_dep;d ++){
		k = 0;

		// 把深度为 d 的所有节点按 dfs 序放入 arr
		for(int e = dep_head[d];e != -1; e = dep_nxt[e])
			arr[++k] = e;

		// 只有一个节点，不需要找左右
		if(k <= 1) continue;

		/*
			从左往右扫描，求左边最近的、节点编号更小的节点。
			栈中维护的是下标。
			因为要求编号更小，所以当栈顶节点编号 >= 当前节点 v 时弹出。
		*/
		while(!stk.empty())stk.pop();

		for(int i = 1; i <= k; i++){
			int v = arr[i];

			// 弹出所有编号 >= v 的节点
			while(!stk.empty() && arr[stk.top()] >= v) stk.pop();

			if(!stk.empty()) Lv[v] = arr[stk.top()];
			else Lv[v] = 0;

			stk.push(i);
		}
    
		while(!stk.empty()) stk.pop();

		for(int i = k; i >= 1; i--){
			int v = arr[i];

			while(!stk.empty() && arr[stk.top()] >= v) stk.pop();

			if(!stk.empty()) Rv[v] = arr[stk.top()];
			else Rv[v] = 0;

			stk.push(i);
		}

		/*
			把询问挂到链上。
			询问的两个端点是 v 和 Lv[v] 或 Rv[v]。
			为了 Tarjan 方便，令 dfn 较大的端点作为挂询问的节点 y，
			另一个端点 x 存到 q_to 中。

			q_info 记录这个询问要更新哪个节点的 best_anc。
			这里询问是由 v 产生的，所以 q_info = v。
		*/
		for(int i = 1;i <= k;i ++){
			int v = arr[i];

			// 如果左边存在编号更小的同层节点
			if(Lv[v]){
				int x = v, y = Lv[v];
				if(dfn[x] > dfn[y]) swap(x, y);

				q_nxt[++q_cnt] = q_head[y];
				q_to[q_cnt] = x;
				q_head[y] = q_cnt;
				q_info[q_cnt] = v;
			}

			// 如果右边存在编号更小的同层节点
			if(Rv[v]){
				int x = v, y = Rv[v];
				if(dfn[x] > dfn[y]) swap(x, y);

				q_nxt[++q_cnt] = q_head[y];
				q_to[q_cnt] = x;
				q_head[y] = q_cnt;
				q_info[q_cnt] = v;
			}
		}
	}

	// 第二遍 dfs：用 Tarjan 离线算法求出所有询问的 LCA
	// 并把每个节点的 best_anc 更新为相关 LCA 中深度最大的那个
	dfs2(1);

	/*
		统计答案：
		对节点 i = 2 ~ n，
		ans 累加 pref[fa[i]] - pref[best_anc[i]]。

		pref[x] 表示根到 x 的权值和。
		所以 pref[fa[i]] - pref[best_anc[i]] 表示：
		从 best_anc[i] 下面到 fa[i] 这一段路径上的权值和。
	*/
	for(int i = 2;i <= n;i ++){
		ans += pref[fa[i]] - pref[best_anc[i]];

		// 每次输出当前累计答案对 mod 取模后的结果
		write(ans %= mod);
		putchar('\n');
	}

	return 0;
}
```
:::
