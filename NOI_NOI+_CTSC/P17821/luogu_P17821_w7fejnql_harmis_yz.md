## 分析

口胡的，可能细节上有点问题。

定义状态函数 $f_i$ 表示最后一个选择的数是 $i$ 时最大贡献和。

有：$f_i = \max(0,\max\limits_{j\le i}^{}(f_j + \sum\limits_{u=1}^{m}|(x_i - x_j)-t_u|))-c_i$。

对于每个 $i$，维护函数 $F_i(x) = f_i + \sum\limits_{u=1}^{m}|x - t_u|$。显然 $F_i(x)$ 是一个凸函数。

设 $F(x) = \sum\limits_{u=1}^{m}|x-t_u|$。

将 $t_u$ 升序排序。计算 $F_i(x)$ 时可以直接二分找到第一个满足 $x < t_v$ 的 $v$，那么可以写成：
$$
\begin{aligned}\\
F_i(x) &= \sum\limits_{u=1}^{v-1}(x-t_u) + \sum\limits_{u=v}^{m}(t_u-x)\\
&=((v-1) - (m-v+1))x+s_m - 2s_{v-1}
\end{aligned}
$$
其中 $s$ 为 $t$ 的前缀和。单次查询时间 $O(\log m)$。

转移变成：$f_i = \max(0,\max\limits_{j\le i}^{}F_j(x_i-x_j)) - c_i$。

显然，两个凸函数最多只有一个交点。那么就可以把 $F_i$ 放李超线段树上做了。

具体的，设李超线段树上当前节点存的最优函数为 $F_a$，尝试更新的函数为 $F_b$，且 $F_a(mid)\ge F_b(mid)$。

不妨设 $x_a < x_b$，记 $x' = x - x_b,\Delta = x_b-x_a$，那么：
$$
\begin{aligned}\\
F_a(x) - F_b(x)&=f_a - f_b + F(x-x_a) - F(x -x_b)\\
&=(f_a-f_b) + (F((x-x_b) + (x_b - x_a)) - F(x-x_b))\\
&=(f_a-f_b)+(F(x' + \Delta) - F(x'))

\end{aligned}
$$
因为 $F(x + \Delta) -F(x)$ 在 $\Delta$ 一定时随着 $x$ 增加单调不降，所以若 $F_a(mid)\ge F_b(mid)$，则对任意 $x>mid$ 均有 $F_a(x)\ge F_b(x)$。此时只可能在 $x<mid$ 处更新。

$x_a > x_b$ 的情况同理，$x_a = x_b$ 显然不可能更新。

时间复杂度 $O(n\log n\log m)$。

这里 $|t_j|\le 10^7$，值域分下块可以把 $\log m$ 变小。若阈值为 $B$ 则二分复杂度为 $O(\log B)$，空间为 $O(\frac{V}{B}),V = 2\times 10^7$。


## 代码

```cpp
const int N = 3e5 + 10, lim = 1e7 + 5, inf = 1e18;
const int bs = 32;
const int nb = (2 * lim + 1 + bs - 1) / bs;

int n, m, u;
int xx[N], c[N], dp[N], t[N];
int v[N], pre[N], sumt, coord[N];
int num[N], st[nb + 2];
int tr[N << 2], pos[N];

il int calc(int id, int yy){
	int d = yy - xx[id];
	if(d < -lim) return dp[id] + sumt - m * d;
	if(d > lim) return dp[id] + m * d - sumt;
	int b = (d + lim) / bs;
	int z = upper_bound(v + st[b], v + st[b + 1], d) - v - 1;
	int k = num[z], s = pre[z];
	return dp[id] + d * k - s + (sumt - s) - d * (m - k);
}
il void ins(int o, int l, int r, int id){
	if(!tr[o]){
		tr[o] = id;
		return ;
	}
	int mid = (l + r) >> 1;
	if(calc(id, coord[mid]) > calc(tr[o], coord[mid])) swap(id, tr[o]);
	int cur = tr[o];
	if(l == r || xx[id] == xx[cur]) return ;
	if(xx[id] < xx[cur]){
		if(mid < r) ins(o << 1 | 1, mid + 1, r, id);
	}else{
		if(l < mid) ins(o << 1, l, mid, id);
	}
	return ;
}
il int qry(int o, int l, int r, int p){
	int ans = tr[o] ? calc(tr[o], coord[p]) : -inf / 4;
	if(l == r) return ans;
	int mid = (l + r) >> 1;
	if(p <= mid) return max(ans, qry(o << 1, l, mid, p));
	return max(ans, qry(o << 1 | 1, mid + 1, r, p));
}

il void solve(){
	n = rd, m = rd;
	U(i, 1, n) xx[i] = rd;
	U(i, 1, n) c[i] = rd;
	U(i, 1, m) t[i] = rd;
	sort(t + 1, t + m + 1);
	for(int i = 1; i <= m;){
		int j = i;
		while(j <= m && t[j] == t[i]) ++ j;
		v[++ u] = t[i];
		num[u] = num[u - 1] + j - i;
		pre[u] = pre[u - 1] + t[i] * (j - i);
		i = j;
	}
	sumt = pre[u];
	int p = 1;
	UU(b, 0, nb){
		int low = -lim + b * bs;
		while(p <= u && v[p] < low) ++ p;
		st[b] = p;
	}
	st[nb] = u + 1;
	U(i, 1, n) coord[i] = xx[i];
	sort(coord + 1, coord + n + 1);
	int k = unique(coord + 1, coord + n + 1) - coord - 1;
	U(i, 1, n) pos[i] = lower_bound(coord + 1, coord + k + 1, xx[i]) - coord;
	dp[1] = -c[1];
	ins(1, 1, k, 1);
	U(i, 2, n){
		dp[i] = qry(1, 1, k, pos[i]) - c[i];
		ins(1, 1, k, i);
	}
	cout << dp[n] << "\n";
	return ;
}
```
