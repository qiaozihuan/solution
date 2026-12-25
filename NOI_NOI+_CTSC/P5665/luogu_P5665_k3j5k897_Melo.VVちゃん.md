好玩！

提供一种比较不同的贪心证明方式？

结论：在转移的时候，我们尽量让当前的结尾段规模最小，一定最优。

假设我们现在有一个结尾段 $s_i$ 和他的上一段 $s_{i-1}$，此时我们有 $s_i\ge s_{i-1}$，接下来我们考虑要是他俩中间还有一个数 $a$，这个数既可以分到 $s_{i-1}$ 也可以分到 $s_i$，哪一个更优，分到 $s_{i-1}$ 的贡献是 $(s_{i-1}+a)^2$，分到 $s_i$ 的贡献是 $(s_i+a)^2$，显然前者贡献更小。

同时分到前面我们也可以保证最后一段规模尽量小，对后面的约束也就越宽松。

总结一下，如果一个数能不分到最后一段，我们一定不把他分到最后一段。

得证。

那么我们可以 dp，设 $dp_i$ 表示当前最后一段以 $i$ 结尾，上一段的结尾最靠后能在哪里，如果 $dp_i=j$ 的话，那么显然最后一段是 $[j+1,i]$。

考虑对于一个 $dp_i$，能够合法转移到他的 $j$ 需要满足什么条件，不难发现是 $[dp_j+1,j]$ 这段的和小于 $[j+1,i]$ 这段。

进行前缀和操作，条件等价于 $sum_j-sum_{dp_j}\le sum_i-sum_j$，移项有 $sum_i\ge 2\times sum_j-sum_{dp_j}$．

右边只和 $j$ 有关，可以使用单调队列优化。

队尾的维护比较简单，队头的维护说一说。

观察到 $sum_i$ 单增，那么对于一个队头 $j$，如果他在队列中的后一个元素也满足上面不等式，那队头就没用了，弹掉。

复杂度是我们熟悉的 $\Theta(n)$。

这题比较卡常，稍微卡一卡就可以了。

Code


```cpp
#include <bits/stdc++.h>
#define f(i ,m ,n ,x) for (int i = (m) ; i <= (n) ; i += (x))
using ll = long long ; using i128 = __int128 ;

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

const int N = 4e7 + 7 ,M = 1e5 + 7 ;
const ll mod = 1ll << 30 ;
int n ,type ,dp[N] ,m ,q[N] ,h = 1 ,t ,b[N] ,p[M] ,l[M] ,r[M] ,x ,y ,z ,a[N] ;
ll sum[N] ;
i128 ans ;

template < typename T > inline void print ( T x ) {
	if (x >= 10) print (x / 10) ;
	putchar (x % 10 + '0') ;
}

int main () {
	read (n ,type) ;
	if (! type) { f (i ,1 ,n ,1) read (a[i]) ; goto her ;}
	read (x ,y ,z ,b[1] ,b[2] ,m) ;
	f (i ,1 ,m ,1) read (p[i] ,l[i] ,r[i]) ;
	f (i ,1 ,n ,1) {
		if (i > 2) b[i] = (1ll * x * b[i - 1] + 1ll * y * b[i - 2] + 1ll * z) % mod ;
		int j = std :: lower_bound (p + 1 ,p + m + 1 ,i) - p ;
		a[i] = (b[i] % (r[j] - l[j] + 1)) + l[j] ;
	} 
	her : ;
	f (i ,1 ,n ,1) sum[i] = sum[i - 1] + 1ll * a[i] ;
	q[++ t] = 1 ;
	f (i ,2 ,n ,1) {
		while (h < t && 2 * sum[q[h + 1]] - sum[dp[q[h + 1]]] <= sum[i]) h ++ ;
		if (sum[i] >= 2 * sum[q[h]] - sum[dp[q[h]]]) dp[i] = q[h] ;
		while (h <= t && 2 * sum[i] - sum[dp[i]] <= 2 * sum[q[t]] - sum[dp[q[t]]]) t -- ;
		q[++ t] = i ;
	}
	int cur = n ; 
	while (cur) {
		ans += (i128) (sum[cur] - sum[dp[cur]]) * (sum[cur] - sum[dp[cur]]) ;
		cur = dp[cur] ;
	} 
	//f (i ,1 ,n ,1) std :: cout << dp[i] << ' ' ; puts ("") ;
	print (ans) ;
	return 0 ;
}
```
