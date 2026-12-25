# [P5499 [LnOI2019] Abbi 并不想研学](https://www.luogu.com.cn/problem/P5499)
## 题意
给定一棵以 $1$ 为根，大小为 $n$ 的树。  
每一个点上有一个数，非叶节点为 $1$ 或 $0$，叶节点为 $1$ 到 $P-1$ 的整数。  

定义重儿子是子树大小最大的子节点，大小相同则编号小的优先。  
定义节点的权值为所有轻儿子所在重链的权值和或积（取决于节点的数字，$0$ 则为和，$1$ 则为积），叶子节点的权值为上面的数字。特别地，如果一个非叶节点没有轻儿子，忽略其权值。

有 $m$ 次操作，三种类型。  
1. 将某个叶子节点 $k$ 上面的数字改为 $V$。
2. 将某个非叶子节点 $k$ 的数字取反。
3. 查询某个节点 $k$ 所在重链中所有节点的权值和与权值积，要求对 $P=99991$ 取模。

## 分析 & 实现
首先看权值，有点绕，希望上面有解释清楚。  
既然查询权值，先想想怎么维护。

要求轻重儿子，自然要按照题意把重链剖出来，顺便标记一下节点是不是无轻儿子的非叶节点。  
我们考虑维护重链上面的权值的和与积。  

首先会想到用数据结构维护，比如分块/线段树/树状数组。但是这样带一个 log 或者根号，数据范围 $10^6$ 基本过不了。  
由于只用维护重链，相当于每一个查询的区间固定且每个位置有且仅有一个询问，可以直接开一个数组 $O(1)$ 维护。

这样我们就可以一次 dfs $O(n)$ 求出初始的权值了。

再来看看操作。  

查询很简单，把我们维护的链的权值和与积直接输出就行，重点看修改。  

先考虑如何在修改数字之后快速更新 $k$ 的权值。  
如果直接和 dfs 函数里一样再算一遍显然会炸，$k$ 底下挂了一堆轻儿子复杂度就会爆炸，所以我们要对每一个点维护数字为 $0$ 和为 $1$ 两种情况时的权值（代码内为 `wt[N][2]` 数组），修改的时候可以直接 $O(1)$ 赋值就行。  
特别地，叶子节点的两个权值都是点上的数字。相应地，我们维护链上权值的数组也要开两维（代码内为 `wr[N][2]` 数组，只有链顶节点的有用）。

我们再来考虑修改一个点上的数字，有哪些权值会受到影响。  

