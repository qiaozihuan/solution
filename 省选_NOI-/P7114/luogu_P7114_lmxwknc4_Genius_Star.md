### 思路：

很好的题，给一个单 $\log$ 做法。

考虑枚举 $i$ 表示 $AB$ 是 $S$ 的前 $i$ 个字符。

我们需要找到最大的 $k$ 使得 $(AB)^k$ 是 $S$ 的前缀。

考虑哈希与倍增，设 $p_i$ 表示 $S$ 的前 $i$ 个字符组成的字符串的哈希值，$h_{j, i}$ 表示将 $S$ 的前 $i$ 个字符复制 $2^j$ 遍后的字符串的哈希值。

初始有 $h_{0, i} = p_i$，转移方程易得是：

$$\begin{aligned} h_{j, i} &= h_{j - 1, i} \times base^{i 2^{j - 1}} + h_{j - 1, i} \\ &= h_{j - 1, i} \times (base^{i2^{j - 1}} + 1)\end{aligned}$$

然后可以倍增二分法，从高位往低位贪心，若加上 $2^ji$ 后长度 $<n$ 且是 $S$ 的前缀的话就贪。

设 $Pre_i, Suf_i$ 表示 $S$ 的前 $i$ 位字符串和后 $i$ 位字符串。

当 $AB = Pre_i$ 时，$k$ 是最大满足 $(AB)^k$ 是前缀的数；则可能的 $C$ 只能是以下集合：

$$\{C | C = Suf_{ij + 1}(1 \le j \le k)\}$$

注意到题目还有 $F(A) \le F(C)$ 这个条件，看起来很不好做的样子。

设 $pre_i, suf_i$ 表示 $Pre_i, Suf_i$ 中出现奇数次的字符的数量，可以发现一个很强的性质：

- $suf_{i + 1} = suf_{(2m + 1)i + 1}$。

- $suf_{2i + 1} = suf_{2mi + 1}$。

证明显然：对于 $sum$ 表示每个字符的出现次数，同时减去/加上一个偶数，其奇偶性是不变的。

故考虑求出满足 $pre_j \le suf_{i + 1}, pre_j \le suf_{2i + 1}(j < i)$ 分别的数量为 $A, B$，在线可以主席树做，离线的话扫一遍，树状数组即可。

故贡献是 $s_1 \lfloor \frac{k + 1}{2} \rfloor + s_2 \lfloor \frac{k}{2} \rfloor$。

时间复杂度为 $O(N \log N)$。

这个 $\log$ 是倍增与树状数组的，常数特别小。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define Add(x, y) (x + y >= mod) ? (x + y - mod) : (x + y)
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define pii pair<ll, pair<ll, ll>>
#define iip pair<pair<ll, ll>, ll>
#define ppii pair<pair<ll, ll>, pair<ll, ll>>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define full(l, r, x) for(auto it = l; it != r; ++it) (*it) = x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i, l, r) for(register int i = l; i <= r; ++i)
#define _For(i, l, r) for(register int i = r; i >= l; --i)
using namespace std;
using namespace __gnu_pbds;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = (1 << 20) + 10, M = 21;
const ull base = 127;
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
ll ans;
int T, n;
int len[N], pre[N], suf[N], sum[26];
ull p[N], poww[N], h[M][N];
char s[N];
vector<pair<int, int>> Q[N];
inline void init(){
	poww[0] = 1;
	for(int i = 1; i < N; ++i)
	  poww[i] = poww[i - 1] * base;
}
inline void getinit(){
	for(int i = 1; i <= n; ++i)
	  p[i] = p[i - 1] * base + s[i];
}
namespace Tree{
	int a[N];
	inline void init(){
		for(int i = 1; i <= n + 1; ++i)
		  a[i] = 0;
	}
	inline void add(int x){
		++x;
		for(int i = x; i <= n; i += lowbit(i))
		  ++a[i];
	}
	inline int query(int x){
		++x;
		int ans = 0;
		for(int i = x; i; i -= lowbit(i))
		  ans += a[i];
		return ans;
	}
}
inline void solve(){
	ans = 0;
	scanf("%s", s + 1);
	n = strlen(s + 1);
	getinit();
	for(int i = 1; i <= n; ++i){
		int lim = 0;
		len[i] = 0;
		h[0][i] = p[i];
		for(int j = 1; i * (1 << j) < n; ++j){
			h[j][i] = h[j - 1][i] * poww[i * (1 << (j - 1))] + h[j - 1][i];
			lim = j;
		}
		ull now = 0;
		for(int j = lim; j >= 0; --j){
			ull nxt = now * poww[i * (1 << j)] + h[j][i];
			if(nxt == p[len[i] + (i * (1 << j))] && len[i] + (i * (1 << j)) < n){
				now = nxt;
				len[i] += i * (1 << j);
			}
		}
	}
	memset(sum, 0, sizeof(sum));
	for(int now = 0, i = 1; i <= n; ++i){
		if(sum[s[i] - 'a'] & 1)
		  --now;
		else
		  ++now;
		++sum[s[i] - 'a'];
		pre[i] = now;
	}
	memset(sum, 0, sizeof(sum));
	for(int now = 0, i = n; i >= 1; --i){
		if(sum[s[i] - 'a'] & 1)
		  --now;
		else
		  ++now;
		++sum[s[i] - 'a'];
		suf[i] = now;
	}
	Tree::init();
	for(int i = 2; i < n; ++i){
		Tree::add(pre[i - 1]);
		int t = len[i] / i;
		ans += 1ll * Tree::query(suf[i + 1]) * ((t + 1) >> 1) + 1ll * Tree::query(suf[i << 1 | 1]) * (t >> 1); 
//		cerr << ans << '\n';
	}
	write(ans);
	putchar('\n');
}
bool End;
int main(){
	init();
	T = read();
	while(T--)
	  solve();
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
