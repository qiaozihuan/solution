没有想到。感觉非常奇妙。

首先，显然在一个前缀中选择的景区构成一段类似于“前缀”的东西，这个前缀中至多有一个位置没有被选择。

在深挖一下这个性质，考虑什么情况会有一个位置没被选择。假设我们现在有一个已经被完全选择的前缀 $[1,i]$，然后你想要下一个位置 $i+1$ 不被选择，你就需要接下来连续选择 $c=i+1$ 的填在排列的末尾。

然后考虑对着这个东西进行 dp。你思考这个东西就相当于是**若干段这样的情况拼起来**，也就是填完 $[1,i]$，然后一连串的 $c=i+1$，再然后一个位置 $c \ne i+1$，不妨称这样的为“一个连续段”，$c \ne i+1$ 的位置称为“封口”。而我们实际上关心的就是现在 $c=p$ 的同学还有多少个。

你发现“有多少个”实际上是难以转移的，感觉可以设计为 $dp_{i,j}$ 表示填完 $[1,i]$，大于 $i$ 的用了 $j$ 个的方案数。这个应该是可以做的，但是最优也就是 $O(n^3)$，难以再优化了。

考虑这个瓶颈在什么地方。你发现这个之所以这么慢，是因为你要枚举两个东西：连续 $c=i+1$ 的长度、往前面填的贡献。

考虑整掉一个东西。你发现这个东西貌似可以正难则反，就是说考虑**直接不管往前面填这一步**，而是把这些位置留成空位，设有 $p$ 个空位，最后再乘一个 $p!$。

但是这样显然是错误的。因为你有可能封口的位置权值仍然 $c = i +1$。那你把这种情况减掉即可。

## AC Code

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std ;
const int MAXN = 5e3 + 7 ;
const int MOD = 998244353 ;
int dp[MAXN][MAXN] ;
int c[MAXN] , a[MAXN] , b[MAXN] ;
int sum[MAXN] ;

int val[MAXN] ;
int inv[MAXN] ;

int ksm(int i , int j) {
	int ans = 1 ;
	while (j) {
		if (j & 1) {
			ans = ans * i % MOD ;
		}
		i = i * i % MOD ;
		j >>= 1 ;
	}
	return ans ;
}

int C(int i , int j) {
	if (j < 0 or i < j)	return 0 ;
	return val[i] * inv[j] % MOD * inv[i - j] % MOD ; 
}

void add(int& u , int v) {
	u += v ;
	if (u >= MOD)	u -= MOD ;
}

void sub(int& u , int v) {
	u -= v ;
	if (u < 0)	u += MOD ;
}

int t[MAXN] ;
signed main() {
	freopen("travel.in" , "r" , stdin) ;
	freopen("travel.out" , "w" , stdout)

	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	int n ;
	cin >> n ;
	
	val[0] = 1 ;
	for (int i = 1 ; i <= n ; i ++) {
		val[i] = val[i - 1] * i % MOD ;
	}
	
	inv[n] = ksm(val[n] , MOD - 2) ;
	for (int i = n - 1 ; i >= 0 ; i --) {
		inv[i] = inv[i + 1] * (i + 1) % MOD ;
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		cin >> c[i] ;
		if (c[i] <= n)
			t[c[i]] ++ ;
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		cin >> a[i] ;
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		cin >> b[i] ;
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		sum[i] = sum[i - 1] + t[i] ;
	}
	
	dp[0][0] = 1 ;
	for (int i = 0 ; i <= n - 1 ; i ++) {
		for (int j = 0 ; j <= i ; j ++) {
			int w = 1 ;
			for (int k = 0 ; k <= min(t[i + 1] , n - i) ; k ++) {
				if (i + 1 + k == n + 1) {
					add(dp[n][j] , dp[i][j] * w % MOD) ;
					break ;
				}
				
				int all = w * ((a[i + k + 1] * (i + 1) + b[i + k + 1]) % MOD) % MOD ;
				add(dp[i + k + 1][j + 1] , dp[i][j] * all % MOD) ;
				sub(dp[i + k + 1][j] , dp[i][j] * all % MOD * (t[i + 1] - k) % MOD) ;
				
				w = w * (t[i + 1] - k) % MOD * ((a[i + k + 1] * (i + k + 2) + b[i + k + 1]) % MOD) % MOD ;
			}
			
		}
	}
	
	int ans = 0 ;
	for (int j = 0 ; j <= n ; j ++) {
		add(ans , dp[n][j] * val[j] % MOD) ;
	}
	
	cout << ans ;

	return 0 ;
}

```
