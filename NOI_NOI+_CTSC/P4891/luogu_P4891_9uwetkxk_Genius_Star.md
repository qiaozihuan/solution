### 思路：

注意到每次修改是不降的。

那么对于操作 $1$，令 $a_x \gets v$，相当于会将 $C$ 中的一段区间改为 $v$，由于 $C$ 单调不降，线段树上二分找右端点即可，设这段区间是 $[l, r]$。

首先我们要除掉原来 $[l, r]$ 的贡献，然后乘上赋值为 $v$ 后的贡献，因为单点的贡献是 $\min(B_i, C_i)$，故 $[l, r]$ 这段新的贡献是所有满足 $B_i \le v$ 的 $B_i$ 的乘积乘上 $v$ 的满足 $B_i > v$ 的 $B_i$ 的个数次方。

我们需要支持查询一个区间小于等于 $v$ 的所有数的乘积，容易想到主席树 $root_i$ 表示 $[1, i]$ 内所有数形成的值域线段树，则询问 $[l, r]$ 的贡献是 $root_r$ 中 $[1, v]$ 的乘积除以 $root_{l - 1}$ 中 $[1, v]$ 的乘积。

我们还要查询区间 $>v$ 的个数，那么上面值域线段树中维护区间乘积，区间元素个数即可，则 $>v$ 的个数相当于一个后缀的查询。

但是它有对于 $B$ 的单点修改，考虑树状数组套线段树即可。

但是我们要如何处理查询 $[l, r]$ 的答案？考虑记一个 $tag$ 表示将这个区间的 $C$ 都赋值为 $v$ 了。

下传标记到 $[l, mid], [mid + 1, r]$ 时，我们需要按照上面的方式进行两次树套树的查询。

对 $B_x$ 进行修改时，需要先下传 $rt \to x$ 的所有懒标记，再对 $B_x$ 进行修改，然后更新 $x$ 处的贡献 $\min(B_x, C_x)$。

注意需要离散化。

