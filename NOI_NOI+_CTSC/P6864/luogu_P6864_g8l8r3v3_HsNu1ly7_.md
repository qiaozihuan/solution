## 题意

给你一个字符串 $S$，初始为 `()`，有三种操作：

1. 将 $S$ 变为 `S()`。

2. 将 $S$ 变为 `(S)`。

3. 撤销第 $x$ 次操作。

每次操作后输出能合法匹配的非空子串数量。

## 思路

首先我们考虑如果没有操作 $1$ 和 $2$ 该怎么做。

我们记 $x$ 为当前能够括号匹配的非空子串个数，再记一个 $y$ 为当前能最多的能合法匹配的子串个数。

当操作为 $1$ 时，即将 $S$ 变为 `S()`。那么 $x$ 就更新为 $x + y + 1$，$y$ 就更新为 $y + 1$。

当操作为 $2$ 时。将 $x$ 更新为 $x + 1$，$y$ 更新为 $1$。

对于这种修改变量的题目，很容易想到使用线段树维护矩阵来做。

我们构造当前矩阵为 $\begin{bmatrix}
 x & y & 1
\end{bmatrix}$，那么对于操作 $1$，我们要将矩阵变成 $\begin{bmatrix}
 x + y + 1 & y + 1 & 1
\end{bmatrix}$。

那么很容易构造出矩阵 $A$，使得 $\begin{bmatrix}
 x & y & 1
\end{bmatrix} \times A = \begin{bmatrix}
 x + y + 1 & y + 1 & 1
\end{bmatrix} $：

$$
A=\begin{bmatrix}
 1 & 0 & 0 \\
 1 & 1 & 0 \\
 1 & 1 & 1
\end{bmatrix}
$$

构造操作 $2$ 的矩阵同理，矩阵为：

$$
\begin{bmatrix}
 1 & 0 & 0 \\
 0 & 0 & 0 \\
 1 & 1 & 1
\end{bmatrix}
$$

接下来考虑加入操作 $3$ 怎么做。很容易发现如果想取消第 $x$ 次操作带来的贡献，只需要把第 $x$ 个矩阵置为单位矩阵即可。

最后对于第 $i$ 次操作，只需要输出第 $1$ 个矩阵到第 $i$ 的乘积再乘上矩阵 $\begin{bmatrix}
 1 & 1 & 1
\end{bmatrix}$ 之后的矩阵的第一个元素即可。该操作使用线段树维护单点修改，区间查询。

时间复杂度 $O(n\log n)$。

:::info[Code]
```cpp
struct Matrix {
	ll a[4][4] ;
    int h , w ;
	void init () {a[1][1] = a[2][2] = a[3][3] = 1 , h = w = 3 ;}
	void init2 () {a[1][1] = a[2][1] = a[2][2] = a[3][1] = a[3][2] = a[3][3] = 1 , h = w = 3;}
	void init3 () {a[1][1] = a[3][1] = a[3][2] = a[3][3] = 1 , h = w = 3;}
	void init4 () {a[1][1] = a[1][2] = a[1][3] = 1 , h = 1 , w = 3;}
	void init5 () {memset (a , 0 , sizeof a);}
	Matrix operator * (Matrix b) {
		Matrix ans ;
		ans.init5() ;
		ans.h = h , ans.w = b.w ;
		for (int i = 1 ; i <= h ; i++) {
			for (int j = 1 ; j <= b.w ; j++) {
				for (int k = 1 ; k <= w ; k++) {
					ans.a[i][j] += (a[i][k] * b.a[k][j]) ;
				}
			}
		}
		return ans ;
	}
}tree[N << 2];

int n , d[N] , rot[N] , opt[N];

#define lc (p << 1)
#define rc (p << 1 | 1)

void up (int p) {
	tree[p] = tree[lc] * tree[rc] ;
}

void build (int p , int l , int r) {
	if (l == r) { 
		tree[p].init5() ;
		tree[p].init() ;
		return ;
	}
	int mid = l + r >> 1 ;
	build (lc , l , mid) ;
	build (rc , mid + 1 , r) ;
	up (p) ;
}

void upd (int p , int l , int r , int pos , int op) {
	if (l == r && l == pos) {
		tree[p].init5() ;
		if (op < 0) tree[p].init() ;
		else if (op == 1) tree[p].init2() ;
		else tree[p].init3() ;
		return ;
	}
	int mid = l + r >> 1; 
	if (pos <= mid) upd (lc , l , mid , pos , op) ;
	else upd (rc , mid + 1 , r , pos , op) ;
	up (p) ;
}

int main (){
	ios::sync_with_stdio(false) , cin.tie(nullptr) ;
	
	Matrix base ;
	base.init5() ;
	base.init4() ;

	cin >> n;
	
	build (1 , 1 , n) ;
	
	for (int i = 1 ; i <= n ; i++) {
		int op , x ;
		cin >> op ;
		if (op == 1) {
			d[i] = rot[i] = i ;
			opt[i] = op ;
			upd (1 , 1 , n , i , 1) ;
		} else if (op == 2) {
			d[i] = rot[i] = i ;
			opt[i] = op ;
			upd (1 , 1 , n , i , 2) ;
		} else {
			cin >> x ;
			rot[i] = x ;
			d[i] = d[rot[i]] ;
			opt[i] = -opt[rot[i]] ;
			upd (1 , 1 , n , d[i] , opt[i]) ;
		}
		printf ("%lld\n" , (base * tree[1]).a[1][1]) ;
	}

	return 0 ;
}
```

:::
