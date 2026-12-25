##### 题意：

给定一个长度为 $n$ 的序列 $a$ 的部分位置的值。需要构造该序列使得满足以下 $m$ 个条件。每个条件给出了 $l,r,k$ 和 $k$ 个数，表示在 $[l,r]$ 的这 $k$ 个数都比其他数大。

$\sum k \le 3 \times 10^5$。

##### 分析：

 先考虑 $\sum k$ 较小时怎么做。

一个很显然的思路是把这 $k$ 个数与另外 $r-l+1-k$ 个数两两连一条边，连 $x \rightarrow y$ 表示 $a_y$ 严格大于 $a_x$。

如果有环就无解。~~不会真有人用 tarjan 判环吧，我不说是谁。~~

那么图就变成了一个 DAG。即可利用拓扑排序。

如果 $a_y$ 被给出的话，就要判断 $a_y$ 是否大于等于 $a_x+1$，否则就无解。

$a_y$ 没有给出，显然有转移 $a_y=\max(a_x+1)$。

根据贪心的原则，我们对入度为 $0$ 且没有给出的点，有 $a_x=1$。



但这样做边的数量级是 $n^2$ 的。

对每个条件都新建一个点，记作 $x$。

一共有 $k$ 个数，划分成了 $k+1$ 段。对这 $k$ 个数，我们称为 $k_i$，对着 $k+1$ 段我们称为 $l_i,r_i$。

显然有 $[l_i,r_i] \rightarrow x$（边权为 $0$），以及 $x \rightarrow k_i$（边权为 $1$）。

边权为 $0$ 表示 $a_u \le a_v$，边权为 $1$ 表示 $a_u < a_v$。

显然可以用线段树优化建图。不会去做 [模板题](https://www.luogu.com.cn/problem/CF786B)。

建图代码如下：

```cpp
for(int i = 1, l, r, k; i <= m; i++) {
		l = read(), r = read(), k = read();
		cnt++; //对每个限制建立一个源点 
		int L = l, x;
		for(int j = 1; j <= k; j++) { //k把小的数分成了k+1段 
			X[j] = read();
			if(L <= X[j] - 1) update(1, 1, n + m, L, X[j] - 1, cnt, 0); //建边：小的数 <= 源点 
			L = X[j] + 1;
		}
		if(L <= r) update(1, 1, n + m, L, r, cnt, 0);
		for(int j = 1; j <= k; j++) add(h[cnt], h[X[j]], 1); //建边：源点 < 大的数 
}
```

其他部分跟最开始的暴力方法差不多，不过转移要改成 $a_y=\max(a_x+w)$。

##### 代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1300006
using namespace std;
int read() {
	char ch = getchar(); int x = 0, f = 1;
	while(ch < '0' || ch > '9') { if(ch == '-') f = -1; ch = getchar(); }
	while(ch >= '0' && ch <= '9') x = x * 10 + ch - '0', ch = getchar();
	return x * f;
}
void write(int x) {
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) write(x / 10);
	putchar('0' + x % 10);
}
int n, s, m, cnt, P;
int ans[N], X[N], d[N], o[N], h[N];
struct edge{
	int to, w; //w=0表示x<=to w=1表示x<to 
};
vector<edge>p[N];
void add(int u, int v, int w) {if(u == v && w == 0) return; p[u].push_back((edge){v, w}); d[v]++; }
void build(int u, int L, int R) {
	if(L == R) {
		h[L] = u;
		o[u] = L;
		P = max(P, u);
		return;
	}
	add(u * 2, u, 0);
	add(u * 2 + 1, u, 0);
	int mid = (L + R) / 2;
	build(u * 2, L, mid);
	build(u * 2 + 1, mid + 1, R);
}
void update(int u, int L, int R, int l, int r, int x, int w) {
	if(r < L || R < l) return;
	if(l <= L && R <= r) {
		add(u, h[x], w);
		return;
	}
	int mid = (L + R) / 2;
	update(u * 2, L, mid, l, r, x, w);
	update(u * 2 + 1, mid + 1, R, l, r, x, w);
}
int dfn[N], low[N], tot, ins[N], S[N], top;
void tarjan(int x) { //判断环 
	dfn[x] = low[x] = ++tot;
	S[++top] = x;
	ins[x] = 1;
	for(auto y : p[x]) {
		if(!dfn[y.to]) {
			tarjan(y.to);
			low[x] = min(low[x], low[y.to]);
		}
		else if(ins[y.to]) low[x] = min(low[x], dfn[y.to]);
	}
	if(low[x] == dfn[x]) {
		int num = 0;
	    while(1) {
		    int now = S[top];
		    top--;
		    num++;
		    ins[now] = 0;
		    if(now == x) break;
	    }
	    if(num > 1) {
	    	printf("NIE");
	    	exit(0);
		}
	}
}
int z[N];
bool G[N];
void Sort_On_Graph() {
	queue<int>Q;
	for(int i = 1; i <= P; i++) 
	    if(d[i] == 0) {
	    	Q.push(i);
	    	if(!G[o[i]]) z[i] = 1;
		}
	while(!Q.empty()) {
		int x = Q.front();
	    Q.pop();
		for(int i = 0; i < p[x].size(); i++) {
			int y = p[x][i].to;
			if(G[o[y]]) {
				if(z[x] + p[x][i].w > z[y]) { //不满足默认值,说明无解 
					printf("NIE");  
		            exit(0);
				}
			}
			else {
				if(z[y] != 0) z[y] = max(z[y], z[x] + p[x][i].w);
			    else z[y] = z[x] + p[x][i].w;
			}
			
			d[y]--;
			if(d[y] == 0) Q.push(y);
		} 
	}
} 
signed main() {
	n = read(), s = read(), m = read();
	build(1, 1, n + m);
	for(int i = 1, p, d; i <= s; i++) {
		p = read(), d = read();
		ans[p] = d;
		z[h[p]] = d; 
		G[p] = 1;
	}
	cnt = n;
	for(int i = 1, l, r, k; i <= m; i++) {
		l = read(), r = read(), k = read();
		cnt++; //对每个限制建立一个源点 
		int L = l, x;
		for(int j = 1; j <= k; j++) { //k把小的数分成了k+1段 
			X[j] = read();
			if(L <= X[j] - 1) update(1, 1, n + m, L, X[j] - 1, cnt, 0); //建边：小的数 <= 源点 
			L = X[j] + 1;
		}
		if(L <= r) update(1, 1, n + m, L, r, cnt, 0);
		for(int j = 1; j <= k; j++) add(h[cnt], h[X[j]], 1); //建边：源点 < 大的数 
	}
	for(int i = 1; i <= P; i++) {
		if(!dfn[i]) tarjan(i);
	}
	Sort_On_Graph();
	for(int i = 1; i <= n; i++) {
		if(z[h[i]] > 1e9) {
			printf("NIE");  
		    exit(0);
		}
	}
	printf("TAK\n");
	for(int i = 1; i <= n; i++) {
		write(z[h[i]]);
		printf(" ");
	}
	return 0;
}













```
