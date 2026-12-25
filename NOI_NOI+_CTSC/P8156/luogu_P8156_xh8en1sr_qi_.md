题目描述的有点诡异。简单来说就是给你一个 $n \times n$ 的矩阵，给定你每一行每一列的和，以及一些确定的点。输出无解或任意一种整数解。

这道题题目标签里竟然没有图论建模。

把每一行和每一列分别对应一个点，建立一个二分图，共 $2n$ 个点。

对于一个给出的固定的点 $a_{i,j}=q$，就把这条边从图中删掉，然后令行 $i$ 的剩余需求减去减去 $q$，列 $j$ 的剩余需求减去 $q$。

可以发现这个图里每一个连通分量的所有行剩余需求之和应该等于这个连通分量所有列剩余需求之和，否则无解。

如果满足条件，对每个连通分量只用保留一棵生成树，不在树上的边全部设为 $0$ 就行。

显然，因为非树边取 $0$ 不会影响任何行或者任何列的和，所以只要生成树上满足要求整体就满足要求。

令 $need_v$ 表示节点 $v$ 现在还要由相邻的没有确定的边提供的总量。

也就是初始时，对于表示行的节点 $i$，有 $need_i = A_i - 第 i 行已经确定的元素的和$。

对于表示列的节点 $j$，有 $need_j = B_j - 第 j 列已经确定的元素的和$。

我们从叶子节点像根节点处理：假如说现在我们已经处理到了节点 $v$，那么他的子边应该都处理过了。

他当前剩余的需求只能通过连接他和他的父节点的这条边来补。 所以我们可以直接令点 $v$ 的“父边”就是 $ need_v$，再把父节点的需求减去这个值就可以接着遍历了。

代码实现地有点诡异。