时间复杂度为 $O(N \log^3 N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 1e5 + 10, M = 3e5 + 10, mod = 1e9 + 7;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
struct Ques{
	int op, x, y;
}Q[N];
struct Node{
	int l, r;
	int data, tag;
	int mul;
}X[N << 2];
int n, q, op, x, y, cnt;
int a[N], b[N], s[N], h[M], inv[M];
inline int qpow(int a, int b){
	int ans = 1;
	while(b){
		if(b & 1)
		  ans = 1ll * ans * a % mod;
		a = 1ll * a * a % mod;
		b >>= 1;
	}
	return ans;
}
namespace Tree{
	class Seg{
	public:
		Seg(){
			newnode(rt);
		}
		struct Node{
			Node *lchild, *rchild;
			int mul, sum;
		};
		Node *rt;
		inline void newnode(Node* &q){
			q = new Node;
			q -> lchild = q -> rchild = NULL;
			q -> mul = 1, q -> sum = 0;
		}
		inline void pushup(Node* &q){
			q -> mul = 1, q -> sum = 0;
			if(q -> lchild != NULL){
				q -> mul = 1ll * q -> mul * q -> lchild -> mul % mod;
				q -> sum += q -> lchild -> sum;
			}
			if(q -> rchild != NULL){
				q -> mul = 1ll * q -> mul * q -> rchild -> mul % mod;
				q -> sum += q -> rchild -> sum;
			}
		}
		inline void update(Node* &q, int l, int r, int i, int v){
			if(q == NULL)
			  newnode(q);
			if(l == i && i == r){
				q -> sum += v;
				if(v == 1)
				  q -> mul = 1ll * q -> mul * h[i] % mod;
				else
				  q -> mul = 1ll * q -> mul * inv[i] % mod;
				return ;
			}
			int mid = (l + r) >> 1;
			if(i <= mid)
			  update(q -> lchild, l, mid, i, v);
			else if(i > mid)
			  update(q -> rchild, mid + 1, r, i, v);
			pushup(q);
		}
		inline int askmul(Node* &q, int l, int r, int i){
			if(q == NULL)
			  return 1;
			if(r <= i)
			  return q -> mul;
			int mid = (l + r) >> 1;
			if(i <= mid)
			  return askmul(q -> lchild, l, mid, i);
			else{
				if(q -> lchild == NULL)
				  return askmul(q -> rchild, mid + 1, r, i);
				else
				  return 1ll * q -> lchild -> mul * askmul(q -> rchild, mid + 1, r, i) % mod;
			}
		}
		inline int asksum(Node* &q, int l, int r, int i){
			if(q == NULL)
			  return 0;
			if(l >= i)
			  return q -> sum;
			int mid = (l + r) >> 1;
			if(i > mid)
			  return asksum(q -> rchild, mid + 1, r, i);
			else{
				if(q -> rchild == NULL)
				  return asksum(q -> lchild, l, mid, i);
				else
				  return q -> rchild -> sum + asksum(q -> lchild, l, mid, i);
			}
		}
		inline void update(int i, int v){
			update(rt, 1, cnt, i, v);
		}
		inline int askmul(int i){
			return askmul(rt, 1, cnt, i);		
		}
		inline int asksum(int i){
			if(i > cnt)
			  return 0;
			return asksum(rt, 1, cnt, i);
		} 
	}Tr[N];
	inline void add(int x, int v, int op){
		for(int i = x; i <= n; i += lowbit(i))
		  Tr[i].update(v, op);
	}
	inline pair<int, int> query(int x, int v){
		int mul = 1, sum = 0;
		for(int i = x; i; i -= lowbit(i)){
			mul = 1ll * mul * Tr[i].askmul(v) % mod;
			sum += Tr[i].asksum(v + 1); 
		}
		return {mul, sum};
	}
};
inline void pushup(int k){
	X[k].data = X[k << 1 | 1].data;
	X[k].mul = 1ll * X[k << 1].mul * X[k << 1 | 1].mul % mod;
}
inline void assign(int k, int v){
	int l = X[k].l, r = X[k].r;
	auto L = Tree::query(l - 1, v), R = Tree::query(r, v);
	X[k].mul = 1ll * R.fi * qpow(L.fi, mod - 2) % mod * qpow(h[v], R.se - L.se) % mod;
	X[k].data = X[k].tag = v;
}
inline void push_down(int k){
	if(X[k].tag != -1){
		assign(k << 1, X[k].tag);
		assign(k << 1 | 1, X[k].tag);
		X[k].tag = - 1;
	}
}
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	X[k].tag = -1;
	if(l == r){
		X[k].data = s[l];
		X[k].mul = h[min(s[l], b[l])];
		return ;
	}
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
	pushup(k);
}
inline void update(int k, int i){
	if(X[k].l == i && i == X[k].r){
		X[k].mul = h[min(X[k].data, b[i])];
		return ;
	}
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(i <= mid)
	  update(k << 1, i);
	else
	  update(k << 1 | 1, i);
	pushup(k);
}
inline int ask(int k, int i){
	if(X[k].l == i && i == X[k].r)
	  return X[k].data;
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(i <= mid)
	  return ask(k << 1, i);
	else
	  return ask(k << 1 | 1, i);
}
inline int find(int k, int v){
	if(X[k].l == X[k].r){
		if(X[k].data < v)
		  return n + 1;
		else
		  return X[k].l;
	}
	push_down(k);
	if(X[k << 1].data < v)
	  return find(k << 1 | 1, v);
	else
	  return find(k << 1, v);
}
inline void update(int k, int l, int r, int v){
	if(X[k].l == l && r == X[k].r){
		assign(k, v);
		return ; 
	}
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  update(k << 1, l, r, v);
	else if(l > mid)
	  update(k << 1 | 1, l, r, v);
	else{
		update(k << 1, l, mid, v);
		update(k << 1 | 1, mid + 1, r, v);
	}
	pushup(k);
}
int main(){
	n = read(), q = read();
	for(int i = 1; i <= n; ++i){
		a[i] = read();
		s[i] = max(s[i - 1], a[i]);
		h[++cnt] = a[i];
	}
	for(int i = 1; i <= n; ++i){
		b[i] = read();
		h[++cnt] = b[i];
	}
	for(int i = 1; i <= q; ++i){
		Q[i] = {(int)read(), (int)read(), (int)read()};
		h[++cnt] = Q[i].y;
	}
	sort(h + 1, h + cnt + 1);
	cnt = unique(h + 1, h + cnt + 1) - (h + 1);
	for(int i = 1; i <= cnt; ++i)
	  inv[i] = qpow(h[i], mod - 2);
	for(int i = 1; i <= n; ++i){
		a[i] = lower_bound(h + 1, h + cnt + 1, a[i]) - h;
		s[i] = lower_bound(h + 1, h + cnt + 1, s[i]) - h;
		b[i] = lower_bound(h + 1, h + cnt + 1, b[i]) - h;
		Tree::add(i, b[i], 1);
	}
	build(1, 1, n);
	for(int i = 1; i <= q; ++i){
		op = Q[i].op, x = Q[i].x, y = Q[i].y;
		y = lower_bound(h + 1, h + cnt + 1, y) - h;
		if(!op){
			if(y > ask(1, x)){
				int l = x, r = find(1, y) - 1;
				update(1, l, r, y);
			}
		}
		else{
			int lst = b[x];
			b[x] = y;
			update(1, x);
			Tree::add(x, lst, -1);
			Tree::add(x, y, 1);
		}
		write(X[1].mul);
		putchar('\n');
	}
	return 0;
}
```
