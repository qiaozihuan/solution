宝宝题，但是某模拟赛放到了 T4 导致我没开，怎么回事呢？

### 思路：

显然有解的必要条件是 $s$ 是 $t$ 的子串。

首先考虑区间 dp，设 $dp_{l, r}$ 表示由 $t[l, r]$ 切成 $t$ 的最小次数；初始找到 $s$ 在 $t$ 中的所有位置赋上初始值。

考虑转移，刷表去转移，即对于一个 $[l, r]$，我们可以往左右进行扩展，显然，考虑最终的操作序列，一定是在有解的情况下尽可能多扩展，因为多扩展一定不劣且不会造成影响。

所以我们只需要找到 $f_{l, r}, g_{l, r}$ 表示向左和向右的最远扩展距离，然后使用 bfs 对 $dp$ 进行转移即可。

容易发现：

$$f_{l, r} = \max(f_{l, r - 1}, \max\limits_{len} \left((t[r - len + 1, r] = t[l - len, l - 1]) \cdot len )\right))$$

即 $f_l$ 单调不降，于是可以一路跑指针更新；对于 $g$ 类似，过程中使用哈希快速判断相等。

总时间复杂度为 $O(N^2)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e3 + 10;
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
int n;
string s, t;
ull poww[N], p[N];
int f[N][N], g[N][N], dp[N][N];
inline ull get(int l, int r){
	return p[r] - poww[r - l + 1] * p[l - 1];
}
bool End;
int main(){
	cin >> s >> t;
	if(s == t){
		puts("0");
		return 0;
	}
	n = s.size();
	poww[0] = 1;
	for(int i = 1; i <= n; ++i){
		poww[i] = poww[i - 1] * base;
		p[i] = p[i - 1] * base + s[i - 1];
	}
	for(int l = 1; l <= n; ++l){
		int x = 1;
		for(int r = l; r <= n; ++r){
			while(x < l && r - x + 1 >= l && get(l - x, l - 1) == get(r - x + 1, r))
			  ++x;
			f[l][r] = x - 1;
		}
	}
	for(int r = 1; r <= n; ++r){
		int x = 1;
		for(int l = r; l >= 1; --l){
			while(r + x <= n && l + x - 1 <= r && get(r + 1, r + x) == get(l, l + x - 1))
			  ++x;
//			cerr << l << ' ' << r << ' ' << x << '\n';
			g[l][r] = x - 1;
		}
	}
	queue<pair<int, int>> q;
	int pos = s.find(t);
	if(pos == -1){
		puts("-1");
		return 0;
	}
	while(pos != -1){
		q.push({pos + 1, pos + t.size()});
		pos = s.find(t, pos + 1);
	}
	while(!q.empty()){
		int l = q.front().fi, r = q.front().se, w = dp[l][r];
//		cerr << l << ' ' << r << ' ' << w << '\n';
		q.pop();
		if(f[l][r]){
			if(!dp[l - f[l][r]][r]){
				dp[l - f[l][r]][r] = w + 1;
				q.push({l - f[l][r], r});
			}
		}
		if(g[l][r]){
			if(!dp[l][r + g[l][r]]){
				dp[l][r + g[l][r]] = w + 1;
				q.push({l, r + g[l][r]});
			}
		}
	}
	write(dp[1][n] ? dp[1][n] : -1);
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
