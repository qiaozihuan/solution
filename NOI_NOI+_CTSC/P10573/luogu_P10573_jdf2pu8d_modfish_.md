## 思路
首先有一件显然的事情：无论 $k$ 为多少，最后总能转换为 $k=1$ 的问题。这是因为，如果两个点之间满足 $\lvert a_x-a_y\rvert=k$，那么它们模 $k$ 的余数相同，所以只有模 $k$ 余数相同的点之间可以进行操作。那么，我们仅保留 $u\bmod k=v\bmod k$ 的边，就可以转换为对若干个连通块进行 $k=1$ 的操作了（每个点的 $a_i$ 均除以 $k$ 并上取整即可）。

那么，我们只需考虑 $k=1$ 的情形。

因为每次操作发生在数值相邻的两个点中，故 $a_x$ 的变化是连续的。所以，在 $s$ 确定时，大于 $s$ 的一定只会变小（否则变不回来），小于 $s$ 的一定只会变大。且不可能有大于 $s$ 的变成小于 $s$ 的，也不可能有小于 $s$ 的变成大于 $s$ 的。所以对大于、小于 $s$ 的点可以分开看待。

实际上，整个过程可以看作一个“感染”过程：一开始，若某个点 $x$（假定 $x<s$）与 $x+1$ 相邻，则 $x$ 可以变成 $x+1$，它们组成了一个 $x+1$ 的连通块；若这个连通块与 $x+2$ 相邻，则 $x+2$ 可以把它们都“感染”成 $x+2$，组成一个 $x+2$ 的连通块。依此类推，直到形成一个 $y$ 的连通块时，$y+1$ 与该连通块不相邻了，那么这个连通块也就无法被“感染”成 $y+1$ 了。

我们发现，在这样形成的连通块中，若 $x\le z\le y$，所有原来比 $z$ 小的点都可以被“感染”成 $z$，这是一个十分有趣的性质。假设我们从点 $L$ 开始，按上述方法扩张，最后形成的连通块包含 $s$，那么编号在 $L$ 到 $s$ 之间的每个点都可以被“感染”成 $s$。

对于 $x>s$ 的点同理，也可以扩张成一个连通块。若从点 $R$ 开始，从大往小扩张，最后形成的连通块包含 $s$，则编号在 $s$ 到 $R$ 之间的所有点都可以被“感染”成 $s$。

如果我们能找到最小的 $L$ 和最大的 $R$，那就非常好了。那么如何找呢？

不妨从 $x_0=1$ 开始，从小往大扩张，最后形成连通块的最大值记为 $x_1-1$。然后再从 $x_1$ 继续扩张，依此类推。容易发现，这样只要找到 $x_i\le s<x_{i+1}$，则 $L=x_i$。同理，从 $y_0=n$ 开始，从大往小扩张，最后形成的连通块的最小值记为 $y_1+1$，再从 $y_1$ 继续扩张。同理，这样若 $y_{i+1}<s\le y_i$，则 $R=y_i$。

如何寻找 $x_i,y_i$ 呢？考虑 BFS。先将 $1$ 的所有相邻的点扔进一个小根堆中，每次从中取出最小的。记上次取出的为 $pre$，若取出的 $now=pre+1$，说明这个连通块还可以继续扩张，则再把 $now$ 的所有相邻的点扔进堆中（注意已经在堆中的和比 $now$ 小的就不必扔了）；若 $now\ne pre+1$，说明此连通块已经扩张到极限了，退出去，再从 $pre+1$ 开始 BFS。这样，每次开始 BFS 的那个点就是 $x_i$。对 $y_i$ 同理。

接下来，枚举 $s$，找到其对应的 $L,R$，答案是否就是 $R-L+1$ 呢？

并不是。我们分以下情况讨论：

- $L<s<R$。此时，答案为 $R-L+1$。

- $L=s=R$。此时，答案为 $1$。

- $L=s<R$ 或 $L<s=R$。这两种情况比较复杂，后面再讨论。

先看第一种。设 $L=x_i,R=y_j$，则显然 $[L,s]$ 和 $[s,R]$ 都可以变成 $s$，那么，其他的点就不能变成 $s$ 了吗？

