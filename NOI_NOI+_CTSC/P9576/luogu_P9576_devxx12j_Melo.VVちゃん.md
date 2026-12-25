Ciallo～(∠・ω< )⌒★。

文章作者想玩 Gal，有没有人能 v50 帮帮他（＼kel。

首先我们有平凡的情况，如果目标串本身就在模板串中出现过，那么只要任取 $l,r$ 全在这个串的前面或者后面就行，这个可以组合数直接算的。

然后考虑拼接成目标串怎么算，那么考虑我们已经知道了 $l',r'$ 在模板串上对应的位置，应该如何求出所有合法的 $l,r$ 的组合。

我们可以直接二分加哈希求出以位置 $i$ 开头的与目标串前缀相同的最长的长度，记为 $pre_i$。同理可以算出以 $i$ 结尾的与目标串后缀相同的最长的长度，记为 $suf_i$。

那么一组 $l',r',l,r$ 满足条件的要求是：

$$r-l+1>m$$

$$pre_{l'}+suf_{r'}\ge m$$

$$pre_{l'}\ne m,suf_{r'}\ne m$$

其中 $m=|t|$，不能等于 $m$ 是因为等于 $m$ 的情况前面已经算了。

那么现在的问题是求又多少组满足条件的 $l,r$，等价于求有多少 $u\in[1,\min(m-1,pre_{l'})],v\in[1,\min(m-1,suf_{r'})],u+v=m$。

这个可以求出来是 $pre_{l'}+suf_{r'}-m+1$。

你问为啥等价？考虑任何不等价的情况，只能是以 $l'$ 开头的前缀和以 $r'$ 结尾的后缀发生了重合，但是如果这样不满足 $pre_{l'}+suf_{r'}\ge m$ 的限制，矛盾，所以是双射。

那剩下的问题就是一个二维数点，咋做都行，把 $r'$ 扫描线干掉，然后树状数组就可以了。

以下是代码。

```cpp
#include "bits/stdc++.h"
#define f(i ,m ,n ,x) for (int i = (m) ; i <= (n) ; i += (x))
using ll = long long ;

constexpr int N = 4e5 + 7 ; constexpr ll mod1 = 1e7 + 121 ,mod2 = 1e8 + 123 ,bs = 131ll ;
char s[N] ,t[N] ; int pre[N] ,suf[N] ,n ,m ; ll cor[27] ,h1s[N] ,h2s[N] ,h1t[N] ,h2t[N] ,pw1[N] ,pw2[N] ,ans ;

class BIT {
private :
	#define lowbit(x) ((x) & (-(x)))
	ll ans[N] ;
public :
	inline void modify (int cur ,ll k) { f (i ,cur ,n ,lowbit (i)) ans[i] += k ;}
	inline ll query (int cur) {
		ll res = 0 ;
		for (int i = cur ; i ; i -= lowbit (i)) res += ans[i] ;
		return res ;
	}
} bit1 ,bit2 ;

int main () {
	std :: ios :: sync_with_stdio (false) ;
	std :: cin.tie (nullptr) ,std :: cout.tie (nullptr) ;
	
	std :: cin >> (s + 1) >> (t + 1) ;
	n = std :: strlen (s + 1) ,m = std :: strlen (t + 1) ;
	pw1[0] = pw2[0] = 1ll ; f (i ,1 ,std :: max (n ,m) ,1)
		pw1[i] = pw1[i - 1] * bs % mod1 ,pw2[i] = pw2[i - 1] * bs % mod2 ;
	std :: mt19937 rng 
	(std :: chrono :: system_clock :: now ().time_since_epoch ().count ()) ;
	std :: uniform_int_distribution < ll > rnd (1 ,mod1 - 1) ;
	f (i ,0 ,25 ,1) cor[i] = rnd (rng) ;
	f (i ,1 ,n ,1)
		h1s[i] = (h1s[i - 1] * bs % mod1 + cor[s[i] - 'a']) % mod1 ,
		h2s[i] = (h2s[i - 1] * bs % mod2 + cor[s[i] - 'a']) % mod2 ;
	f (i ,1 ,m ,1)
		h1t[i] = (h1t[i - 1] * bs % mod1 + cor[t[i] - 'a']) % mod1 ,
		h2t[i] = (h2t[i - 1] * bs % mod2 + cor[t[i] - 'a']) % mod2 ;
	auto hash1 = [] (ll *h ,int l ,int r) -> ll {
		return (h[r] + mod1 - h[l - 1] * pw1[r - l + 1] % mod1) % mod1 ;
	} ;
	auto hash2 = [] (ll *h ,int l ,int r) -> ll {
		return (h[r] + mod2 - h[l - 1] * pw2[r - l + 1] % mod2) % mod2 ;
	} ;
	
	f (i ,1 ,n ,1) {
		int l = 1 ,r = std :: min (n - i + 1 ,m) ,ans = 0 ;
		pre[i] = [&i ,&hash1 ,&hash2 ,&l ,&r ,&ans] () -> int {
			while (l <= r) {
				int mid = l + r >> 1 ;
				if (hash1 (h1s ,i ,i + mid - 1) == hash1 (h1t ,1 ,mid)
				&& hash2 (h2s ,i ,i + mid - 1) == hash2 (h2t ,1 ,mid)) l = (ans = mid) + 1 ;
				else r = mid - 1 ;
			} return ans ;
		} () ;
		
		l = 1 ,r = std :: min (i ,m) ,ans = 0 ;
		suf[i] = [&i ,&hash1 ,&hash2 ,&l ,&r ,&ans] () -> int {
			while (l <= r) {
				int mid = l + r >> 1 ;
				if (hash1 (h1s ,i - mid + 1 ,i) == hash1 (h1t ,m - mid + 1 ,m)
				&& hash2 (h2s ,i - mid + 1 ,i) == hash2 (h2t ,m - mid + 1 ,m)) l = (ans = mid) + 1 ;
				else r = mid - 1 ;
			} return ans ;
		} () ;
	}
	
	f (i ,1 ,n ,1) {
		if (suf[i] == m) 
			ans += (1ll * (n - i) * (n - i + 1) >> 1) + (1ll * (i - m) * (i - m + 1) >> 1) ;
		((suf[i] == m) && (suf[i] --)) ,((pre[i] == m) && (pre[i] --)) ;
	}
	f (r ,m + 1 ,n ,1) {
		bit1.modify (m - pre[r - m] ,1) ,bit2.modify (m - pre[r - m] ,pre[r - m]) ;
		if (! suf[r]) continue ;
		ans += bit2.query (suf[r]) + 1ll * (suf[r] - m + 1) * bit1.query (suf[r]) ;
	} std :: cout << ans << '\n' ;
	return 0 ;
}
```
