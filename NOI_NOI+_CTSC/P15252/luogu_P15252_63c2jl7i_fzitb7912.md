## 分析

因为 $(x-y)^2=x^2 -2xy + y^2$，所以可以先把 $x^2,y^2$ 加到答案里。

那么问题变成，划分成两个子序列，$f(x)=2\sum x_i x_{i-1} + {x_1}^2 + {x_k}^2$，求 $f(A)+f(B)$ 最大值。

定义状态函数 $f_{i,j}$ 表示前 $i$ 个数，某一个序列末尾为 $i$，另一位为 $j$ 的最大权值和。那么：

1. $i$ 和 $i-1$ 在一起。$f_{i,j}=f_{i-1,j}+2x_ix_{i-1}$。
2. $i$ 和 $i-1$ 不在一起。$f_{i,i-1}=\max(f_{i-1,j}+2x_j x_i)$。

发现第一个是常量，第二个是一个李超线段树。由于之前加入的线段显然没有之后的优，所以不需要删除线段。时间复杂度 $O(n\log V)$。

## 代码

```cpp
#define ls(x) (tr[x].ch[0])
#define rs(x) (tr[x].ch[1])

const int N = 1e6 + 10, inf = 1e9 + 7;
int n, x[N];
int f[N], delt;
int delta, len;
struct link{ int k,b; } l[N];
struct Tree{
	int ch[2];
	int id;
}tr[N * 25];
int root, idx, res;

il bool chk(int i, int j, int p){ return l[i].k * p + l[i].b > l[j].k * p + l[j].b; }
il void insert(int &u, int l, int r, int p){
	if(!u) u = ++idx;
	if(l == r){
		if(chk(p, tr[u].id, l)) tr[u].id = p;
		return ;
	}
	int mid = l + r >> 1;
	if(chk(p, tr[u].id, mid)) swap(tr[u].id, p);
	if(! chk(p, tr[u].id, l)) insert(rs(u), mid + 1, r, p);
	else insert(ls(u), l, mid, p);
	return ;
}
il void Q(int u, int l, int r, int x){
	if(!u) return ;
	if(chk(tr[u].id, res, x)) res = tr[u].id;
	if(l == r) return ;
	int mid = l + r >> 1;
	if(x <= mid) Q(ls(u), l, mid, x);
	else Q(rs(u), mid + 1, r ,x);
	return ;
}

il void solve(){
	n = rd; int fuc = 0;
	U(i, 1, n) x[i] = rd, fuc += 2 * x[i] * x[i];
	l[0] = {-inf, -inf}; int lsum = 0;
	U(i, 1, n){
		res = 0; Q(root, 1, N - 5, x[i]);
		f[i - 1] = max(f[i - 1], l[res].k * x[i] + l[res].b + delt);
		f[i - 1] = max(f[i - 1], lsum + x[i] * x[i]);
		delt += 2 * x[i] * x[i - 1];
		f[i - 1] -= delt;
		lsum += (i == 1 ? x[i] * x[i] : 2 * x[i] * x[i - 1]);
		l[++ len] = {2 * x[i - 1], f[i - 1]};
		insert(root, 1, N - 5, len);
	} int Max = -inf;
	U(i, 1, n - 1) Max = max(Max, f[i] + delt + x[i] * x[i] + x[n] * x[n]);
	printf("%lld\n", fuc - Max);
	return ;
}
```
