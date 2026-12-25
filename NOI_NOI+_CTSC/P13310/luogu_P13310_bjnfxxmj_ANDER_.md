@[喵仔牛奶](https://www.luogu.com.cn/user/560516) 的做法感觉很牛，很有拓展前途，学习了。

#### Hint1

考虑套路的子树合并信息，应该保留哪些信息计算答案。

#### Hint2

为了计算答案，维护一些项的组合。

#### 对应 Hint1

考虑以 $u$ 为根的子树，设计状态 $(P,Q,x)$ 表示与 $u$ 同色的，所有极大联通块大小平方和为 $P$，与 $u$ 异色的为 $Q$，$u$ 当前联通块大小为 $x$。

考虑 $u$ 的某个儿子 $v$ 的状态 $(P',Q',x')$，尝试将其合并到父亲，考虑对答案的贡献。

#### 对应 Hint2

考虑贡献，对颜色分讨：

$u,v$ 同色时的情况较为复杂，答案即为：

$$ \begin{aligned}&\sum(P + P' + (x +x')^2 - x^2 - x'^2)(Q + Q')\\=&\sum PQ + P'Q + 2xx'Q + PQ' + P'Q' + 2xx'Q'\end{aligned}$$

考虑维护一些信息，发现维护 $\sum PQ, \sum P, \sum Q, \sum xQ, \sum x, \sum 1$ 六元组即可，其中 $\sum 1$ 指的是方案数。

具体地，假设 $u,v$ 对应上述信息，我们给出转移。为了清晰，略去了求和符号：

$$
\begin{aligned}
\sum PQ &= \left( PQ\right)_u\left( 1\right)_v + \left( PQ\right)_v \left( 1\right)_u + \left( P\right)_u\left( Q\right)_v + \left( P\right)_v\left( Q\right)_u + 2\left( x\right)_u\left( xQ\right)_v + 2\left( x\right)_v\left( xQ \right)_u\\

\sum P &=  \sum P_u + P_v + (x_u + x_v) ^ 2 - x_u^ 2 - x_v^ 2\\
&= \sum P_u + P_v + 2x_ux_v\\
&= \left( P\right)_u\left( 1\right)_v + \left( P\right)_v\left( 1\right)_u + 2 \left( x\right)_u\left( x\right)_v\\

\sum Q &= \left( Q\right)_u\left( 1\right)_v + \left( Q\right)_v\left( 1\right)_u\\

\sum xQ &= \left( xQ\right)_u\left( 1\right)_v + \left( xQ\right)_v\left( 1\right)_u + \left( x\right)_u\left( Q\right)_v + \left( x\right)_v\left( Q\right)_u\\

\sum x &= \left( x\right)_u\left( 1\right)_v + \left( x\right)_v\left( 1\right)_u\\

\sum 1 &= \left( 1\right)_u \left( 1\right)_v
\end{aligned}
$$

$u,v$ 异色时的情况比较简单，答案即为：

$$
\begin{aligned}
&\sum(P + Q')(P' + Q)\\
=&\sum PP' + Q'Q + PQ + P'Q'
\end{aligned}
$$

维护上述六元组也可得出。我们给出六元组转移：

$$
\begin{aligned}
\sum PQ &= (PQ)_u(1)_v + (PQ)_v(1)_u + (P)_u(P)_v + (Q)_u(Q)_v\\
\sum P &= (P)_u(1)_v + (Q)_v(1)_u\\
\sum Q &= (Q)_u(1)_v + (P)_v(1)_u\\
\sum xQ &= (xQ)_u(1)_v + (x)_u(P)_v\\
\sum x &= (x)_u(1)_v\\
\sum 1 &= (1)_u(1)_v
\end{aligned}
$$

具体计算时，还需注意对颜色的分讨，不妨对 $u$ 设 $f_u,g_u$ 分别表示，其为红色或蓝色时的六元组信息。根据颜色分讨即可做到 $\Theta(n)$。

全部放到 dfs 里做就爆栈了，可以通过 dfn 序解决。

```
struct info {
	ll PQ, P, Q, xQ, x, c;
	info() {}
	info(ll PQ_, ll P_, ll Q_, ll xQ_, ll x_, ll c_) : PQ(PQ_), P(P_), Q(Q_), xQ(xQ_), x(x_), c(c_) {}
	friend info operator + (info a, info b) {
		return info (
			(a.PQ + b.PQ) % M,
			(a.P + b.P) % M,
			(a.Q + b.Q) % M,
			(a.xQ + b.xQ) % M,
			(a.x + b.x) % M,
			(a.c + b.c) % M
		);
	}
};
info mrgsm(info a, info b) {
	return info (
		(a.PQ * b.c % M + b.PQ * a.c % M + a.P * b.Q % M + a.Q * b.P % M + 2ll * a.x * b.xQ % M + 2ll * b.x * a.xQ % M) % M,
	 	(a.P * b.c % M + b.P * a.c % M + 2ll * a.x * b.x % M) % M,
	 	(a.Q * b.c % M + b.Q * a.c % M) % M,
	 	(a.xQ * b.c % M + b.xQ * a.c % M + a.x * b.Q % M + b.x * a.Q % M) % M, 
	 	(a.x * b.c % M + b.x * a.c % M) % M, 
	 	a.c * b.c % M
	);
}
info mrgdf(info a, info b) {
	return info (
		(a.PQ * b.c % M + b.PQ * a.c % M + a.P * b.P % M + a.Q * b.Q % M) % M,
		(a.P * b.c % M + b.Q * a.c % M) % M,
		(a.Q * b.c % M + b.P * a.c % M) % M,
		(a.xQ * b.c % M + a.x * b.P % M) % M,
		(a.x * b.c) % M,
		(a.c * b.c) % M
	);
}


void TEST() {
	cin>>n;
	for(int i = 1 ; i < n ; i ++) {
		int u, v;
		cin>>u>>v;
		T[u].push_back(v), T[v].push_back(u);
	}
	cin>>s;
	s = " " + s;
	dfs(1, 0);
	for(int _ = n ; _ >= 1 ; _ --) {
		int u = rg[_];
		if(s[u] != 'b') {
			f[u] = info(0, 1, 0, 0, 1, 1);
			for(auto v : T[u]) {
				if(v == fa[u]) continue;
				if(s[v] == 'r') f[u] = mrgsm(f[u], f[v]);
				else if(s[v] == 'b') f[u] = mrgdf(f[u], g[v]);
				else if(s[v] == 'w') f[u] = mrgsm(f[u], f[v]) + mrgdf(f[u], g[v]);
			}
		}
		if(s[u] != 'r') {
			g[u] = info(0, 1, 0, 0, 1, 1);
			for(auto v : T[u]) {
				if(v == fa[u]) continue;
				if(s[v] == 'r') g[u] = mrgdf(g[u], f[v]);
				else if(s[v] == 'b') g[u] = mrgsm(g[u], g[v]);
				else if(s[v] == 'w') g[u] = mrgdf(g[u], f[v]) + mrgsm(g[u], g[v]);
			}
		}		
	}
	cout<<(f[1].PQ + g[1].PQ) % M; 
	return;
}

```
