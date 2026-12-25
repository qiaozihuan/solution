模拟赛差一点场切。

先考虑弱化版。如果不是一个环，而是一个链怎么办。

设 $dp_{i,0}$ 表示前 $i$ 个位置，当前位置所在段需要在后面一个位置接到中心点上的方案数，$dp_{i,1}$ 表示前 $i$ 个位置，当前位置可以通过前面一个点接到中心点上的方案数。

定义一个点，如果与中心点连边，则为“特殊点”，否则为“平凡点”。

考虑两种点的转移：

- 平凡点

考虑 $i$ 和 $i-1$ 之间这条边连还是断：

- 断开：

$$dp_{i,0} \leftarrow dp_{i-1,1}$$

- 连接：

$$dp_{i,0} \leftarrow dp_{i-1,0}$$

$$dp_{i,1} \leftarrow dp_{i-1,1}$$

总方程就是：

$$dp_{i,0} = dp_{i-1,0} + dp_{i-1,1}$$

$$dp_{i,1} = dp_{i-1,1}$$

- 特殊点

设 $p$ 表示 $i-1$ 到 $i$ 之间这条边，$q$ 表示 $i$ 到 $0$ 这条边，分类讨论：

- $p$ 连 $q$ 连：

$$dp_{i,1} \leftarrow dp_{i-1,0}$$

- $p$ 连 $q$ 断：

$$dp_{i,1} \leftarrow dp_{i-1,1}$$

$$dp_{i,0} \leftarrow dp_{i-1,0}$$

- $p$ 断 $q$ 连：

$$dp_{i,1} \leftarrow dp_{i-1,1}$$

- $p$ 断 $q$ 断：

$$dp_{i,0} \leftarrow dp_{i-1,1}$$

总方程：

$$dp_{i,1} = dp_{i - 1,0}+2dp_{i-1,1}$$

$$dp_{i,0} = dp_{i-1,0} + dp_{i-1,1}$$

然后显然这个是有周期的对吧，按照周期做一下。设上一个周期结束时为 $f_0,f_1$，那么这个周期后，就应该是 $f_0+pf_1,f_0+(p+1)f_1$。

考虑矩阵快速幂优化。

转移矩阵：

$$
\begin{pmatrix}
1 & 1 \\
p & p+1
\end{pmatrix}
$$

好的，接下来考虑环怎么做。

此时相当于多出来 $n \rightarrow 1$ 的一条边，同样分类讨论：

- 不用这条边，就是链的情况。
- 用这条边，说明要么结尾有一段，还需要在后面一个节点连想中心点，方案数就是从 $1$ 到 $n$ 做 dp 然后 $dp_{n,0}$，然后要减去所有节点都不连向中间点的情况，或者头部有一段，同理，就是从 $n$ 到 $1$ dp 然后 $dp_{1,0}$，同理减一。

## AC Code

$tp=1$ 是链的情况，$tp=2$ 是本题的正解。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std ;
const int MAXN = 1e6 + 7 ;
const int MOD = 1e9 + 7 ;
int dp[MAXN] ;
int sum[MAXN] ;

void add(int& u , int v) {
	u += v ;
	if (u >= MOD)	u -= MOD ;
}

struct Matrix {
	int n , m ;
	int a[4][4] ;
	void InitZero(int N , int M) {
		n = N , m = M ;
		memset(a , 0 , sizeof(a)) ;
		return ;
	}
	
	void Init(int N , int M) {
		InitZero(N , M) ;
		for (int i = 1 ; i <= min(N , M) ; i ++) {
			a[i][i] = 1 ;
		}
	}
	
	Matrix operator * (const Matrix& l) const {
		Matrix ans ;
		ans.InitZero(n , l.m) ;
		
		for (int i = 1 ; i <= n ; i ++) {
			for (int j = 1 ; j <= m ; j ++) {
				for (int k = 1 ; k <= l.m ; k ++) {
					add(ans.a[i][k] , a[i][j] * l.a[j][k] % MOD) ;
				}
			}
		}
		
		return ans ;
	}
};

Matrix ksm(Matrix i , int j) {
	Matrix ans ;
	ans.Init(i.n , i.m) ;
	
	while (j) {
		if (j & 1) {
			ans = ans * i ;
		}
		i = i * i ;
		j >>= 1 ;
	}
	
	return ans ;
}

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

signed main() {
//	freopen("spt.in" , "r" , stdin) ;
//	freopen("spt.out" , "w" , stdout) ;
	
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
//	int t , tp ;
//	cin >> t >> tp ;
//	
//	while (t--) {
		int tp = 2 ; 
		int n , p ;
		cin >> n >> p ;
		n ++ ;
		
		if (n <= 2) {
			cout << 1 << "\n" ;
			return 0 ;
		}
		
		Matrix g ;
		g.InitZero(2 , 2) ;
		g.a[1][1] = 1 ;
		g.a[1][2] = 1 ;
		g.a[2][1] = p % MOD ;
		g.a[2][2] = (p + 1) % MOD ;
		
		if (tp == 1) {
			Matrix ans = ksm(g , (n - 2) / p) ;
			int val = (ans.a[1][2] + ans.a[2][2]) % MOD ;
			cout << val << "\n" ;
			
//			for (int i = 1 ; i <= n - 2 ; i ++) {
//				if (i % p == 0) {
//					dp[i][1] = dp[i - 1][0] + 2 * dp[i - 1][1] ;
//					dp[i][1] %= MOD ;
//					dp[i][0] = dp[i - 1][0] + dp[i - 1][1] ;
//					dp[i][0] %= MOD ;
//				}
//				else {
//					dp[i][0] = dp[i - 1][0] + dp[i - 1][1] ;
//					dp[i][0] %= MOD ;
//					dp[i][1] = dp[i - 1][1] ;
//				}
//			}
//			
//			cout << dp[n - 2][1] << "\n" ;
		}
		else {
			Matrix ans = ksm(g , (n - 2) / p) ;
			
			int lst = (n - 2) / p * p ;
			int dis = (n - 2) - lst ;
			
			Matrix res ;
			res.Init(1 , 2) ;
			res.a[1][1] = 1 , res.a[1][2] = 1 ;
			
			res = res * ans ;
			add(res.a[1][1] , res.a[1][2] * dis % MOD) ;
			
			int val = res.a[1][2] ;
			
			add(val , res.a[1][1] - 1) ;
			
			res.Init(1 , 2) ;
			res.a[1][1] = 1 ;
			res.a[1][2] = 1 ;
			res = res * ans ;
			
			add(val , res.a[1][1] - 1) ;
			
			cout << val << '\n' ; 
		}
//	}
	
	return 0 ;
}
```
