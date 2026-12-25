发现 $a$ 值域很小而 $b$ 很大，这启发我们在值域上做一些手脚。

首先把全选 $b$ 的情况单独算一下，那么之后如果我们不得不选 $a$，显然答案不超过 $5\times10^5$。

那么考虑直接去枚举答案，这个也不很好做。但是我们发现如果选了一个 $a_i$，那么 $\forall j,a_j=a_i$，在 $j$ 位置上选 $a$ 肯定不劣于选 $b$。

换句话说，就是，对于所有 $a$ 相同的位置，要么全选 $a$，要么全选 $b$．

而且 $\gcd$ 这个东西是具有结合律的，也就是说我们可以随意选择计算的顺序。

这说明我们可以把所有 $a$ 相等的位置进行合并，合并成一个，合并完之后当作一组新数，其中 $a$ 不变，$b$ 是原来的 $b$ 的 $\gcd$。这样不影响最终的答案。

现在我们来枚举答案 $x$，进一步想到，如果某个位置的 $a_i$ 是 $x$ 的倍数，直接选就好了，否则我们才会选 $b$。

也就是说我们只要看所有的 $x$ 不整除 $a_i$ 的 $\gcd_i(b_i)$ 是不是 $x$ 的倍数就可以了。

那能不能快速求出上面这个东西呢？我们发现，把这好多组数按照 $a_i$ 从大到小排序之后，整个序列被所有的 $a$ 中若干个 $x$ 的倍数分成了一些区间。

这启发我们以 $a$ 为下标，$b$ 为值建立 ST 表，每次只要暴力查区间算就可以了，这个是 $\mathcal{O}(V\ln V)$ 的，非常不错。

然而如果用普通的 $\gcd$ 求法会爆炸，所以我们使用一下快速 $\gcd$，可以看[这里](https://www.luogu.com.cn/problem/P5435)。

遂拿下。

```cpp
#include "bits/stdc++.h"
#define int long long 
#define f(i ,m ,n ,x) for (int i = (m) ; i <= (n) ; i += (x))

template < typename T > inline void read ( T &x ) {
	x = 0 ;
	bool flag (0) ; char ch = getchar () ;
	while (! isdigit (ch)) {
		flag = ch == '-' ;
		ch = getchar () ;
	} while (isdigit (ch)) {
		x = (x << 1) + (x << 3) + (ch ^ 48) ;
		ch = getchar () ; 
	} flag ? x = - x : 0 ;
} template < typename T ,typename ...Args >
inline void read ( T &x ,Args &...tmp ) {
	read (x) ,read (tmp...) ;
}

const int N = 5e5 + 7 ;
int n ,st[N][20] ,ans ,lg[N] ,m ;

signed main () {
	#define ctz __builtin_ctzll
	auto __gcd = [] (int a ,int b) -> int {
		if (! a || ! b) return a | b ;
		static int atz ,btz ;
		atz = ctz (a) ,btz = ctz (b) ;
		static int z ; z = std :: min (atz ,btz) ;
		b >>= btz ;
		while (a) {
			a >>= atz ;
			int minu = std :: abs (a - b) ;
			atz = ctz (minu) ;
			b = std :: min (a ,b) ;
			a = minu ;
		} return b << z ;
 	} ;
 	#undef ctz
	
	read (n) ; f (i ,1 ,n ,1) {
		int a ,b ; read (a ,b) ;
		m = std :: max (m ,a) ;
		ans = __gcd (ans ,b) ;
		st[a][0] = __gcd (st[a][0] ,b) ;
	}

    if (ans >= m) return std :: cout << ans << '\n' ,0 ;
	
	//f (i ,1 ,m ,1) if (st[i][0]) std :: cerr << "lzk " << i << ' ' << st[i][0] << '\n' ;
		
	f (i ,2 ,m ,1) lg[i] = lg[i >> 1] + 1 ;
	f (j ,1 ,lg[m] ,1) f (i ,1 ,m - (1 << j) + 1 ,1)
		st[i][j] = __gcd (st[i][j - 1] ,st[i + (1 << j - 1)][j - 1]) ;
	
	auto gcd = [&] (int l ,int r) -> int {
		int lgn = lg[r - l + 1] ;
		return __gcd (st[l][lgn] ,st[r - (1 << lgn) + 1][lgn]) ;
	} ;

    int res = ans ;
	for (int i = m ; i > res ; i --) {
		int ans = 0 ;
		f (j ,1 ,m ,i) {
			ans = __gcd (ans ,gcd (j ,std :: min (m ,j + i - 2))) ;
            if (ans / i * i != ans) break ;
        }
		if (ans / i * i == ans) ans = i ;
		else ans = 0 ;
		if (ans) return std :: cout << ans << '\n' ,0 ;
	} std :: cout << ans << '\n' ;
	return 0 ;
}
```
