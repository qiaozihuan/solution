模拟赛三道题爆零被狠狠创飞，于是有了这篇题解。

一开始看上去很像 dp，但是这个质数的条件很不好做，考虑一些性质：除了 $2$ 的质数都由一奇一偶相加而成，且题目中的加法较简单，可以很好的用网络流刻画；于是答案就呼之欲出了。

源点连所有奇数，汇点连所有偶数，容量为 $1$，相加为质数的数之间连边，容量 $\textup{\textrm inf}$，根据最大流最小割定理，跑完最大流之后从 $n$ 中减掉即可。

但是直接这么做的话是错的，发现没有把质数 $2$ 考虑进去，所以一个反质数序列中最多只有一个 $1$，输入时判一下即可。

可得最终代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 3010, M = 3e6;
struct edge{int to, w, nxt;}e[N * N << 2];
int n, s, t, cnt = 1, p[M + 10], c,
cur[N], a[N], h[N], d[N], id, tot, ans;
bool vis[M + 10];
void add(int a, int b, int w = 1){
	e[++ cnt] = {b, w, h[a]}, h[a] = cnt,
	e[++ cnt] = {a, 0, h[b]}, h[b] = cnt;
}
bool bfs(){
	memset(d, 0, sizeof(d));
	queue<int> q;
	q.push(s), d[s] = 1, cur[s] = h[s];
	while (q.size()){
		int u = q.front();q.pop();
		for (int i = h[u], v; i; i = e[i].nxt)
			if (!d[v = e[i].to] && e[i].w > 0){
				d[v] = d[u] + 1, cur[v] = h[v], q.push(v);
				if (v == t)return 1;
			}
	}return 0;
}
int dfs(int u, int f){
	if (u == t)return f;
	int sum = 0;
	for (int i = cur[u], v; i && f > 0; i = e[i].nxt){
		v = e[i].to, cur[u] = i;
		if (d[v] == d[u] + 1 && e[i].w > 0){
			int nf = dfs(v, min(f, e[i].w));
			e[i].w -= nf, sum += nf,
			e[i ^ 1].w += nf, f -= nf;
		}
	}if (!sum)d[u] = 0;return sum;
}
int main(){
	cin >> n, t = (s = n + 1) + 1, tot = n;
	for (int i = 1; i <= n && cin >> a[i]; i ++){
		if (a[i] == 1){
            if (!id)id = i, add(s, i);
            else tot --;
        }else if (a[i] & 1)add(s, i);else add(i, t);
	}for (int i = 2; i <= M; i ++){
		if (!vis[i])p[++ c] = i;
		for (int j = 1; j <= c; j ++){
			if (1ll * p[j] * i > M)break;
			vis[1ll * p[j] * i] = 1;
			if (!(i % p[j]))break;
		}
	}for (int i = 1; i <= n; i ++){
        if (a[i] % 2 == 0 || a[i] == 1 && i != id)continue;
        for (int j = 1; j <= n; j ++)
    		if (!vis[a[i] + a[j]] && !(a[j] % 2))add(i, j, M);
    }while (bfs())ans += dfs(s, M);
	return cout << tot - ans, 0;
}
```

~~话说笔者因欧拉筛写错挂了好久。。。~~