一定不可能。以 $[x_{i-1},x_i-1]$ 中的点为例，根据 $x$ 的获取过程，这个连通块中的点都恰好可以变成 $x_i-1$，而不可以变成 $x_i$，更不可能变成 $s$。同理 $[y_i+1,y_{i-1}]$ 中的点不可能变成 $y_i$，也不可能变成 $s$。

第二种与第一种类似，不讨论。

对于第三种，以 $L=s<R$ 为例。仍设 $L=x_i,R=y_j$。如果按照第一种的讨论，这种看上去也符合，但为什么并非如此呢？

考虑 $[x_{i-1},x_i-1]$ 中的点，这里面的点都可以变成 $x_i-1$，也即 $s-1$。注意，这只是说在**只对 $[x_{i-1},x_i-1]$ 中的点进行操作**的条件下，这些点不可能变成 $s$。但如果我们对 $[s,R]$ 中的点进行操作，情况便有所不同：值为 $s$ 的点的数量增多了，它们形成了一个新的连通块——$[s,R]$（容易证明这一定是一个连通块）。如果 $[s,R]$ 中的点与 $[x_{i-1},x_i-1]$ 中的点有连边，那么 $[x_{i-1},x_i-1]$ 中的 $s-1$ 都可以变成 $s$，则总答案为 $R-x_{i-1}+1$。

对于 $L<s=R$ 的情况是类似的。现在，我们如何判断 $[a,b]$ 中的点与 $[c,d]$ 之间的点是否有连边呢？

考虑建立平面直角坐标系，每一条边 $(u,v)$ 均可看做点 $(u,v)$。则该问题转换为在 $x\in[a,b],y\in[c,d]$ 的区域内有没有点，是一个二维数点问题，可以离线用树状数组做。~~试过了在线动态开点线段树 TLE 了~~。

总时间复杂度 $O((n+m)\log n)$。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 4e5 + 5;

int n, m, k;
vector<int> G[maxn];
int vis[maxn], inq[maxn];
int st1[maxn], st2[maxn], tp1 = 0, tp2 = 0;
priority_queue<int, vector<int>, greater<int> > q1;
priority_queue<int> q2;
int ans[maxn], wait[maxn], r1[maxn], r2[maxn], res[maxn], qq = 0;
struct node{
	int l, r, x, id, tp;
}qs[maxn];
int tr[maxn];

bool cmp(node x, node y){
	return x.x < y.x;
}
void init(int n){
	for(int i = 1; i <= n; i ++) tr[i] = 0;
}
void upd(int id, int n, int r){
	if(id < 1 || id > n) return;
	for(int i = id; i <= n; i += i & -i) tr[i] += r;
}
int query(int id, int n){
	if(id < 1 || id > n) return 0;
	int s = 0;
	for(int i = id; i > 0; i -= i & -i) s += tr[i];
	return s;
}

void bfs1(int st){
	q1.push(st);
	inq[st] = 1;
	int pre = 0;
	while(!q1.empty()){
		int x = q1.top();
		if(x != st && x != pre + k) break;
		q1.pop();
		vis[x] = 1, pre = x;
		for(int i = 0; i < G[x].size(); i ++){
			int j = G[x][i];
			if(inq[j]) continue;
			inq[j] = 1;
			q1.push(j);
		}
	}
	while(!q1.empty()) inq[q1.top()] = 0, q1.pop();
}
void bfs2(int st){
	q2.push(st);
	inq[st] = 1;
	int pre = 0;
	while(!q2.empty()){
		int x = q2.top();
		if(x != st && x != pre - k) break;
		q2.pop();
		vis[x] = 1, pre = x;
		for(int i = 0; i < G[x].size(); i ++){
			int j = G[x][i];
			if(inq[j]) continue;
			inq[j] = 1;
			q2.push(j);
		}
	}
	while(!q2.empty()) inq[q2.top()] = 0, q2.pop();
}

