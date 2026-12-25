场上没看这题，亏大了呜呜呜。

### 思路：

因为 $a$ 序列中都是非负数，则对于 `yy` 来说，肯定是能选多长就选多长。

则定义一个点 $i$ 是合法的当且仅当区间 $[i,i + c_2 - 1]$ 的和是 $>w_2$ 的（即 `yy` 能染蓝），定义 $\sum(l,r),\max(l,r)$ 表示区间的和，最大值。 

对于一个询问 $[l,r]$，先进行分类讨论。

若 $r - l + 1 < c_2$：

- 若 `youyou` 能一次全部染红当且仅当 $r - l + 1 \le c_1$ 且 $\sum(l,r) \le w_1$ 的，此时 `youyou` 显然胜利。
- 否则，若 $\sum(l,r) > w_2$ 的，那么 `yy` 能一次全部染蓝，故每次 `youyou` 操作完后，`yy` 都可以将其覆盖掉，则 `youyou` 不可能胜利。
- 否则若 $\sum(l,r) \le w_2$，此时 `yy` 无法进行任何操作，故只要 $\max(l,r) \le w_1$，`youyou` 就能在有限次数内全部染红获得胜利。

对于 $r - l + 1 \ge c_2$ 的情况，设区间 $[l,r]$ 中最近的合法点是 $i$，最远的合法点是 $j$，那么 `yy` 可以选择在 $[i, i + c_2 - 1],[j, j + c_2  - 1]$ 进行染色。

那么若 `youyou` 无法一次性将 $[i, j + c_2 - 1]$ 进行染色，则肯定无法胜利；因为若 `youyou` 刚染了左/右边，`yy` 就可以将左/右边重新染蓝，这样就会无限进行下去。

现在问题变为找到最近的合法点 $i$ 和最远的合法点 $j$，暴力找最坏是 $O(nq)$ 的，实现好的话可以得到 80pts，考虑继续优化。

令每个点 $i$ 的权值为 $\sum(i,i + c_2 - 1)$，使用线段树维护区间权值最大值，此时就可以在线段树上二分了；则题目中的单点修改就变为了区间修改。

