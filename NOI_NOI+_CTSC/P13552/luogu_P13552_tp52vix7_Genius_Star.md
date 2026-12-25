一万年前做过这题，模拟赛场切了。

### 思路：

这个 $\oplus$ 是按位与何意味啊。

考虑一下最优解的形式，你发现如果先加再与一定不优，即 $(a + b) \oplus c \le c \le (a \oplus b) + c$。

于是问题可以转化为将序列划分为恰好 $k$ 个非空集合，每个集合取与后求和的最大值。

因为是二进制下按位或，所以肯定拆位考虑，从高到低依次处理，设当且在第 $i$ 位，设所有数中第 $i$ 位为 $1$ 的有 $cnt_i$ 个，分讨一下：

- $cnt_i \ge k$：显然把 $0$ 和 $1$ 放在一起的贡献是 $0$，于是一定是 $0$ 单独放不会带上 $1$；所以可以把所有 $0$ 合并在一起，其它的构成另外 $k - 1$ 个集合，会造成 $(k - 1)2^i$ 的贡献；注意特判不存在 $0$ 时，贡献是 $k 2^i$。

- 否则 $cnt_i < k$：那么把这一位为 $1$ 的单独拿出来作为一个集合一定不劣（因为 $a \oplus b \le \min(a, b)$），其它的 $0$ 构成另外的 $k - cnt_i$ 个集合。

这样贪心可以保证每个集合贪心的高位尽可能是 $1$，所以是对的；时间复杂度为 $O(n \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
const int N = 1e6 + 10, M = 30	;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '0')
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
// (a + b) & c <= (a & b) + c
ll ans;
int T, n, k;
int a[N];
inline void solve(){
	ans = 0;
	n = read(), k = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	if(k == 1){
		int all = a[1];
		for(int i = 2; i <= n; ++i)
		  all &= a[i];
		write(all);
		putchar('\n');
		return;
	}
	for(int x = M - 1; x >= 0; --x){
		int cnt = 0;
		for(int i = 1; i <= n; ++i)
		  cnt += (a[i] >> x) & 1;
//		cout << x << ' ' << cnt << '\n';
		if(cnt >= k){
			ans += (1ll << x) * (k - 1);
//			cout << ans << '\n';
			int nn = 0, all = -1;
			for(int i = 1; i <= n; ++i){
				if((a[i] >> x) & 1)
				  a[++nn] = a[i] ^ (1 << x);
				else{
					if(all == -1)
					  all = a[i];
					else
					  all &= a[i];
				}
			}
			if(all != -1)
			  a[++nn] = all;
			else
			  ans += (1ll << x);
			n = nn;
		}
		else{
			int nn = 0;
			for(int i = 1; i <= n; ++i){
				if((a[i] >> x) & 1){
					ans += a[i];
					--k;
				}
				else
				  a[++nn] = a[i];
			}
			n = nn;
		}
	}
	write(ans);
	putchar('\n');
}
int main(){
//	freopen("miao_sample6.in", "r", stdin);
//	freopen("miao_sample6.ans", "w", stdout);
	// freopen("miao.in", "r", stdin);
	// freopen("miao.out", "w", stdout);
	T = read();
	while(T--)
	  solve();
	return 0;
}
``
