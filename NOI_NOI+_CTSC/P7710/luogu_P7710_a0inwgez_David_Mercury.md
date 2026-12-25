提供一种更好写和好想的 $O(n)$ 空间写法。

感谢机房同学 @[haozexu](https://www.luogu.com.cn/user/555833) 帮助讨论做法以及实现代码。

与其他方法一样，我们需要使用根号分治，将 $x \le B$ 以及 $x > B$ 的修改操作分开讨论。

以下推导视 $n, m$ 同阶。

### 1. $x \le B$

这里采用的算法其实和第一篇题解相同：在 DFS 序上分块；对于散块，我们暴力扫描每一个点 $i$，假如检索到其深度有 $d_i \bmod x = y$，便更新单点贡献数组 $c_i$；对于整块，我们只需要对每一个块 $p$ 开一个标记数组 $b_{p, x, y}$，记录对于所有深度满足模 $x$ 余 $y$ 的块内点的贡献和。

但是这样空间复杂度是 $O(n \sqrt n)$ 的，怎么办？考虑对每一个块做离线，这样我们单次就只用维护一个 $B \times B$ 的数组了。

### 2. $x > B$

如果你看过第一篇题解，你就可以知道这里是不能用“对每一块离线”这种简单方法优化的。

我们考虑使用操作分块。将每 $B$ 个操作分为一块，那么对于每一个询问操作，其容易通过直接扫描的方式得到同一块内的修改操作的贡献。再累加上之前操作块的贡献，我们便能得到答案。

于是现在的问题是，我们应该怎样以单次 $O(n)$ 的复杂度，处理出一个大小为 $B$ 的操作块对每个点 $i$ 的贡献。

考虑这么一种暴力做法：枚举块内的每一个修改操作，并将插入到 $n/B$ 个可能被影响到的深度中。然后扫描每个深度，将被插入到该深度中的所有修改操作用差分拆成两个操作，再按照它们的 DFS 序排序，最后扫一遍做前缀和即可。

上面做法的问题在直接排序是带个 log 的。我们考虑：先对这 $B$ 个修改操作按照 DFS 序排序，再将它们插入到那 $n/B$ 个深度中。这样，由于一共只有 $O(n)$ 个修改操作，排序的总复杂度只会是 $O(n \log n)$ 的。

### 3. 实现

基本不卡常。唯一的问题是在 $x > B$ 的情况下我们需要用到 vector 数组，把这个替换成静态数组就能过了。

代码：

```
#include<bits/stdc++.h>
#define PR pair<int, int>
#define fi first
#define se second
using namespace std;

const int MAXN = 3e5+5, MAXB = 600;
int n, q, q1, q2, q3, dfn_tot, B = 550, ans[MAXN], fa[MAXN], id[MAXN], sz[MAXN], d[MAXN], dfn[MAXN];
vector<int> edge[MAXN];

struct Q_Node{
	int op, a, x, y, z;
} Q1[MAXN], Q2[MAXN];

inline int Read(){
	int x = 0;
	char c = getchar();
	while(!isdigit(c))	c = getchar();
	while(isdigit(c))	x = x*10+c-'0', c = getchar();
	return x;
}

inline void Write(int x){
	if(x/10)	Write(x/10);
	putchar(x%10+'0');
	return;
}

inline void DFS(int x){
	dfn[x] = ++dfn_tot, id[dfn[x]] = x, sz[x] = 1;
	for(int to : edge[x])	d[to] = d[x]+1, DFS(to), sz[x] += sz[to];
	return;
}

//-----

int T, L[MAXN], R[MAXN];

inline void Prework(){
	T = n/B;
	for(int i = 1; i <= T; i++)	L[i] = R[i-1]+1, R[i] = L[i]+B-1;
	if(R[T] < n)	++T, L[T] = R[T-1]+1, R[T] = n;
	return;
}

//-----

int b[MAXB][MAXB], c[MAXN];

inline void Solve_Small(){
	for(int i = 1; i <= T; i++){
		for(int j = 1; j <= B; j++)
			for(int k = 0; k < j; k++)	b[j][k] = 0;
		for(int j = 1; j <= q1; j++){
			if(Q1[j].op == 1){
				int l = dfn[Q1[j].a], r = l+sz[Q1[j].a]-1;
				if(r < L[i] or l > R[i])	continue;
				if(l <= L[i] and R[i] <= r)	b[Q1[j].x][Q1[j].y] += Q1[j].z;
				else{
					l = max(l, L[i]), r = min(r, R[i]);
					for(int k = l; k <= r; k++)
						if(d[id[k]]%Q1[j].x == Q1[j].y)	c[k] += Q1[j].z;
				}
			}
			else{
				if(dfn[Q1[j].a] < L[i] or dfn[Q1[j].a] > R[i])	continue;
				ans[Q1[j].x] += c[dfn[Q1[j].a]];
				for(int k = 1; k <= B; k++)
					ans[Q1[j].x] += b[k][d[Q1[j].a]%k];
			}
		}
	}
	return;
}

//-----

int v[MAXN], cnt[MAXN], head[MAXN];
PR vec[MAXN];//B * n/B = n
vector<int> qwq[MAXN];//相同深度的点，按照 dfn 排序。 

inline bool Cmp1(Q_Node x, Q_Node y){
	return dfn[x.a] < dfn[y.a];
}

inline bool Cmp2(Q_Node x, Q_Node y){
	return dfn[x.a]+sz[x.a] < dfn[y.a]+sz[y.a];
}

inline void Reconstruct(vector<Q_Node> &C){
	sort(C.begin(), C.end(), Cmp1);
	for(Q_Node i : C)
		for(int j = i.y; j <= n; j += i.x)	++cnt[j];
	for(int i = 0; i <= n; i++)	head[i+1] = head[i]+cnt[i], cnt[i] = 0;
	for(Q_Node i : C)
		for(int j = i.y; j <= n; j += i.x)	vec[head[j]+cnt[j]++] = {dfn[i.a], i.z};
	for(int i = 0; i <= n; i++){
		if(!cnt[i])	continue;
		int sum = 0, k = 0;
		for(int j : qwq[i]){
			while(k < cnt[i] and vec[head[i]+k].fi <= j)	sum += vec[head[i]+k++].se;
			v[j] += sum;
		}
		head[i] = cnt[i] = 0;
	}
	sort(C.begin(), C.end(), Cmp2);
	for(Q_Node i : C)
		for(int j = i.y; j <= n; j += i.x)	++cnt[j];
	for(int i = 0; i <= n; i++)	head[i+1] = head[i]+cnt[i], cnt[i] = 0;
	for(Q_Node i : C)
		for(int j = i.y; j <= n; j += i.x)	vec[head[j]+cnt[j]++] = {dfn[i.a]+sz[i.a], -i.z};
	for(int i = 0; i <= n; i++){
		if(!cnt[i])	continue;
		int sum = 0, k = 0;
		for(int j : qwq[i]){
			while(k < cnt[i] and vec[head[i]+k].fi <= j)	sum += vec[head[i]+k++].se;
			v[j] += sum;
		}
		head[i] = cnt[i] = 0;
	}
	return;
}

inline void Solve_Big(){
	for(int i = 1; i <= n; i++)	qwq[d[i]].push_back(dfn[i]);
	for(int i = 0; i <= n; i++)	sort(qwq[i].begin(), qwq[i].end());
	vector<Q_Node> C;
	for(int i = 1; i <= q2; i++){
		if(Q2[i].op == 1)	C.push_back(Q2[i]);
		else{
			ans[Q2[i].x] += v[dfn[Q2[i].a]];
			for(Q_Node j : C)
				if(dfn[j.a] <= dfn[Q2[i].a] and dfn[Q2[i].a] < dfn[j.a]+sz[j.a] and d[Q2[i].a]%j.x == j.y)
					ans[Q2[i].x] += j.z;
		}
		if(C.size() > B)	Reconstruct(C), C.clear();
	}
	return;
}

//-----

int main(){
//	freopen("P7710.in", "r", stdin);
//	freopen("qwq.out", "w", stdout);
	n = Read(), q = Read();
	for(int i = 2; i <= n; i++)	scanf("%d", fa+i), edge[fa[i]].push_back(i);
	DFS(1);
	for(int i = 1; i <= q; i++){
		int op; scanf("%d", &op);
		if(op == 1){
			int a = Read(), x = Read(), y = Read(), z = Read();
			y = (d[a]+y)%x;
			if(x <= B)	Q1[++q1] = {op, a, x, y, z};
			else		Q2[++q2] = {op, a, x, y, z};
		}
		else{
			int a = Read();
			Q2[++q2] = Q1[++q1] = {op, a, ++q3};
		}
	}
	Prework();
	Solve_Small();
	Solve_Big();
	for(int i = 1; i <= q3; i++)	Write(ans[i]), putchar('\n');
	
	return 0;
}
```