时间复杂度为 $O(q \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define pi pair<ll,ll>
#define pii pair<ll,pair<ll,ll>>
#define iip pair<pair<ll,ll>,ll>
#define ppii pair<pair<ll,ll>,pair<ll,ll>>
#define fi first
#define se second
#define full(l,r,x) for(auto it = l; it != r; ++it) (*it)=x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1,s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i,l,r) for(register int i = l; i <= r; ++i)
#define _For(i,l,r) for(register int i = r; i >= l; --i)
using namespace std;
using namespace __gnu_pbds;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 3e5 + 10; 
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
bool F;
int n, q, op, x, y, l, r, c1, c2;
ll w1, w2;
ll a[N], s[N];
namespace Tree{
	ll a[N];
	inline void add(int x, int v){
		for(int i = x; i <= n; i += lowbit(i))
		  a[i] += v;
	}
	inline ll query(int x){
		ll ans = 0;
		for(int i = x; i; i -= lowbit(i))
		  ans += a[i];
		return ans;
	}
};
namespace Seg{
	#define ls(k) k << 1
	#define rs(k) k << 1 | 1
	struct Node{
		int l, r;
		ll data;
		ll Max;
		ll tag;
	}X[N<<2];
	inline void pushup(int k){
		X[k].Max = max(X[ls(k)].Max, X[rs(k)].Max);
		X[k].data = max(X[ls(k)].data, X[rs(k)].data);
	}
	inline void add(int k, ll v){
		X[k].Max += v;
		X[k].tag += v;
	}
	inline void push_down(int k){
		if(X[k].tag){
			add(ls(k), X[k].tag);
			add(rs(k), X[k].tag);
			X[k].tag = 0;
		}
	}
	inline void build(int k, int l, int r){
		X[k].l = l, X[k].r = r;
		if(l == r){
			X[k].data = a[l];
			X[k].Max = s[min(l + c2 - 1, n)] - s[l - 1];
			return ;
		}
		int mid = (l + r) >> 1;
		build(ls(k), l, mid);
		build(rs(k), mid + 1, r);
		pushup(k);
	}
	inline void update(int k, int i, int v){
		if(X[k].l == i && i == X[k].r){
			X[k].data += v;
			return ;
		}
		push_down(k); 
		int mid = (X[k].l + X[k].r) >> 1;
		if(i <= mid)
		  update(ls(k), i, v);
		else
		  update(rs(k), i, v);
		pushup(k);
	}
	inline void update(int k, int l, int r, int v){
		if(X[k].l == l && r == X[k].r){
			add(k, v);
			return ;
		}
		push_down(k);
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
		  update(ls(k), l, r, v);
		else if(l > mid)
		  update(rs(k), l, r, v);
		else{
			update(ls(k), l, mid, v);
			update(rs(k), mid + 1, r, v);
		} 
		pushup(k);
	}
	inline ll query(int k, int l, int r){
		if(X[k].l == l && r == X[k].r)
		  return X[k].data;
		push_down(k);
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
		  return query(ls(k), l, r);
		else if(l > mid)
		  return query(rs(k), l, r);
		else
		  return max(query(ls(k), l, mid), query(rs(k), mid + 1, r));
	} 
	inline int ask1(int k){
		if(X[k].l == X[k].r)
		  return X[k].l;
		push_down(k);
		if(X[ls(k)].Max > w2)
		  return ask1(ls(k));
		else
		  return ask1(rs(k));
	}
	inline int ask2(int k){
		if(X[k].l == X[k].r)
		  return X[k].l;
		push_down(k);
		if(X[rs(k)].Max > w2)
		  return ask2(rs(k));
		else
		  return ask2(ls(k));
	}
	inline int Ask1(int k, int l, int r){
		if(X[k].l == l && r == X[k].r){
			if(X[k].Max > w2 && F){
				F = 0;
				return ask1(k);
			}
			return 1e9 + 10;
		}
		push_down(k);
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
		  return Ask1(ls(k), l, r);
		else if(l > mid)
		  return Ask1(rs(k), l, r);
		else{
			int x = Ask1(ls(k), l, mid);
			int y = Ask1(rs(k), mid + 1, r);
			return min(x, y);
		}	
	}
	inline int Ask2(int k, int l, int r){
		if(X[k].l == l && r == X[k].r){
			if(X[k].Max > w2 && F){
				F = 0;
				return ask2(k);
			}
			return 0;
		}
		push_down(k);
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
		  return Ask2(ls(k), l, r);
		else if(l > mid)
		  return Ask2(rs(k), l, r);
		else{
			int y = Ask2(rs(k), mid + 1, r);
			int x = Ask2(ls(k), l, mid);
			return max(x, y);
		}	
	}
};
bool End;
int main(){
	n = read(), q = read(), c1 = read(), c2 = read(), w1 = read(), w2 = read();
	for(int i = 1; i <= n; ++i){
		a[i] = read();
		s[i] = s[i - 1] + a[i];
		Tree::add(i, a[i]);
	}
	Seg::build(1, 1, n);
	while(q--){
		op = read();
		if(op == 1){
			x = read(), y = read();
			Tree::add(x, y);
			Seg::update(1, x, y);
			Seg::update(1, max(1, x - c2 + 1), x, y);
		}
		else{
			l = read(), r = read();
			if(r - l + 1 < c2){
				ll sum = Tree::query(r) - Tree::query(l - 1);
				if(sum <= w1 && r - l + 1 <= c1)
				  puts("cont");
				else{
					if(sum > w2)
					  puts("tetris");
					else{
						if(Seg::query(1, l, r) <= w1)
						  puts("cont");
						else
						  puts("tetris");
					}
				}
				continue;
			}
			F = 1;
			int L = Seg::Ask1(1, l, r - c2 + 1);
			F = 1;
			int R = Seg::Ask2(1, l, r - c2 + 1) + c2 - 1;
			if(L == 1e9 + 10){
				if(Seg::query(1, l, r) <= w1)
				  puts("cont");	
				else
				  puts("tetris");
				continue;
			}
			if(R - L + 1 > c1 || Tree::query(R) - Tree::query(L - 1) > w1)
			  puts("tetris");
			else
			  puts("cont");	
		}
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