首先 $k$ 所在的重链会受到影响，我们需要消除其原来的影响，分别减和除原来 $k$ 的权值。  
但是由于取模，不能直接除，需要求出逆元。  
首先注意到 $99991$ 是一个不大的质数，快速幂比较慢，可以线性时间求出 $1$ 到 $P-1$ 的所有数的逆元（可参考 [OI Wiki](https://oi-wiki.org/math/number-theory/inverse/#%E7%BA%BF%E6%80%A7%E6%97%B6%E9%97%B4%E9%A2%84%E5%A4%84%E7%90%86%E9%80%86%E5%85%83)）。  

再由于重链的权值改变，链顶的父节点权值也会改变。  
所以需要修改 $k$ 及其部分祖先的权值。具体地，是 $k$ 和 $k$ 到根路径上所有轻边连接的两个节点中深度较小的节点（或者说求 $1$ 和 $k$ 的 LCA 时，$k$ 跳到过的所有点）。  
然后 $k$ 到根的路径上所有的重链权值也会跟着改变，跟着维护一下。

实现上，我们先向上跳，保存上述所有权值变化的点（这里我用了栈）。  
然后，按深度从小到大减掉被修改重链的贡献（边跳边改会导致贡献被多减）。  
再从 $k$ 一路往上修改这些点的权值和重链的权值。

这样就做完了。

预处理时间复杂度 $O(P+n)$ ，读入 $O(n+m)$，查询 $O(1)$，修改 $O(\log n)$。  
空间复杂度 $O(n+m+P)$。

还有一些注意事项：（我都 WA 过的点）  
- 维护重链权值的时候，应该特判没有轻儿子的非叶节点。  
- 以及注意模 $99991$ 情况下相乘可能爆 int，需要转 long long 或者直接开 long long。  
- 维护权值有点绕，可以参考代码和注释。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N = 1e6 + 10, P = 99991;//P*P爆int，记得转 long long
int n, m;
int head[N], nxt[N], to[N], cnte;
inline void addedge(int u, int v){
	nxt[++cnte] = head[u];
	head[u] = cnte;
	to[cnte] = v;
}
int fa[N], sz[N], dep[N], hson[N], top[N];
bool flag[N];//flag[u]=0说明u是一个没有轻儿子的非叶节点
void dfs1(int u){
	sz[u] = 1;
	dep[u] = dep[fa[u]] + 1;
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		dfs1(v);
		sz[u] += sz[v];
		if (!hson[u] || sz[hson[u]] < sz[v] || v < hson[u] && sz[v] == sz[hson[u]]) hson[u] = v;
	}
}
void dfs2(int u, int tp){
	top[u] = tp;
	if (!hson[u]){flag[u] = true; return;}//标记叶子节点
	dfs2(hson[u], tp);
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v != hson[u]) dfs2(v, v), flag[u] = true;//标记有轻儿子的非叶节点
	}
}
int wp[N], wr[N][2], wt[N][2];//wr表示重链的权值，wt表示点的权值，0是和，1是积，只有是链顶的节点的wr才有用
void dfs3(int u){
	wr[u][0] = wt[u][0] = 0;
	wr[u][1] = wt[u][1] = 1;
	if (!head[u]){//叶节点的特判
		wt[u][0] = wt[u][1] = wp[u];
		wr[top[u]][0] = (wr[top[u]][0] + wp[u]) % P;
		wr[top[u]][1] = (ll)wr[top[u]][1] * wp[u] % P;
		return;
	}
	dfs3(hson[u]);
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v == hson[u]) continue;
		dfs3(v);
		wt[u][0] = (wt[u][0] + wr[v][0]) % P;
		wt[u][1] = (ll)wt[u][1] * wr[v][1] % P;
	}
	if (!flag[u]) return;//没有标记的对重链没有贡献，直接结束
	wr[top[u]][0] = (wr[top[u]][0] + wt[u][wp[u]]) % P;//处理对所在重链的贡献
	wr[top[u]][1] = (ll)wr[top[u]][1] * wt[u][wp[u]] % P;
}
int inv[P + 5];
int stk[N], stktop;
void updt(int u, int val){
	if (!flag[u]) return;//没有贡献，直接退出
	//uu是所有权值变化的点，存到了栈里
	int uu = u;
	stk[0] = u;
	while (top[uu] != 1){
		uu = fa[top[uu]];
		stk[++stktop] = uu;
	}
	//从上往下清除被修改部分的贡献
	per(i, stktop, 1){
		int p = stk[i], pp = stk[i - 1];
		//显然u到根的每一条重链上都有一个权值变化的点，所以p被修改的轻儿子的重链就是上一个跳到的节点所在的重链
		//注意wr和wt的更新顺序
		wr[top[p]][0] = (wr[top[p]][0] - wt[p][wp[p]] + P) % P;//别写成wt[p][val]或者wt[p][val^1]了
		wr[top[p]][1] = (ll)wr[top[p]][1] * inv[wt[p][wp[p]]] % P;
		wt[p][0] = (wt[p][0] - wr[top[pp]][0] + P) % P;
		wt[p][1] = (ll)wt[p][1] * inv[wr[top[pp]][1]] % P;
	}
	int val1 = head[u] ? wt[u][wp[u]] : wp[u];//val1表示u的旧权值
	int val2 = head[u] ? wt[u][val] : val;//val2表示u的新权值
	wr[top[u]][0] = (wr[top[u]][0] - val1 + val2 + P) % P;//更新u所在重链
	wr[top[u]][1] = (ll)wr[top[u]][1] * inv[val1] % P * val2 % P;
	wp[u] = head[u] ? val : val2;//更新u上的数字
	rep(i, 1, stktop){//再从下往上更新权值
		int p = stk[i], pp = stk[i - 1];
		//同上，注意wr和wt的更新顺序
		wt[p][0] = (wt[p][0] + wr[top[pp]][0]) % P;
		wt[p][1] = (ll)wt[p][1] * wr[top[pp]][1] % P;
		wr[top[p]][0] = (wr[top[p]][0] + wt[p][wp[p]]) % P;
		wr[top[p]][1] = (ll)wr[top[p]][1] * wt[p][wp[p]] % P;//别写成wt[p][val]或者wt[p][val^1]了
	}
	stktop = 0;//记得清空栈
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	inv[1] = 1;
	rep(i, 2, P - 1) inv[i] = (P - (ll)inv[P % i] * (P / i) % P) % P;//线性预处理逆元
	cin >> n >> m;
	rep(i, 2, n) cin >> fa[i], addedge(fa[i], i);
	rep(i, 1, n) cin >> wp[i];
	dfs1(1);
	dfs2(1, 1);
	dfs3(1);
	while (m--){
		int c, k, v;
		cin >> c >> k;
		if (c == 1) cin >> v, updt(k, v);
		else if (c == 2) updt(k, wp[k] ^ 1);
		else cout << wr[top[k]][0] <<  ' ' << wr[top[k]][1] <<  '\n';
	}
	return 0;
}
```
