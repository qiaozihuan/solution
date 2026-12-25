跟着部分分一个个打的，请放心食用。

## 测试点 $1$

显然后面四种方块用不上，输出 $1$ 即可，送分。

## 测试点 $3$

考虑 dp，我们可以将方块“匹配”划分成如下几类：

![分类讨论](https://cdn.luogu.com.cn/upload/image_hosting/9w6u22yk.png)

这些都是可以用的，由于一个“匹配”总是占据几列，我们在 dp 方程考虑按列进行，讨论最后一个“匹配”的选择：

$$dp_i = dp_{i - 1} + 4dp_{i - 2} + dp_{i - 3}$$

此时分数来到 $15pts$。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD = 1e9 + 7 ;
const int MAXN = 1e5 + 7 ;
int dp[MAXN] ;
int get_num(int n) {
	dp[0] = 1 ;
	dp[1] = 1 ;
	dp[2] = 5 ;
	for (int i = 3 ; i <= n ; i ++) {
		dp[i] = dp[i - 1] + dp[i - 2] * 4 + dp[i - 3] * 2 ;
		dp[i] %= MOD ;
	}
	return dp[n] ;
}

signed main()
{
//	freopen("","r",stdin);
//	freopen("","w",stdout);

	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	int n , m ;
	cin >> n >> m ;
	cout << get_num(n) ;
	
	return 0;
}
```

## 测试点 $4$

这个方程显然是可以用矩阵的，我们构造原矩阵：

$$
\left( \begin{array}{ccc}
dp_{i} & dp_{i - 1} & dp_{i - 2} & dp_{i - 3}
\end{array} \right)
$$

由转移方程可写出：

$$
\left( \begin{array}{ccc}
dp_{i} & dp_{i - 1} & dp_{i - 2} & dp_{i - 3}
\end{array} \right)

\left( \begin{array}{ccc}
1 & 1 & 0 & 0 \\
4 & 0 & 1 & 0 \\
2 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 \\
\end{array} \right)

=

\left( \begin{array}{ccc}
dp_{i + 1} & dp_{i} & dp_{i - 1} & dp_{i - 2}
\end{array} \right)
$$

（其实只需要把转移方程的系数从上到下抄到第一列，其他列看着来即可）

分数来到 $25pts$。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD = 1e9 + 7 ;
const int MAXN = 10 ;
struct Matrix {
	int n , m ;
	int a[MAXN][MAXN] ;
	void init(int sn , int sm) {
		n = sn , m = sm ;
		memset(a , 0 , sizeof(a)) ;
		for (int i = 1 ; i <= min(n , m) ; i ++) {
			a[i][i] = 1 ;
		}
		return ;
	}
	void init_zero(int sn , int sm) {
		n = sn , m = sm ;
		memset(a , 0 , sizeof(a)) ;
		return ;
	}
	Matrix operator * (const Matrix& o) {
		Matrix c ;
		c.init(n , o.m) ;
		memset(c.a , 0 , sizeof(c.a)) ; 
		for (int i = 1 ; i <= n ; i ++) {
			for (int j = 1 ; j <= m ; j ++) {
				for (int k = 1 ; k <= o.m ; k ++) {
					c.a[i][k] += a[i][j] * o.a[j][k] ;
					c.a[i][k] %= MOD ;
				}
			}
		}
		return c ;
	}
};

Matrix ksm(Matrix i , int j) {
	Matrix ans ;
	ans.init(4 , 4) ;
	while (j) {
		if (j & 1) {
			ans = ans * i ;
		}
		i = i * i ;
		j >>= 1 ;
	}
	return ans ;
}

int get_num(int n) {
	Matrix beg ;
	beg.init_zero(1 , 4) ;
	beg.a[1][1] = 1 ;
	
	Matrix p ;
	p.init_zero(4 , 4) ;
	int a[4][4] = {{1 , 1 , 0 , 0} ,
		   		   {4 , 0 , 1 , 0} ,
		   		   {2 , 0 , 0 , 1} , 
				   {0 , 0 , 0 , 0}} ;
	
	for (int i = 1 ; i <= 4 ; i ++) {
		for (int j = 1 ; j <= 4 ; j ++) {
			p.a[i][j] = a[i - 1][j - 1] ;
		}
	}
	
	beg = beg * ksm(p , n) ;
	return beg.a[1][1] ;
}

signed main()
{
//	freopen("","r",stdin);
//	freopen("","w",stdout);

	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	int n , m ;
	cin >> n >> m ;
	cout << get_num(n) ;
	
	return 0;
}
```

## 测试点 $5,6$

如果同一列两个地方都被填了，那这一列肯定对前后部分都没有影响，拆成前后两部分，分别用刚才的 dp 做即可。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD = 1e9 + 7 ;
const int MAXN = 10 ;
struct Matrix {
	int n , m ;
	int a[MAXN][MAXN] ;
	void init(int sn , int sm) {
		n = sn , m = sm ;
		memset(a , 0 , sizeof(a)) ;
		for (int i = 1 ; i <= min(n , m) ; i ++) {
			a[i][i] = 1 ;
		}
		return ;
	}
	void init_zero(int sn , int sm) {
		n = sn , m = sm ;
		memset(a , 0 , sizeof(a)) ;
		return ;
	}
	Matrix operator * (const Matrix& o) {
		Matrix c ;
		c.init(n , o.m) ;
		memset(c.a , 0 , sizeof(c.a)) ; 
		for (int i = 1 ; i <= n ; i ++) {
			for (int j = 1 ; j <= m ; j ++) {
				for (int k = 1 ; k <= o.m ; k ++) {
					c.a[i][k] += a[i][j] * o.a[j][k] ;
					c.a[i][k] %= MOD ;
				}
			}
		}
		return c ;
	}
};

Matrix ksm(Matrix i , int j) {
	Matrix ans ;
	ans.init(4 , 4) ;
	while (j) {
		if (j & 1) {
			ans = ans * i ;
		}
		i = i * i ;
		j >>= 1 ;
	}
	return ans ;
}

int get_num(int n) {
	Matrix beg ;
	beg.init_zero(1 , 4) ;
	beg.a[1][1] = 1 ;
	
	Matrix p ;
	p.init_zero(4 , 4) ;
	int a[4][4] = {{1 , 1 , 0 , 0} ,
		   		   {4 , 0 , 1 , 0} ,
		   		   {2 , 0 , 0 , 1} , 
				   {0 , 0 , 0 , 0}} ;
	
	for (int i = 1 ; i <= 4 ; i ++) {
		for (int j = 1 ; j <= 4 ; j ++) {
			p.a[i][j] = a[i - 1][j - 1] ;
		}
	}
	
	beg = beg * ksm(p , n) ;
	return beg.a[1][1] ;
}

signed main()
{
//	freopen("","r",stdin);
//	freopen("","w",stdout);

	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	int n , m ;
	cin >> n >> m ;
	if (m) {
		int x , y ;
		cin >> x >> y ;
		cout << get_num(y - 1) * get_num(n - y) % MOD ;
	}
	else	cout << get_num(n) ;
	
	return 0;
}
```

## 测试点 $2,7,9$

由于感觉没有什么性质，考虑暴力枚举 $7$ 种方案，每种方案判断一下是否可行，有没有被占即可，但是听起来很抽象，我们考虑再继续分类讨论。

![分类讨论2](https://cdn.luogu.com.cn/upload/image_hosting/9p75aw4g.png)

其中阴影表示被小熊猫占的，惊奇的发现只有这 $7 + 6 = 13$ 种贡献方法！枚举即可（赛时真就这么写的，难写但好懂）。

可以用一个数组存一下哪些地方被占了，比较好写？

分数来到 $70pts$。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD = 1e9 + 7 ;
const int MAXM = 2e4 + 7 ;
const int MAXN = 10 ;
const int MAXP = 1e5 + 7 ;
struct Matrix {
	int n , m ;
	int a[MAXN][MAXN] ;
	void init(int sn , int sm) {
		n = sn , m = sm ;
		memset(a , 0 , sizeof(a)) ;
		for (int i = 1 ; i <= min(n , m) ; i ++) {
			a[i][i] = 1 ;
		}
		return ;
	}
	void init_zero(int sn , int sm) {
		n = sn , m = sm ;
		memset(a , 0 , sizeof(a)) ;
		return ;
	}
	Matrix operator * (const Matrix& o) {
		Matrix c ;
		c.init(n , o.m) ;
		memset(c.a , 0 , sizeof(c.a)) ; 
		for (int i = 1 ; i <= n ; i ++) {
			for (int j = 1 ; j <= m ; j ++) {
				for (int k = 1 ; k <= o.m ; k ++) {
					c.a[i][k] += a[i][j] * o.a[j][k] ;
					c.a[i][k] %= MOD ;
				}
			}
		}
		return c ;
	}
};

Matrix ksm(Matrix i , int j) {
	Matrix ans ;
	ans.init(4 , 4) ;
	while (j) {
		if (j & 1) {
			ans = ans * i ;
		}
		i = i * i ;
		j >>= 1 ;
	}
	return ans ;
}

int get_num(int n) {
	Matrix beg ;
	beg.init_zero(1 , 4) ;
	beg.a[1][1] = 1 ;
	
	Matrix p ;
	p.init_zero(4 , 4) ;
	int a[4][4] = {{1 , 1 , 0 , 0} ,
		   		   {4 , 0 , 1 , 0} ,
		   		   {2 , 0 , 0 , 1} , 
				   {0 , 0 , 0 , 0}} ;
	
	for (int i = 1 ; i <= 4 ; i ++) {
		for (int j = 1 ; j <= 4 ; j ++) {
			p.a[i][j] = a[i - 1][j - 1] ;
		}
	}
	
	beg = beg * ksm(p , n) ;
	return beg.a[1][1] ;
}

struct Node {
	int x , y ;
} p[MAXM] ;
unordered_map<int , pair<bool , bool> > w ;
int dp[MAXP] ;
signed main()
{
//	freopen("","r",stdin);
//	freopen("","w",stdout);

	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	int n , m ;
	cin >> n >> m ;
	if (m <= 2) {
		if (m) {
			int x , y ;
			cin >> x >> y ;
			cout << get_num(y - 1) * get_num(n - y) % MOD ;
		}
		else	cout << get_num(n) ;
		return 0 ;
	}
	
	for (int i = 1 ; i <= m ; i ++) {
		cin >> p[i].x >> p[i].y ;
		if (p[i].x == 1) {
			w[p[i].y].first = 1 ;
		}
		else {
			w[p[i].y].second = 1 ;
		}
	}
	
	dp[0] = 1 ;
	w[0].first = 1 ;
	w[0].second = 1 ;
	for (int i = 1 ; i <= n ; i ++) {
		if (w[i].first == 0 and w[i].second == 0) {
			dp[i] += dp[i - 1] ;
			dp[i] %= MOD ;
			if (w[i - 1].first == 0 and w[i - 1].second == 0) {
				dp[i] += 4 * dp[i - 2] ;
				dp[i] %= MOD ;
				if (w[i - 2].first == 0 and w[i - 2].second == 0) {
					dp[i] += 2 * dp[i - 3] ;
					dp[i] %= MOD ;
				}
			}
			else if (w[i - 1].first == 1 and w[i - 1].second == 0) {
				dp[i] += dp[i - 2] ;
				dp[i] %= MOD ;
			}
			else if (w[i - 1].second == 1 and w[i - 1].first == 0) {
				dp[i] += dp[i - 2] ;
				dp[i] %= MOD ;
			}
		}
		
		if (w[i].first == 1 and w[i].second == 0) {
			dp[i] += dp[i - 1] ;
			dp[i] %= MOD ;
			if (w[i - 1].first == 0 and w[i - 1].second == 0) {
				dp[i] += dp[i - 2] ;
				dp[i] %= MOD ;
			}
		}
		
		if (w[i].first == 0 and w[i].second == 1) {
			dp[i] += dp[i - 1] ;
			dp[i] %= MOD ;
			if (w[i - 1].first == 0 and w[i - 1].second == 0) {
				dp[i] += dp[i - 2] ;
				dp[i] %= MOD ;
			}
		}
		if (w[i].first == 1 and w[i].second == 1) {
			dp[i] += dp[i - 1] ;
			dp[i] %= MOD ;
		}
		dp[i] %= MOD ;
	}
	dp[n] %= MOD ;
	cout << dp[n] ;
	
	return 0;
}
```

## 测试点 $8,10$

虽然 $n$ 很大，但是 $m$ 只有 $2 \times 10^4$，一个不算太大的数据，那么必然就会存在大片的空白区域，切转移相同，我们考虑用一开始的矩阵快速幂处理。

赛时我选择分类讨论空白区域的前一列的状态，你也可以选择多跑几列后再矩阵快速幂，完全去除占领块的影响。

### AC Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD = 1e9 + 7 ;
const int MAXM = 2e4 + 7 ;
const int MAXN = 10 ;
const int MAXP = 1e5 + 7 ;
struct Matrix {
	int n , m ;
	int a[MAXN][MAXN] ;
	void init(int sn , int sm) {
		n = sn , m = sm ;
		memset(a , 0 , sizeof(a)) ;
		for (int i = 1 ; i <= min(n , m) ; i ++) {
			a[i][i] = 1 ;
		}
		return ;
	}
	void init_zero(int sn , int sm) {
		n = sn , m = sm ;
		memset(a , 0 , sizeof(a)) ;
		return ;
	}
	Matrix operator * (const Matrix& o) {
		Matrix c ;
		c.init(n , o.m) ;
		memset(c.a , 0 , sizeof(c.a)) ; 
		for (int i = 1 ; i <= n ; i ++) {
			for (int j = 1 ; j <= m ; j ++) {
				for (int k = 1 ; k <= o.m ; k ++) {
					c.a[i][k] += a[i][j] * o.a[j][k] ;
					c.a[i][k] %= MOD ;
				}
			}
		}
		return c ;
	}
};

Matrix ksm(Matrix i , int j) {
	Matrix ans ;
	ans.init(4 , 4) ;
	while (j) {
		if (j & 1) {
			ans = ans * i ;
		}
		i = i * i ;
		j >>= 1 ;
	}
	return ans ;
}

int get_num(int n) {
	Matrix beg ;
	beg.init_zero(1 , 4) ;
	beg.a[1][1] = 1 ;
	
	Matrix p ;
	p.init_zero(4 , 4) ;
	int a[4][4] = {{1 , 1 , 0 , 0} ,
		   		   {4 , 0 , 1 , 0} ,
		   		   {2 , 0 , 0 , 1} , 
				   {0 , 0 , 0 , 0}} ;
	
	for (int i = 1 ; i <= 4 ; i ++) {
		for (int j = 1 ; j <= 4 ; j ++) {
			p.a[i][j] = a[i - 1][j - 1] ;
		}
	}
	
	beg = beg * ksm(p , n) ;
	return beg.a[1][1] ;
}

struct Node {
	int x , y ;
} p[MAXM] ;
unordered_map<int , pair<bool , bool> > w ;
unordered_map<int , int> dp ;
signed main()
{
//	freopen("","r",stdin);
//	freopen("","w",stdout);

	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	int n , m ;
	cin >> n >> m ;
//	if (m <= 2) {
//		if (m) {
//			int x , y ;
//			cin >> x >> y ;
//			cout << get_num(y - 1) * get_num(n - y) % MOD ;
//		}
//		else	cout << get_num(n) ;
//		return 0 ;
//	}
	
	for (int i = 1 ; i <= m ; i ++) {
		cin >> p[i].x >> p[i].y ;
		if (p[i].x == 1) {
			w[p[i].y].first = 1 ;
		}
		else {
			w[p[i].y].second = 1 ;
		}
	}
	
	sort (p + 1 , p + 1 + m , [](Node i , Node j) -> bool {
		return i.y < j.y ;
	}) ;
	
	dp[0] = 1 ;
	w[0].first = 1 ;
	w[0].second = 1 ;
	p[m + 1].x = 1 ;
	p[m + 1].y = n + 1 ;
	m ++ ;
	int now = 0 ;
	for (int i = 1 ; i <= n ; i ++) {
		while (p[now].y <= i and now <= m)	now ++ ; now -- ;
		if (p[now + 1].y - i >= 10 and i >= p[now].y + 3) {
			if (w[p[now].y].first == 1 and w[p[now].y].second == 1) {
				dp[p[now + 1].y - 4] = dp[p[now].y] * get_num(p[now + 1].y - 4 - p[now].y) % MOD ;
				dp[p[now + 1].y - 3] = dp[p[now].y] * get_num(p[now + 1].y - 3 - p[now].y) % MOD ;
				dp[p[now + 1].y - 2] = dp[p[now].y] * get_num(p[now + 1].y - 2 - p[now].y) % MOD ;
			}
			else {
				dp[p[now + 1].y - 4] = (dp[p[now].y] * get_num(p[now + 1].y - 4 - p[now].y) % MOD + dp[p[now].y - 1] * get_num(p[now + 1].y - 4 - p[now].y - 1)) % MOD ;
				dp[p[now + 1].y - 3] = (dp[p[now].y] * get_num(p[now + 1].y - 3 - p[now].y) % MOD + dp[p[now].y - 1] * get_num(p[now + 1].y - 3 - p[now].y - 1)) % MOD ;
				dp[p[now + 1].y - 2] = (dp[p[now].y] * get_num(p[now + 1].y - 2 - p[now].y) % MOD + dp[p[now].y - 1] * get_num(p[now + 1].y - 2 - p[now].y - 1)) % MOD ;
			}
			i = p[now + 1].y - 2 ;
			continue ;
		}
		
		if (w[i].first == 0 and w[i].second == 0) {
			dp[i] += dp[i - 1] ;
			dp[i] %= MOD ;
			if (w[i - 1].first == 0 and w[i - 1].second == 0) {
				dp[i] += 4 * dp[i - 2] ;
				dp[i] %= MOD ;
				if (w[i - 2].first == 0 and w[i - 2].second == 0) {
					dp[i] += 2 * dp[i - 3] ;
					dp[i] %= MOD ;
				}
			}
			else if (w[i - 1].first == 1 and w[i - 1].second == 0) {
				dp[i] += dp[i - 2] ;
				dp[i] %= MOD ;
			}
			else if (w[i - 1].second == 1 and w[i - 1].first == 0) {
				dp[i] += dp[i - 2] ;
				dp[i] %= MOD ;
			}
		}
		
		if (w[i].first == 1 and w[i].second == 0) {
			dp[i] += dp[i - 1] ;
			dp[i] %= MOD ;
			if (w[i - 1].first == 0 and w[i - 1].second == 0) {
				dp[i] += dp[i - 2] ;
				dp[i] %= MOD ;
			}
		}
		
		if (w[i].first == 0 and w[i].second == 1) {
			dp[i] += dp[i - 1] ;
			dp[i] %= MOD ;
			if (w[i - 1].first == 0 and w[i - 1].second == 0) {
				dp[i] += dp[i - 2] ;
				dp[i] %= MOD ;
			}
		}
		if (w[i].first == 1 and w[i].second == 1) {
			dp[i] += dp[i - 1] ;
			dp[i] %= MOD ;
		}
		dp[i] %= MOD ;
	}
	dp[n] %= MOD ;
	cout << dp[n] ;
	
	return 0;
}
```

本篇题解重在思路，代码部分可以多多简化，这里就不写了。
