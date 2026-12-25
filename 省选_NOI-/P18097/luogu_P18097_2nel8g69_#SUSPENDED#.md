我们把 $A,B$ 互相 xor 一下，最后得到一个数组 $C$，也就是操作数组的奇偶性。

操作也就是区间转化奇偶性，把 $C$ 差分一下，那么操作就是反转 $C_{l_i},C_{r_i+1}$。最后你要把 $C$ 的所有元素变成 $0$。在序列上搞不是很好做，考虑建模一下。每个操作相当于一条 $(l_i,r_i+1)$ 的边。

然后发现在某一个连通块中，使用一条边做反转时，对于 $C_i=1$ 的数的奇偶性是不变的。那么也就是说，如果某一个连通块中，$C_i=1$ 的点是奇数，那么就可行；否则就不可行。

于是 $O(m^2)$ 判断是简单的了。思考一下删去某条边有什么影响：

- 如果这条边是桥，那么删去后就会分成两个连通块；那么我们跑一下 tarjan，对于每条桥边，看一下其子树内的异或值就可以了。
- 否则，不影响图的连通性，因此没有影响。

那就没了。时间复杂度 $O(\sum n+m)$。

:::success[AC code]
```cpp
#define go(u) for(int i = hd[u]; i; i = G[i].nxt)
const int N = 2e5 + 8;
int n, m;
int c[N];
struct edge {
	int v, id, nxt;
}G[N << 1];
int tot, hd[N];
void addedge(int u, int v, int id) {
	G[++tot].v = v;
	G[tot].id = id;
	G[tot].nxt = hd[u];
	hd[u] = tot;
}
int cnt, dfn[N], low[N];
bool bridge[N], val[N];
bool tarjan(int u, int eid) {
	dfn[u] = low[u] = ++cnt;
	bool sz = c[u];
	go(u) {
		int v = G[i].v, id = G[i].id;
		if(id == eid) continue;
		if(!dfn[v]) {
			int tmp = tarjan(v, id);
			sz ^= tmp;
			low[u] = min(low[u], low[v]);
			if(low[v] > dfn[u]) bridge[id] = 1, val[id] = tmp;
		}
		else low[u] = min(low[u], dfn[v]);
	}
	return sz;
}
void solve() {
	tot = cnt = 0;
	rep(i, 1, n + 1) hd[i] = dfn[i] = low[i] = 0;
	rep(i, 1, m) bridge[i] = val[i] = 0;
	read(n); read(m);
	rep(i, 1, n) {
		char ch; read(ch);
		c[i] = ch - '0';
	}
	rep(i, 1, n) {
		char ch; read(ch);
		c[i] ^= ch - '0';
	}
	c[0] = c[n +1] = 0;
	req(i, n + 1, 1) c[i] ^= c[i - 1];
	rep(i, 1, m) {
		int u, v; 
		read(u); read(v);
		v++;
		addedge(u, v, i);
		addedge(v, u, i);
	}
	bool flag = 0;
	rep(i, 1, n + 1) if(!dfn[i]) 
		flag |= tarjan(i, 0);
	if(flag) {
		rep(i, 1, m) print("0");
		print('\n');
		return ;
	}
	rep(i, 1, m) {
		if(!bridge[i]) print('1');
		else if(val[i]) print('0');
		else print('1');
	}
	print('\n');
}
int main()
{
	int T; read(T);
	while(T--) solve();
	return 0;
}
```
:::
