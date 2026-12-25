很不错的题目。

## Solution

首先考虑满足条件的 $p'$ 的性质。

- $\sum p_i=n$，因为操作过程中和不会改变。

- 对于两个连续的 $1$，设为 $p'_i$ 和 $p'_{i+1}$，满足 $\sum_{j\le i}p'_j=i$，因为两个连续的 $1$ 说明不会有数字跨过他们“移动”。

因此连续的 $1$ 把序列分成了几段，我们相当于对每一段分别操作，然后数字可以在段内移动。

- 对于每个大于 $2$ 的位置，其两边相邻的位置一定是 $0$。因为大于 $2$ 的位置一定被操作过，我们不能再通过操作使得其两边的数非 $0$。

根据上面的“段内移动”方式，保证上面这三个条件，一定可以构造出所有合法序列。

考虑 dp 往 $p'$ 中填数，设 $f_{i,j,k}$ 为填到 $i$，当前总和是 $j$ 的权值和。$k=0,1,2$ 分别表示当前这一位填 $0,1$ 和 $\ge 2$ 的数。根据上面的限制有：

$$f_{i,j,0}=f_{i-1,j,0}+f_{i-1,j,1}+f_{i-1,j,2}$$

$$f_{i,j,1}=(f_{i-1,j-1,0}+[i=j]f_{i-1,j-1,1}) \times a_i$$

$$f_{i,j,2}=\sum_{k=0}^{j-2}f_{i-1,k,0}\times a_i^{j-k}$$

第三个柿子直接做是 $O(n^3)$，发现每次 $j$ 增加 $1$ 时相当于前面所有项的 $a_i$ 指数加 $1$，再加一个 $f_{i-1,j-2,0}\times a_i^2$，所以用一个变量维护即可。优化到 $O(n^2)$。

空间上可以滚动数组优化。

## Code

```cpp
// Code By CommandSR (uid 844860)
#include <bits/stdc++.h>
#define int long long
#define db double
#define pb push_back
#define pii pair<int,int>
#define fi first
#define se second
#define sz(x) ((int)x.size())
#define F(i,a,b) for (int i=(a);i<=(b);++i)
#define D(i,a,b) for (int i=(a);i>=(b);--i)
#define FIO ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
using namespace std;
void ckmax(int &x,int y) {if(y>x)x=y;}
void ckmin(int &x,int y) {if(y<x)x=y;}
void rd(int &x) {x=0;bool f=0;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=1;ch=getchar();}while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();if(f)x=~x+1;}
void wr(int x) {if(x<0)putchar('-'),x=~x+1;if(x>9)wr(x/10);putchar(x%10+'0');}
const int mod = 1e9 + 7, N = 8005;
int n, a[N], f[2][N][3];
void sol() {
	cin >> n;
	F(i, 1, n) cin >> a[i];
	f[0][0][0] = 1;
	int u = 0;
	F(i, 1, n) {
		u ^= 1;
		memset(f[u], 0, sizeof f[u]);
		int sum = 0;
		F(j, 0, n) {
			f[u][j][0] = (f[u^1][j][1] + f[u^1][j][2] + f[u^1][j][0]) % mod;
			if (j) f[u][j][1] = (f[u^1][j-1][0] + f[u^1][j-1][1] * (i == j)) % mod * a[i] % mod;
			if (j >= 2) {
				sum = (sum * a[i] % mod + f[u^1][j-2][0]) % mod;
				f[u][j][2] = sum * a[i] % mod * a[i] % mod;
			}
		}
	}
	cout << (f[u][n][0] + f[u][n][1] + f[u][n][2]) % mod;
}
signed main() {
	FIO
	int T = 1; 
	F(_, 1, T) sol();
	return 0;
}
```
