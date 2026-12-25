[**或许更好的阅读体验。**](https://www.cnblogs.com/rgw2010/p/18825266)

### 思路：

先考虑第一问。

显然题目中无界单词的定义是不存在 border。

故考虑动态规划，定义 $dp_i$ 表示考虑前 $i$ 个字符，没有 border 的方案数。

直接转移不好转移，考虑容斥，用总方案数减去存在 border 的方案数；所以考虑枚举最小 border 长度为 $j$，此时就是子问题了，因为是最小 border，所以这个最小 border 不存在 border。

但是此时我们有一个问题，即 $[1, j] \cap [i - j + 1, i] \ne \emptyset$ 怎么办？即前后缀有交；这是不可能的，因为最小 border 不会出现这种情况，否则会出现一个更小的 border。

故我们有状态转移：

$$f_i = 2^i - \sum_{j = 1}^{\lfloor \frac{i}{2} \rfloor} f_j \times 2^{i - 2j}$$

时间复杂度为 $O(N^2)$。

然后考虑第二问怎么做，这种字典序第 $k$ 小的问题一般做法是按位确定，这题也不例外。

考虑若已经填了前 $k$ 位，然后求出第 $k + 1$ 位填 `a` 的无界单词数量 $sum$，若 $sum < k$，说明第 $k + 1$ 位填 `b`，令 $k \gets k - sum$；否则第 $k + 1$ 位填 `a`。

现在问题是求确定了前 $k$ 位后无界单词的数量，一样类似没有限制的动态规划，不过乱填方案数由 $2^i$ 变为这段长度为 $i$ 的区间内没有填的数的数量的 $2$ 的次幂，且需要判一些细节，例如 $[1, j]$ 与 $[i - j + 1, i]$ 要相同，需要判断确定的位是否相同；过程中还需要跑一次 KMP。

时间复杂度为 $O(N^3)$。

[**link**](https://www.cnblogs.com/rgw2010/p/18825266)

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 105;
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
ll T, n, k;
ll poww[N], ans[N], f[N], p[N];
int s[N], nxt[N];
char S[N];
bool vis[N];
inline int get(int l, int r){
	return (r - l + 1) - (s[r] - s[l - 1]);
}
inline void init(){
	poww[0] = 1;
	for(int i = 1; i <= 64; ++i)
	  poww[i] = poww[i - 1] << 1ll;
	f[0] = 1;
	for(int i = 1; i <= 64; ++i){
		f[i] = poww[i];
		for(int j = 1; j <= (i >> 1); ++j)
		  f[i] -= f[j] * poww[i - (j << 1)];
	}
	for(int i = 0; i <= 64; ++i)
	  ans[i] = f[i];
}
inline void getnxt(int m){
	for(int i = 2; i <= m; ++i){
		int x = nxt[i - 1];
		while(x && S[x + 1] != S[i])
		  x = nxt[x];
		if(S[x + 1] == S[i])
		  nxt[i] = x + 1;
		else
		  nxt[i] = 0;
	}
	int x = nxt[m];
	while(x){
		vis[x] = 1;
		x = nxt[x];
	}
}
inline void solve(){
	n = read(), k = read();
	write(ans[n]);
	putchar('\n');
	for(int i = 1; i <= n; ++i){
		for(int j = 1; j <= n; ++j){
			s[j] = min(j, i);
			nxt[j] = vis[j] = 0;
		}
		S[i] = 'a';
		getnxt(i);
		f[0] = 1;
		for(int j = 1; j <= i; ++j)
		  f[j] = !nxt[j];
		for(int j = i + 1; j <= n; ++j){
			f[j] = poww[get(1, j)];
			for(int k = 1; k <= (j >> 1); ++k){
				if(j - k + 1 <= i){
					if(vis[i - j + k])
					  f[j] -= f[k] * poww[get(k + 1, j - k)];
				}
				else
				  f[j] -= f[k] * poww[get(k + 1, j - k)];
			}
		}
		if(f[n] < k){
			S[i] = 'b';
			k -= f[n];
		}
		putchar(S[i]);
	}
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
