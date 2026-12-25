典中典题。

考虑一个数 $a_i$，被若干次**有实质的**修改变为 $1$ 的次数至多为 $a_i$ 的质因子个数，最坏情况为 $\log a_i$。

那再来考虑怎样的修改是一次有实质的修改，对于一段区间 $[l,r]$，如果当 $i \in [l,r]$ 但是所有的 $a_i = \gcd(a_i,x)$ 的话，这样的修改跟没修改一样，需要避免。  
具体如何避免？可以考虑存储 $[l,r]$ 的最小公倍数 $lcm$，因为 $lcm \bmod a_i = 0$，所以当 $x \bmod lcm = 0$ 时 $x \bmod a_i = 0$，线段树维护 $lcm$ 即可，如果 $lcm$ 超过 $x$ 范围 $10^{18}$ 的话记录成另一个特殊的数即可。  
这样保证了每个数最多修改 $\log a_i$ 次。

线段树额外维护一个 $sum$ 即可，复杂度 $O(n \log n \log a_i)$。

```cpp
const int N = 2e5 + 10;
int a[N];
struct SegTree {
	struct Tree {
		int l, r, lcm;
		unsigned sum;
	} t[N << 2];
	#define ls (k << 1)
	#define rs (k << 1 | 1)
	#define mid ((l + r) >> 1)
	void pushup(int k) {
		if (t[ls].lcm < 0 || t[rs].lcm < 0) t[k].lcm = -1;
		else {
			int gcd = __gcd(t[ls].lcm, t[rs].lcm);
			assert(t[ls].lcm && t[rs].lcm);
			int x = t[ls].lcm / gcd;
			if (t[rs].lcm > 1e18 / x) {
				t[k].lcm = -1;
			} else {
				t[k].lcm = x * t[rs].lcm;
			}
		}
		t[k].sum = t[ls].sum + t[rs].sum;
	}
	void build(int k, int l, int r) {
		t[k].l = l; t[k].r = r;
		if (l == r) {
			t[k].lcm = a[l];
			t[k].sum = a[l];
			return ;
		}
		build(ls, l, mid); build(rs, mid+1, r);
		pushup(k);
	}
	unsigned query(int k, int L, int R) {
		int l = t[k].l, r = t[k].r;
		//cout << l << ' ' << L << ' ' << r << ' ' << R << '\n';
		if (L <= l && R >= r) return t[k].sum;
		unsigned ans = 0;
		if (L <= mid) ans += query(ls, L, R);
		if (R > mid) ans += query(rs, L, R);
		return ans;
	}
	void change(int k, int L, int R, int x) {
		int l = t[k].l, r = t[k].r;
		if (t[k].lcm > 0 && x % t[k].lcm == 0) return ;
		if (l == r) {
			a[l] = __gcd(a[l], x);
			t[k].lcm = a[l]; 
			t[k].sum = a[l];
			return ;
		}
		if (L <= mid) change(ls, L, R, x);
		if (R > mid) change(rs, L, R, x);
		pushup(k); 
	}
	#undef ls
	#undef rs
	#undef mid
} seg;
signed main() {
	int n, m; read(n, m);
	for (int i=1;i<=n;++i) read(a[i]);
	seg.build(1,1,n);
	while(m--){
		int op=read(),l=read(),r=read(),x;
		if(op==1){
			read(x);
			seg.change(1,l,r,x);
		}else{
			printf("%u\n", seg.query(1,l,r));
		}
	}
	return 0;
}
```