int main(){
	scanf("%d %d %d", &n, &m, &k);
	for(int i = 1; i <= m; i ++){
		int u, v;
		scanf("%d %d", &u, &v);
		if(u % k == v % k) G[u].push_back(v), G[v].push_back(u);
	}
	for(int t = 1; t <= k; t ++){
		int n1 = (n - t + k) / k;
		for(int i = 0; i < n1; i ++){
			if(!vis[i * k + t]){
				bfs1(i * k + t);
				st1[++ tp1] = i;
			}
		}
		for(int i = 0; i < n1; i ++) vis[i * k + t] = inq[i * k + t] = 0;
		for(int i = n1 - 1; i >= 0; i --){
			if(!vis[i * k + t]){
				bfs2(i * k + t);
				st2[++ tp2] = i;
			}
		}
		for(int i = 0; i < n1; i ++) vis[i * k + t] = inq[i * k + t] = 0;
		st1[tp1 + 1] = n1, st2[tp2 + 1] = -1;
		for(int i = 0; i < n1; i ++){
			int l = 1, r = tp1, res1 = 0;
			while(l <= r){
				int mid = l + r >> 1;
				if(st1[mid] <= i) l = mid + 1, res1 = mid;
				else r = mid - 1;
			}
			l = 1, r = tp2;
			int res2 = 0;
			while(l <= r){
				int mid = l + r >> 1;
				if(st2[mid] >= i) l = mid + 1, res2 = mid;
				else r = mid - 1;
			}
			if(i != 0 && i != n1 - 1 && i == st1[res1] && i != st2[res2]){
				if(st2[res2 + 1] < i - 1) ans[i * k + t] = st2[res2] - st1[res1 - 1] + 1;
				else{
					wait[++ qq] = i, r1[qq] = st2[res2] - st1[res1 - 1] + 1, r2[qq] = st2[res2] - i + 1;
					qs[qq * 2 - 1] = (node){st2[res2 + 1] + 1, st2[res2] + 1, st1[res1 - 1] - 1, qq, -1}, qs[qq * 2] = (node){st2[res2 + 1] + 1, st2[res2] + 1, st1[res1] - 1, qq, 1};
				}
			}else if(i != 0 && i != n1 - 1 && i != st1[res1] && i == st2[res2]){
				if(st1[res1 + 1] > i + 1) ans[i * k + t] = st2[res2 - 1] - st1[res1] + 1;
				else{
					wait[++ qq] = i, r1[qq] = st2[res2 - 1] - st1[res1] + 1, r2[qq] = i - st1[res1] + 1;
					qs[qq * 2 - 1] = (node){st1[res1], st1[res1 + 1], st2[res2], qq, -1}, qs[qq * 2] = (node){st1[res1], st1[res1 + 1], st2[res2 - 1], qq, 1};
				}
			}else{
				ans[i * k + t] = st2[res2] - st1[res1] + 1;
			}
		}
		sort(qs + 1, qs + qq * 2 + 1, cmp);
		int s = 1;
		while(s <= qq * 2 && qs[s].x == -1) s ++;
		for(int i = 0; i < n1; i ++){
			int u = i * k + t;
			for(int j = 0; j < G[u].size(); j ++){
				int v = (G[u][j] % k) ? (G[u][j] / k) : (G[u][j] / k - 1);
				upd(v + 1, n1, 1);
			}
			while(s <= qq * 2 && qs[s].x == i){
				res[qs[s].id] += qs[s].tp * (query(qs[s].r, n1) - query(qs[s].l, n1));
				s ++;
			}
		}
		for(int i = 1; i <= qq; i ++){
			if(res[i]) ans[wait[i] * k + t] = r1[i];
			else ans[wait[i] * k + t] = r2[i];
			res[i] = wait[i] = r1[i] = r2[i] = 0;
		}
		tp1 = tp2 = qq = 0;
		init(n1);
	}
	for(int i = 1; i <= n; i ++) printf("%d ", ans[i]);
	printf("\n");
	return 0;
}
```

## 二维数点
顺便讲一下二维数点问题。即给定若干个点，和若干询问 $(l,r,x,y)$，查询横坐标在 $[l,r]$ 之间，纵坐标在 $[x,y]$ 之间的点数（或点权和之类的）。

可以将其拆分为 $(1,l-1,x,y)$ 和 $(1,r,x,y)$，最后答案一减即可。

对于上述两种问题，均可概括为 $(p,x,y)$。按 $p$ 将询问排序，用扫描线从左往右扫，树状数组维护点数即可。
