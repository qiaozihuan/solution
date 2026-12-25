很容易注意到第一问是一个经典的选点覆盖问题，可以贪心的按 $r$ 排序做掉。

但问题就是第二问怎么求。可以先去重，保证对与每个 $i$ 满足 $l_{i-1}\lt l_{i}\land r_{i-1}\lt r_{i}$。

场上有很多人写出了 $\mathcal{O}\left(n\log n\right)$ 的线段树做法，但很难调，这里介绍另外一种做法。

首先记第一问答案为 $f$，$e_{i}$ 表示覆盖 $\left[i+1,n\right]$ 的区间的最小点数。容易设出 $dp_{i}$ 表示已经覆盖了前 $i$ 个区间且未覆盖之后区间的方案数，考虑如何转移，发现从 $dp_{j}$ 转移限制其实就是 $l_{i}\lt r_{j+1}\land e_{j}=e_{i}+1$。

现在只剩下转移系数不知道了，根据当前 $dp$ 数组的定义，假设选的点为 $x$ 则要满足 $l_{i}\leq x\lt l_{i+1}$，又因为要能覆盖掉 $\left[i+1,j\right]$，所以 $x\lt r_{j+1}$，总结一下式子：

$$dp_{i}=\sum_{j=0}^{i-1}\left[e_{j}=e_{i}+1\right]\left[\min\left(l_{i+1},r_{j+1}\right)-l_{i}\right]dp_{j}$$

我们便得出了~~简单的~~ $\mathcal{O}\left(n^2\right)$ 的做法，考虑优化。

发现瓶颈在于两个地方：

- $e_{i}$ 的预处理是平方的，但我们发现，将第一问的贪心按 $l$ 从大到小排序，用类似的贪心做，设中间选点时遍历到的区间为 $p$ 则 $e_{\left[p_{i},p_{i+1}\right)}$ 均为 $f-i$，此时便 $\mathcal{O}\left(n\log n\right)$ 做掉了
- $dp_{i}$ 是平方的，由于 $e_{i}$ 的限制，所以转移的位置是一个区间。将第二个括号拆开，其中 $dp_{j}\cdot l_{i}$ 可以前缀和，$dp_{j}\cdot\min\left(l_{i+1},r_{j+1}\right)$ 可以分情况讨论，两种情况均能前缀和，这里就是 $\mathcal{O}\left(n\right)$ 的。

这种方法常数十分小，不用高级的线段树，只需要前缀和加贪心即可。

```cpp
#include <bits/stdc++.h>
#define int long long
namespace Fastio {
	const int L = 1 << 20;
	inline char gc() {
	    static char buf[L], *l = buf, *r = buf;
	    if (l == r)
	        r = (l = buf) + fread(buf, 1, L, stdin);
	    return (l == r) ? EOF : *l++;
	}
	char obuf[L], *p = obuf;
	inline void pc(char c) {
	    if (p == obuf + L)
	        fwrite(obuf, 1, L, stdout), p = obuf;
	    *p++ = c;
	}
	inline void flush() { fwrite(obuf, 1, p - obuf, stdout); }
	struct Reader {
	    template <typename T>
	    inline Reader& operator>>(T& x) {
	        x = 0;
	        short f = 1;
	        char c = gc();
	        while (!isdigit(c)) {
	            if (c == '-')
	                f = -1;
	            c = gc();
	        }
	        while (isdigit(c)) x = 10 * x + (c - '0'), c = gc();
	        x *= f;
	        return *this;
	    }
	    Reader() {}
	} cin;
	struct Writer {
	    template <typename T>
	    inline Writer& operator<<(T x) {
	        if (x < 0)
	            pc('-'), x = -x;
	        static short tp = 0, s[40];
	        do
	            s[++tp] = x % 10, x /= 10;
	        while (x);
	        while (tp) pc(s[tp--] + '0');
	        return *this;
	    }
	    inline Writer& operator<<(const char* s) {
	        int i = 0;
	        while (s[i]) pc(s[i++]);
	        return *this;
	    }
	    inline Writer& operator<<(char c) {
	        pc(c);
	        return *this;
	    }
	    Writer() {}
	    ~Writer() { flush(); }
	} cout;
}

#define cin Fastio::cin
#define cout Fastio::cout
const long long p = 1e9 + 7;
using namespace std;
int t, m, n, ava, cnt, last, dp[1000005], e[1000005], ps[1000005], s1[1000005], s2[1000005];
struct node{
	int l, r;
} a[1000005];

bool inc(node a, node b){
	if(a.r != b.r) return a.r < b.r;
	return a.l > b.l;
}

signed main(){
	freopen("detect.in", "r", stdin);
	freopen("detect.out", "w", stdout);
	cin >> t;
	while(t--){
		cin >> m >> n;
		ava = cnt = last = 0;
		for( int i = 1; i <= n; i++ ) cin >> a[i].l >> a[i].r;
		sort(a + 1, a + n + 1, inc);
		for( int i = 1; i <= n; i++ ){
			if(a[i].r > a[ava].r && a[i].l > a[ava].l) a[++ava] = a[i];
		}
		n = ava;
		last = m;
		for( int i = n; i >= 1; i-- ){
			if(a[i].r <= last){
				last = a[i].l;
				ps[++cnt] = i;
			}
		}
		e[n] = 0;
		ps[cnt + 1] = 0;
		for( int i = 1; i <= cnt; i++ ){
			for( int j = ps[i] - 1; j >= ps[i + 1]; j-- ){
				e[j] = i;
			}
		}
		memset(ps, 0x3f, sizeof(int) * (cnt + 1));
		for( int i = 0; i <= n; i++ ) ps[e[i]] = min(ps[e[i]], i);
		a[n + 1].l = m;
		dp[0] = s1[0] = 1;
		s2[0] = a[1].r;
		int now = 0, form = 0;
		for( int i = 1; i <= n; i++ ){
			now = max(now, ps[e[i] + 1]); 
			form = max(form, ps[e[i] + 1]);
			while(now < n && a[now + 1].r <= a[i + 1].l) now++;
			while(form <= n && a[form + 1].r <= a[i].l) form++;
			if(now < ps[e[i]]){
				dp[i] = ((((now ? s2[now - 1] : 0) - (form ? s2[form - 1] : 0)) - ((now ? s1[now - 1] : 0) - (form ? s1[form - 1] : 0)) * a[i].l % p) % p + p) % p;
				dp[i] = (dp[i] + (s1[ps[e[i]] - 1] - (now ? s1[now - 1] : 0)) * (a[i + 1].l - a[i].l) % p + p) % p;
			}
			else dp[i] = (((s2[ps[e[i]] - 1] - (form ? s2[form - 1] : 0)) - (s1[ps[e[i]] - 1] - (form ? s1[form - 1] : 0)) * a[i].l % p) % p + p) % p;
			s1[i] = (s1[i - 1] + dp[i]) % p;
			s2[i] = (s2[i - 1] + dp[i] * a[i + 1].r % p) % p;
		}
		cout << e[0] << ' ' << dp[n] << '\n';
	}
	return 0;
}
//令 dpi 表示最后一个覆盖到的区间是 i 的使得检测点最小的方案数
//如果 dpj->dpi 则要求 覆盖 a[j+1---n] 的最小点数 = 覆盖 a[i+1---n] 的最小点数 + 1 
```