```cpp
#include <iostream>
#include <cstring>

using namespace std;

using ll = long long;

const int BUFSIZE = 1 << 20;
char ibuf[BUFSIZE], *p1 = ibuf, *p2 = ibuf;
char obuf[BUFSIZE], *p3 = obuf;

#define getc() (p1 == p2 && (p2 = (p1 = ibuf) + fread(ibuf, 1, BUFSIZE, stdin), p1 == p2) ? EOF : *p1++)
#define putc(x) (p3 - obuf < BUFSIZE ? (*p3++ = (x)) : (fwrite(obuf, 1, p3 - obuf, stdout), p3 = obuf, *p3++ = (x)))

inline void flush() {
    if (p3 != obuf) fwrite(obuf, 1, p3 - obuf, stdout);
}

inline ll read() {
    ll x = 0, w = 1;
    char c = getc();
    while (c < '0' || c > '9') {
        if (c == '-') w = -1;
        c = getc();
    }
    while (c >= '0' && c <= '9') {
        x = (x << 3) + (x << 1) + (c ^ 48);
        c = getc();
    }
    return x * w;
}

inline void write(ll x) {
    if (x < 0) {
        putc('-');
        x = -x;
    }
    char stk[20];
    int top = 0;
    do {
        stk[top++] = x % 10 + '0';
        x /= 10;
    } while (x);
    while (top--) putc(stk[top]);
}

inline void read(char *s) {
    char c;
    while ((c = getc()) != EOF && (c == ' ' || c == '\n' || c == '\r'));
    if (c == EOF)
		return ;
    int cnt = 0;
    s[cnt++] = c;
    while ((c = getc()) != EOF && c != ' ' && c != '\n' && c != '\r')
        s[cnt++] = c;
    s[cnt] = '\0';
}

inline void write(const char *s) {
	for (int i = 0; s[i]; i++)
		putc(s[i]);
	putc('\n');
}


const int maxn = 2e3 + 10;
const int maxn2 = 4e6 + 10;
const int maxv = 4e3 + 10;
const int maxe = (maxv << 2) + 10;

ll a[maxn], b[maxn];
bool f[maxn2];
ll ans[maxn2];
ll rf[maxn], cf[maxn];
ll rr[maxn], cr[maxn];

ll fa[maxv], sz[maxv];
int h[maxv], to[maxe], nxt[maxe], eId[maxe];
int ecnt;

ll rs[maxv], cs[maxv];
ll need[maxv];
bool vis[maxv];

int stk[maxv], faNode[maxv], cur[maxv], faId[maxv];

inline int find(int x) {
	while (fa[x] != x) {
		fa[x] = fa[fa[x]];
		x = fa[x];
	}
	return x;
}

inline bool unite(int a, int b) {
	a = find(a), b = find(b);
	if (a == b) return false;
	if (sz[a] < sz[b]) a ^= b ^= a ^= b;
	fa[b] = a;
	sz[a] += sz[b];
	return true;
}

inline void addEdge(int u, int v, int idx) {
	to[ecnt] = v;
	eId[ecnt] = idx;
	nxt[ecnt] = h[u];
	h[u] = ecnt++;
}

void solve() {
	int n = read();
	int m = read();
	
	for (int i = 1; i <= n; i++) a[i] = read();
	for (int i = 1; i <= n; i++) b[i] = read();
	
	int N = n * n;
	memset(f, 0, N + 1);
	memset(ans, 0, sizeof(ll) * (N + 1));
	for (int i = 1; i <= n; i++) rf[i] = cf[i] = 0;
	
	for (int k = 1; k <= m; k++) {
		int p = read();
		ll q = read();
		f[p] = 1;
		ans[p] = q;
		rf[(p - 1) / n + 1] += q;
		cf[(p - 1) % n + 1] += q;
	}
	
	for (int i = 1; i <= n; i++) {
		rr[i] = a[i] - rf[i];
	}
	for (int j = 1; j <= n; j++) {
		cr[j] = b[j] - cf[j];
	}
	
	int V = n << 1;
	for (int v = 1; v <= V; v++) {
		fa[v] = v;
		sz[v] = 1;
		h[v] = -1;
	}
	ecnt = 0;
	
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= n; j++) {
			int idx = (i - 1) * n + j;
			if (!f[idx] and unite(i, n + j)) {
				addEdge(i, n + j, idx);
				addEdge(n + j, i, idx);
			}
		}
	}
	
	for (int v = 1; v <= V; v++) {
		rs[v] = cs[v] = 0;
	}
	for (int i = 1; i <= n; i++) {
		rs[find(i)] += rr[i];
	}
	for (int j = 1; j <= n; j++) {
		cs[find(n + j)] += cr[j];
	}
	
	bool flag = true;
	for (int v = 1; v <= V; v++) {
		if (find(v) == v and rs[v] != cs[v]) {
			flag = false;
			break;
		}
	}
	
	if (!flag) {
		write("No Solution");
		return ;
	}
	
	for (int i = 1; i <= n; i++) {
		need[i] = rr[i];
	}
	for (int j = 1; j <= n; j++) {
		need[n + j] = cr[j];
	}
	for (int v = 1; v <= V; v++) vis[v] = false;
	
	for (int rt = 1; rt <= V; rt++) {
		if (vis[rt]) continue;
		int top = 1;
		stk[0] = rt;
		faNode[0] = 0;
		faId[0] = 0;
		cur[0] = h[rt];
		vis[rt] = true;
		
		while (top) {
			int idx = top - 1;
			int v = stk[idx];
			
			if (cur[idx] != -1) {
				int e = cur[idx];
				cur[idx] = nxt[e];
				int u = to[e];
				if (u == faNode[idx]) continue;
				if (vis[u]) continue;
				vis[u] = 1;
				stk[top] = u;
				faNode[top] = v;
				faId[top] = eId[e];
				cur[top] = h[u];
				top++;
			} else {
				if (faId[idx] != 0) {
					ans[faId[idx]] = need[v];
					need[faNode[idx]] -= need[v];
					need[v] = 0;
				}
				top--;
			}
		}
	} 
	
	write("OK");
	for (int i = 1; i <= N; i++) {
		write(ans[i]);
		putc(' ');
	}
	putc('\n');
	
	return ;
}

int main() {
	int t = read();
	while (t--) solve();
	flush();
	return 0;
}
```
