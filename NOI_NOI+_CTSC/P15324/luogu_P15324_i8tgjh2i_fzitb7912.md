## 分析

先考虑判定一个 $01$ 序列能否让先手必胜。

对 $x,y$ 分类讨论：

1. $x=0,y=0$。操作只能得到 $0$。
2. $x=0,y=1$。操作能得到 $0,1$。
3. $x=1,y=0$。操作能得到 $0,1$。
4. $x=1,y=1$。操作能得到 $0,1$。

首先序列长度为奇数先手必败，因为最后一步后手一定可以让序列剩下 $0$。

整理一下可能的操作，相当于以下两种操作之一：

1. 删去一个数。
2. 将相邻两个 $11$ 合并成一个 $0$。

后手想要 $1$ 尽可能少，先手想要 $1$ 尽可能多。

那么先手的策略只能是删去一个 $0$（全是 $1$ 的时候删 $1$）；后手的策略可以是删去一个 $1$，也可以是删去两个连续的 $1$ 并加入一个 $0$。

显然，对于连续的 $1$，如果后手只删一个，先手是不会删另一个的（在全是 $1$ 的情况下先手删另一个和后手先将它们变成一个 $0$ 先手再删是一样的）。那么 $11\dots 1$ 只能由后手先手交替删。即后手把 $11$ 变成 $0$，先手再删 $0$。

这样相邻两个 $1$ 就可以删去了。剩下形如 $10\dots 010\dots 010$ 的序列。

显然，此时先手能赢当且仅当 $cnt_1 \ge cnt_0$。

也就是说，对于一个 $01$ 序列，先手必胜当且仅当长度为奇数的 $1$ 连续段数量不小于 $0$ 的数量。

对一个 $0$，能匹配前面的 $1$ 就尽量匹配前面的 $1$。那么合法 $01$ 序列的匹配就一定是相邻两个匹配在一起（两个 $11$ 也看成匹配）。此时满足：

1. 不存在 $00$。
2. 所有 $10$ 都在 $01$ 前面。

 $f_i(0/1)$ 表示考虑完前 $i$ 个位置，是否出现过 $01$，且没出现过 $00$ 的方案数。记 $g_i(a,b)$ 表示 $s_{i-1}=a,s_i=b$ 的方案数。有： 
$$
\begin{aligned}\\ f_i(0)&\gets f_{i-2}(0)\cdot(g_i(1,0)+g_i(1,1))\\ f_i(1)&\gets f_{i-2}(0)\cdot g_{i}(0,1) + f_{i-2}(1)\cdot(g_{i}(0,1)+g_i(1,1)) \end{aligned}
$$
区间询问写成矩阵放线段树上面就行了。时间复杂度 $O(\omega^3 n\log n),\omega = 2$。


## 代码

```cpp
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)

const int N = 2e5 + 10, mod = 998244353;
int n, m;
char s[N];
struct Matrix{ int c[2][2]; };

il Matrix mul(Matrix a, Matrix b){
	Matrix c;
	c.c[0][0] = (a.c[0][0] * b.c[0][0] + a.c[0][1] * b.c[1][0]) % mod;
	c.c[0][1] = (a.c[0][0] * b.c[0][1] + a.c[0][1] * b.c[1][1]) % mod;
	c.c[1][0] = (a.c[1][0] * b.c[0][0] + a.c[1][1] * b.c[1][0]) % mod;
	c.c[1][1] = (a.c[1][0] * b.c[0][1] + a.c[1][1] * b.c[1][1]) % mod;
	return c;
}
struct Tr{
	struct Tree{
		int l, r;
		Matrix c;
	} tr[N << 2];
	Matrix g[N];
	il void up(int u){ tr[u].c = mul(tr[ls(u)].c, tr[rs(u)].c); }
	il void build(int u, int l, int r){
		tr[u].l = l, tr[u].r = r;
		if(l == r){
			tr[u].c.c[0][0] = (g[l].c[1][0] + g[l].c[1][1]);
			tr[u].c.c[0][1] = (g[l].c[0][1]);
            tr[u].c.c[1][1] = (g[l].c[1][1] + g[l].c[0][1]);
			return ;
		}
		int mid = l + r >> 1;
		build(ls(u), l, mid), build(rs(u), mid + 1, r);
		return up(u), void(0);
	}
	il Matrix qry(int u, int l, int r){
		if(tr[u].l >= l && tr[u].r <= r) return tr[u].c;
		int mid = tr[u].l + tr[u].r >> 1;
		if(l <= mid && mid < r) return mul(qry(ls(u), l, r), qry(rs(u), l, r));
		if(l <= mid) return qry(ls(u), l, r);
		return qry(rs(u), l, r); 
	}
} T[2];

il void solve(){
	n = rd, m = rd;
	U(i, 1, n) cin >> s[i];
	U(i, 2, n){
		int I = ((i - 1) % 2);
		U(x, 0, 1) U(y, 0, 1){
			T[I].g[i / 2].c[x][y] = (s[i - 1] != (x ^ 1) + '0') && (s[i] != (y ^ 1) + '0');
		}
	}
	T[0].build(1, 1, n / 2 + 1), T[1].build(1, 1, n / 2 + 1);
	while(m --){
		int l = rd, r = rd;
        if(l == r){
            if(s[l] != '0') puts("1");
            else puts("0");
            continue ;
        }
		if((r - l + 1) & 1) puts("0");
		else{
			int I = (l % 2);
			int L = (l + 1) / 2, R = r / 2;
			Matrix c = T[I].qry(1, L, R);
			Matrix a; memset(&a, 0, sizeof(a));
			a.c[0][0] = 1;
			a = mul(a, c);
			printf("%lld\n", (a.c[0][0] + a.c[0][1]) % mod);
		}
	}
	return ;
}
```
