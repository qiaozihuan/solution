前置知识：[同余最短路](https://oi-wiki.org/graph/mod-shortest-path/)。

本题的题意大概是让我们找到非负整数组 $(a_1,a_2,\dots,a_n)$，满足

$$
\sum_{i=1}^nv_ia_i=V
$$

成立，在所有满足上式的 $a_1,a_2,\dots,a_n)$ 中，最大化

$$
C=\sum_{i=1}^nc_ia_i
$$

因为本题中的 $V$ 远大于 $v_i$，所以我们很容易想到贪心地选取性价比 $\dfrac{c_i}{v_i}$ 最大的物品作为基准，不妨设这个物品的 $c_i=c_0,v_i=v_0$，那么我们需要在模 $v_0$ 意义下跑同余最短路。

不过在同余最短路模版中我们选择的是最小化的 $\sum v_i$，而此时我们需要最大化总价值。不妨假设此时考虑的价值和体积为 $C_0,V_0$，那么总价值的计算应为

$$
C = C_0+\dfrac{V-V_0}{v_0}c_0
$$

而对于不同的结点，中间有一项 $\dfrac{V}{v_0}c_0$ 是不变的，因此我们只需要最大化其余部分。但是除 $v_0$ 不好处理，所以我们只需要最大化

$$
C_0v_0-V_0c_0
$$

因此，我们只要以 $Cv_0-Vc_0$ 为边权用 $\texttt{SPFA}$ 跑**最长路**，然后分别代入公式计算即可。

参考代码：

```cpp
# include <bits/stdc++.h>
# define max(a,b) ((a)>(b) ? (a) : (b))
# define min(a,b) ((a)<(b) ? (a) : (b))
# define abs(a) ((a)> 0  ? (a) : -(a))
# define endl putchar('\n')
# define space putchar(' ');
# define int long long
using namespace std;

inline int read() {
	int num = 0, nev = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') nev = -1; ch = getchar(); }
	while (ch >= '0' && ch <= '9') { num = (num<<1) + (num<<3) + (ch ^ 48); ch = getchar(); }
	return num * nev;
}

inline void print(int x) {
	if(x < 0) { putchar('-'); x = -x;}
    if(x > 9) print(x / 10);
    putchar(x % 10 + '0');
}

struct edge{
	int to, w;
};
const int maxn = 55, maxm = 1e5 + 5, inf = 1e18;
int n, q, v[maxn], c[maxn], v0, c0, dis[maxm];
vector<edge> G[maxm];

void SPFA() {
	for (int i = 1; i < v0; i ++) {
		dis[i] = -inf;
	}
	queue<int> Q;
	Q.push(0);
	while (!Q.empty()) {
		int u = Q.front();
		Q.pop();
		for (int i = 0; i < G[u].size(); i ++) {
			if (dis[G[u][i].to] < dis[u] + G[u][i].w) {
				dis[G[u][i].to] = dis[u] + G[u][i].w;
				Q.push(G[u][i].to);
			}
		} 
	}
}

signed main() {
	n = read(), q =  read();
	for (int i = 1; i <= n; i ++) {
		v[i] = read();
		c[i] = read();
		if (c[i]*v0 >= v[i]*c0) {
			c0 = c[i];
			v0 = v[i];
		}
	}
	for (int i = 0; i < v0; i ++) {
		for (int j = 1; j <= n; j ++) {
			if (c[j] != c0 || v[j] != v0) {
				G[i].push_back((edge){(i + v[j]) % v0, v0*c[j] - c0*v[j]});
			}
		}
	}
	
	SPFA();

	while (q --) {
		int qry = read();
		if (dis[qry % v0] == -inf) 
			puts("-1");
		else 
			cout << (dis[qry % v0] + qry * c0) / v0 << '\n'; //我们存储的dis是Cv0-Vc0的值
	}
	return 0;
}
```
