奶龙题。

### 思路：

考虑暴力怎么做，扫一遍，给 $cnt_{b_i}$ 增加 $a_i$，维护个众数。

对于询问来说，本质上是要我们 $O(1)$ 的求一个前缀众数，于是想到分块，先预处理出 $cnt_{i, j}$ 表示前 $i$ 个块中 $j$ 的出现次数，然后倒着按块扫一遍，即用 $cnt_{i - 1}$ 的信息再加上暴力跑，一次询问可能会多跑 $B$（块长） 的长度；于是时间复杂度最优是 $O((n + q) \sqrt n + \sum k)$。

考虑倍增分块，即倒着 $2^0, 2^1, 2^2, \cdots$ 这样分块，这样每次多跑的是 $\le k$ 的，修改单次是 $\log n$ 的，于是时间复杂度是 $O((n + q) \log n + \sum k)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 3e5 + 10, M = 20;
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
struct Node{
	int l, r;
	int mx;
}block[M];
int c, n, m, tot, op, x, y, base = 1;
int a[N], b[N], id[N], w[N], num[N], cnt[M][N];
bool End;
signed main(){
	c = read(), n = read(), m = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read(), b[i] = read();
	int now = n;
	while(now >= 1){
		++tot;
		block[tot].r = now;
		now -= base;
		block[tot].l = now + 1;
		base <<= 1;
	}
	block[tot].l = 1;
	reverse(block + 1, block + tot + 1);
	for(int i = 1; i <= tot; ++i){
		for(int j = 1; j <= n; ++j)
		  cnt[i][j] = cnt[i - 1][j];
		block[i].mx = block[i - 1].mx;
		for(int j = block[i].l; j <= block[i].r; ++j){
			id[j] = i;
			cnt[i][b[j]] += a[j];
			if(cnt[i][block[i].mx] < cnt[i][b[j]] || (cnt[i][block[i].mx] == cnt[i][b[j]] && b[j] > block[i].mx))
			  block[i].mx = b[j];
		}
	}
	while(m--){
		op = read(), x = read();
		if(op == 1){
			y = read();
			a[x] += y;
			for(int i = id[x]; i <= tot; ++i){
				cnt[i][b[x]] += y;
				if(cnt[i][block[i].mx] < cnt[i][b[x]] || (cnt[i][block[i].mx] == cnt[i][b[x]] && b[x] > block[i].mx))
				  block[i].mx = b[x];
			}
		}
		else{
			int sum = 0;
			for(int i = tot - 1; i >= 0; --i){
				int nowmx = block[i].mx;
				for(int j = block[i + 1].l; j <= block[i + 1].r; ++j){
					num[b[j]] += a[j];
					if(cnt[i][nowmx] + num[nowmx] < cnt[i][b[j]] + num[b[j]] || (cnt[i][nowmx] + num[nowmx] == cnt[i][b[j]] + num[b[j]] && b[j] > nowmx))
					  nowmx = b[j];
					w[j] = nowmx;
				}
				bool flag = 0;
				for(int j = block[i + 1].r; j >= block[i + 1].l; --j){
					sum ^= (w[j] * a[j]);
					if(sum == x){
						write(n - j + 1);
						putchar('\n');
						flag = 1;
						break;
					}
				}
				for(int j = block[i + 1].l; j <= block[i + 1].r; ++j)
				  num[b[j]] = 0;
				if(flag)
				  break;
			}
		}
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
