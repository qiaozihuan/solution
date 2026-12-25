## 前言：

坐地铁的时候突然发现了对角线匹配的更优解法，于是有了这篇题解。

## 分析：

实际上对角线匹配的部分是不能按照行列的匹配简单贪心的。因为每个对角线管辖的和它正交的对角线并不都是全集。

你观察一下这个对角线的匹配，我先固定主对角线 $u=r+c$，则管辖的还能用的副对角线一定是一个区间。并且貌似这个区间还是以最长副对角线为对称轴的。

由于我们的棋盘只有整点，故你考虑黑白染色这个棋盘。则黑色的主对角线只能管辖黑色的副对角线，白色的主对角线只能管辖白色的副对角线。且黑白两个颜色的管辖区间是以 $r-c=0$ 同心的对称区间，且这些区间按长度从小到大存在严格的包含关系。

那接下来就很简单了，分完黑白之后直接对于每个主对角线的管辖区间按长度排序，并从小到大枚举主对角线，在它管辖的区间里随便分配一个可用节点即可。由于怎么选对后面都没影响因此就是对的。

这样子可以将匈牙利算法的 $\mathcal{O}(n^3)$ 降到 $\mathcal{O}(n)$。

拐了 gemini 写代码将就着看看吧。（doge）

```cpp
# include <bits/stdc++.h>
using namespace std ;

constexpr int N = 105 ;
constexpr char CH[4] = { '.' , 'x' , '+' , 'o' } ; // bit0: x(车), bit1: +(象)

int T , n , m ;
bool row_used[N] , col_used[N] ;
bool diag1[2 * N] , diag2[2 * N] ; // diag1[r+c], diag2[r-c+n]

int ts[N][N] , init_mask[N][N] , cur_mask[N][N] , timer = 0 ;
vector < pair < int , int > > touched ;

inline void touch ( int r , int c ) {
	if ( ts[r][c] != timer ) {
		ts[r][c] = timer ;
		init_mask[r][c] = cur_mask[r][c] = 0 ;
		touched.push_back ( { r , c } ) ;
	}
}

void solve ( int tc ) {
	cin >> n >> m ;
	++ timer ;
	touched.clear () ;
	for ( int i = 1 ; i <= n ; ++ i ) row_used[i] = col_used[i] = false ;
	for ( int i = 1 ; i <= 2 * n ; ++ i ) diag1[i] = diag2[i] = false ;

	for ( int i = 1 ; i <= m ; ++ i ) {
		char ch ; int r , c ;
		cin >> ch >> r >> c ;
		touch ( r , c ) ;
		if ( ch == 'x' || ch == 'o' ) {
			init_mask[r][c] |= 1 , cur_mask[r][c] |= 1 ;
			row_used[r] = col_used[c] = true ;
		}
		if ( ch == '+' || ch == 'o' ) {
			init_mask[r][c] |= 2 , cur_mask[r][c] |= 2 ;
			diag1[r + c] = diag2[r - c + n] = true ;
		}
	}

	// 1. 车图层：双指针贪心 O(N)
	int c_ptr = 1 ;
	for ( int r = 1 ; r <= n ; ++ r ) {
		if ( row_used[r] ) continue ;
		while ( c_ptr <= n && col_used[c_ptr] ) ++ c_ptr ;
		touch ( r , c_ptr ) ;
		cur_mask[r][c_ptr] |= 1 ;
		row_used[r] = col_used[c_ptr] = true ;
	}

	// 2. 象图层：按奇偶拆分 + 同心嵌套区间贪心 O(N)
	auto solve_bishop = [&] ( int parity ) {
		vector < vector < int > > bucket ( n ) ;
		for ( int u = 2 ; u <= 2 * n ; ++ u ) {
			if ( ( u & 1 ) == parity && ! diag1[u] ) {
				int k = min ( u - 2 , 2 * n - u ) ;
				bucket[k].push_back ( u ) ;
			}
		}

		vector < int > avail ;
		int cur_k = parity ;
		for ( int k = parity ; k < n ; k += 2 ) {
			while ( cur_k <= k ) {
				if ( ! diag2[cur_k + n] ) avail.push_back ( cur_k ) ;
				if ( cur_k > 0 && ! diag2[-cur_k + n] ) avail.push_back ( -cur_k ) ;
				cur_k += 2 ;
			}
			for ( int u : bucket[k] ) {
				if ( ! avail.empty () ) {
					int v = avail.back () ;
					avail.pop_back () ;
					int r = ( u + v ) / 2 , c = ( u - v ) / 2 ;
					touch ( r , c ) ;
					cur_mask[r][c] |= 2 ;
				}
			}
		}
	} ;

	solve_bishop ( 0 ) ;
	solve_bishop ( 1 ) ;

	// 3. 合并图层并统计答案 O(N + M)
	int score = 0 ;
	vector < tuple < char , int , int > > ans ;
	for ( auto [r , c] : touched ) {
		int mk = cur_mask[r][c] ;
		score += ( mk & 1 ) + ( mk >> 1 ) ;
		if ( mk != init_mask[r][c] ) {
			ans.push_back ( { CH[mk] , r , c } ) ;
		}
	}

	cout << "Case #" << tc << ": " << score << " " << ans.size () << '\n' ;
	for ( auto [ch , r , c] : ans ) {
		cout << ch << " " << r << " " << c << '\n' ;
	}
}

signed main () {
	ios::sync_with_stdio ( false ) , cin.tie ( 0 ) ;
	cin >> T ;
	for ( int tc = 1 ; tc <= T ; ++ tc ) solve ( tc ) ;
	return 0 ;
}
```
