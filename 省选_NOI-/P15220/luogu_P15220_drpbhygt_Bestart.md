屎题，必须写篇题解纪念一下。

---

首先考虑 [P10975 Mondriaan's Dream / 蒙德里安的梦想](https://www.luogu.com.cn/problem/P10975) 的做法。

上题题意为求 $1\times2$ 的矩形铺满 $n\times m$ 的方案数。

我们记 $f_{i,S}$ 表示第 $i$ 列状态为 $S$ 的方案数。

这里状态 $S$ 含义如下：

1. 若 $S$ 的第 $i$ 位为 $1$，则该位是横放的 $1\times2$ 的**起点**。
2. 若 $S$ 的第 $i$ 位为 $0$，则该位为竖放的 $2\times1$ 的任意位置。

考虑转移，枚举前一位的状态 $T$，则必须满足 $S\operatorname{and}T = 0$ 且 $S\operatorname{or}T$ 连续 $0$ 的个数为偶数。实际上就是满足横放不交，竖放能放下。

记 $\text{check}(S)$ 表示状态 $S$ 是否满足连续 $0$ 的个数为偶数。则初始化第一列的值为 $\text{check}(S)$，最终答案为 $f_{m,0}$。

---

考虑迁移到本题。发现多了一个 $1\times1$ 的正方形，于是将上面的 $\text{check}$ 函数更换成一个计数函数即可。

发现 $m\leq10^{18}$。于是还需要矩阵快速幂优化，这里转移矩阵不好手写，需要在程序里面仿照状压转移的过程得到转移矩阵。

先贴一份暴力代码：

```cpp
uint n , m , dp[11][1<<11] , Fib[9] , cnt[1<<11] ;  // Fib 是斐波那契数列，也是 m=1 时的价值，0 的连续段的价值即为 Fib_n

inline uint calc (uint x)  // 计算状态 s 的贡献
{
	uint tot = 0 , res = 1 ;
	for(uint i = 0 ; i < n ; ++ i) 
	{
		if(x >> i & 1)  res = 1ull*res*Fib[tot]%mod , tot = 0 ;
		else  ++ tot ;
	}
	res = 1ull*res*Fib[tot]%mod , tot = 0 ;
	return res ;
}


inline bool solve()
{
	
	cin >> n >> m ;
	
	for(uint S = 0 ; S>>n^1 ; ++ S)  dp[0][S] = cnt[S] = calc(S) ;  // 初始化
	for(uint c = 1 ; c < m ; ++ c) 
		for(uint S = 0 ; S>>n^1 ; ++ S) 
			for(uint T = 0 ; T>>n^1 ; ++ T) 
				if((S&T)==0)  dp[c][S] = (dp[c][S]+1ull*dp[c-1][T]*cnt[S|T]%mod)%mod ;  // 转移
	cout << dp[m-1][0] << '\n' ;
	
	return 0 ;
}
```

然后观察转移，并写出转移矩阵：

```cpp
Matrix A ;  // 封装矩阵乘法
A .n = A .m = 1<<n ;
for(uint S = 0 ; S>>n^1 ; ++ S) 
  for(uint T = 0 ; T>>n^1 ; ++ T) 
    if((S&T)==0)  A[S][T] = cnt[S|T] ;  // 仿照上面暴力的转移
```

有一个常数优化，发现转移矩阵的第一列和初始列向量相同，所以直接取 `qpow(A,m)` 的第 $0$ 行第 $0$ 列即可。

比较诡异的是时间复杂度为 $O(\left(2^N\right)^3\times\log M)$ 带进去算一下大概是 $2^{30}$ 居然能在 5s 内跑过。

如果 `#define int long long` 的话貌似会快一点，大概是因为同类型运算会比较快吧。

:::success[代码]

```cpp
/*

Start Code At 2026/7/24 16:53:47 .

Code by Bestart (luogu uid : 1062290) .

*/

#include <bits/stdc++.h>
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf , 1 , fread_cnt , stdin) , p1 == p2) ? EOF : *p1 ++)

using namespace std ;

using db    = double ;
using i128  = __int128 ;
using ll    = long long ;
using ldb   = long double ;
using uint  = unsigned int ;
using ui128 = unsigned __int128 ;
using ull   = unsigned long long ;

#define inline
//#define int long long

mt19937 rnd( chrono :: system_clock :: now() .time_since_epoch() .count() ) ;

const uint fread_cnt = 1 << 20 | 10 ;
const uint mod = 1e9 ;
const uint MN = 1e6 + 10 ;
const int inf = 1e9 + 7 ;
//const ll inf = 1e18 ;

char buf[fread_cnt] , *p1 = buf , *p2 = buf ;

template <typename T = int>
inline T read()
{
	bool f = 0 ;  T x = 0 ;  char ch = gc() ;
	
	while(ch < '0' || ch > '9')  f ^= ch == '-' , ch = gc() ;
	while(ch >= '0' && ch <= '9')  x = (x << 3) + (x << 1) + (ch ^ 48) , ch = gc() ;
	
	return f ? -x : x ;
}


ull m ;
uint n , Fib[9] , cnt[1<<8] ;

inline uint calc (uint x) 
{
	uint res = 1 , tot = 0 ;
	for(uint i = 0 ; i < n ; ++ i) 
	{
		if(x >> i & 1)  res = 1ull*res*Fib[tot]%mod , tot = 0 ;
		else  ++ tot ;
	}
	res = 1ull*res*Fib[tot]%mod , tot = 0 ;
	return res ;
}

struct Matrix {
	uint A[1<<8][1<<8] ;
	uint* operator[] (uint x) { return A[x] ; }
	
	friend Matrix operator * (Matrix &A , Matrix &B) 
	{
		Matrix C ;
		for(uint i = 0 ; i>>n^1 ; ++ i) 
			for(uint j = 0 ; j>>n^1 ; ++ j)
				C[i][j] = 0 ;
		for(uint i = 0 ; i>>n^1 ; ++ i) 
			for(uint k = 0 ; k>>n^1 ; ++ k)  // 先枚举转移点会快很多（不明原因）
				for(uint j = 0 ; j>>n^1 ; ++ j) 
					C[i][j] = (C[i][j]+1ull*A[i][k]*B[k][j]%mod)%mod ;
		return C ;
	}
} ;  // 仅仅封装了矩阵乘法，删去了多余部分以减少常数


inline bool solve()
{
	
	cin >> n >> m ;
	
	for(uint S = 0 ; S>>n^1 ; ++ S)  cnt[S] = calc(S) ;
	Matrix A ;
	for(uint S = 0 ; S>>n^1 ; ++ S)  for(uint T = 0 ; T>>n^1 ; ++ T)  if((S&T)==0)  A[S][T] = cnt[S|T] ;
	ull b = m ;
	Matrix C ;
	for(uint i = 0 ; i>>n^1 ; ++ i)  for(uint j = 0 ; j>>n^1 ; ++ j)  C[i][j] = i==j ;
	while(b) 
	{
		if(b & 1)  C = C*A ;
		A = A*A , b >>= 1 ;
	}
	cout << C[0][0] << '\n' ;
	
	return 0 ;
}

signed main()
{
//	freopen("shield.in" , "r" , stdin) ;
//	freopen("shield.out" , "w" , stdout) ;
	
	cin.tie(0) -> sync_with_stdio(0) ;
	
//	system("fc .out .ans") ;
	
	Fib[0] = 1 , Fib[1] = 1 ;
	for(uint i = 2 ; i <= 8 ; ++ i)  Fib[i] = (Fib[i-1]+Fib[i-2]) % mod ;
	
//	int t = 1 ;   cin >> t ;   while(t --)  solve() ;
	
//	while(!solve()) ;
	
	solve() ;
	
	return 0 ;
}
```

:::

:::info[压行版]

以后都会出一个压行的代码让人发现代码量小而减少抵触心理。

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std ;
const int mod = 1e9 ;
long long m ;  int n , Fib[9] , cnt[1<<8] ;
inline int calc (int x) {
	int res = 1 , tot = 0 ;
	for(int i = 0 ; i < n ; ++ i)  res = x>>i&1?1ll*res*Fib[tot]%mod : res , tot = x>>i&1?0:tot+1 ;
	return 1ll*res*Fib[tot]%mod ;
}
struct Matrix {
	int A[1<<8][1<<8] ;
	int* operator[] (int x) { return A[x] ; }
	friend Matrix operator * (Matrix &A , Matrix &B) {
		Matrix C ;  for(int i = 0 ; i>>n^1 ; ++ i)  for(int j = 0 ; j>>n^1 ; ++ j)  C[i][j] = 0 ;
		for(int i = 0 ; i>>n^1 ; ++ i)  for(int k = 0 ; k>>n^1 ; ++ k)  for(int j = 0 ; j>>n^1 ; ++ j)  C[i][j] = (C[i][j]+1ll*A[i][k]*B[k][j]%mod)%mod ;
		return C ;
	}
} ;
signed main() {
	cin.tie(0) -> sync_with_stdio(0) ;
	Fib[0] = 1 , Fib[1] = 1 ;  for(int i = 2 ; i <= 8 ; ++ i)  Fib[i] = (Fib[i-1]+Fib[i-2]) % mod ;
	cin >> n >> m ;  for(int S = 0 ; S>>n^1 ; ++ S)  cnt[S] = calc(S) ;
	Matrix A ;  for(int S = 0 ; S>>n^1 ; ++ S)  for(int T = 0 ; T>>n^1 ; ++ T)  if((S&T)==0)  A[S][T] = cnt[S|T] ;
	Matrix C ;  for(int i = 0 ; i>>n^1 ; ++ i)  for(int j = 0 ; j>>n^1 ; ++ j)  C[i][j] = i==j ;
	while(m)  C = m&1?C*A:C , A = A*A , m >>= 1 ;
	return cout << C[0][0] << '\n' , 0 ;
}
```

:::
