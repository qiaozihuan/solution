第一步转化还是挺好的，后面就比较板了。

考虑确定 $b$ 的充要条件。

我们不妨用 $u \rightarrow v$ 这样一条边来描述我们进行了询问区间 $[v+1,u]$。

首先，如果存在边 $u \rightarrow v$ 和 $v \rightarrow w$，我们显然可以知道区间 $[w+1,u]$ 的和。同理，若存在 $u \rightarrow v$ 和 $w \rightarrow v$，我们也可以知道。

那确定数组 $b$ 就可以转化为对于任意的 $u$，都有一条从 $u$ 到 $u-1$ 的路径。

显然所有位置构成了一个连通块，然后如果形成了环，我们显然可以任意删掉环上一条边，使得性质仍然成立。因此，我们实际上求的就是这个图上的一个最小生成树。

此时可以做到 $O(qn^2)$。

考虑对这个过程进行优化。不妨考虑 Prim 的过程。我们先把 $0$ 号点放进已选集合中，然后显然由于 $\gcd$ 的单调性，下一个放进来的必然是 $n$ 号点，然后是其他。

你发现一个非常强的性质，其他点要么连向 $0$ 号点，要么连向 $n$ 号点。证明显然。

因此，设 $L_i = \gcd_{j=1}^i a_j,R_i=\gcd_{j=i+1}^n a_j$，答案就是 $\sum_{i=1}^n \min(L_i,R_i)$。

考虑怎么快速维护这个事情。注意到 $L$ 只会有 $\log$ 个不同的颜色段。直接线段树二分一个颜色段右端点，暴力跳颜色段，线段树维护最终的那个 $\min$ 即可。

时间复杂度 $O(q \log^3 n)$，精细实现一下线段树二分可以做到 $O(q \log^2 n)$。

## AC Code

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std ;
const int MAXN = 1e5 + 7 ;
const int INF = 1e9 + 7 ;

int n , q ;
int a[MAXN] ;

int gcd(int i , int j) {
	if (!j)	return i ;
	return gcd(j , i % j) ;
}

struct SegmentTree {
	int tr[4 * MAXN] ;
	
	void BuildTree(int u , int l , int r) {
		if (l == r) {
			tr[u] = a[l] ;
			return ;
		}
		
		int mid = (l + r) >> 1 ;
		BuildTree(u * 2 , l , mid) ;
		BuildTree(u * 2 + 1 , mid + 1 , r) ;
		
		tr[u] = gcd(tr[u * 2] , tr[u * 2 + 1]) ;
	}
	
	void Change(int u , int l , int r , int dir , int val) {
		if (l == r) {
			tr[u] = val ;
			return ;
		}
		
		int mid = (l + r) >> 1 ;
		if (mid >= dir)	Change(u * 2 , l , mid , dir , val) ;
		else	Change(u * 2 + 1 , mid + 1 , r , dir , val) ;
		
		tr[u] = gcd(tr[u * 2] , tr[u * 2 + 1]) ;
	}
	
	int Query(int u , int l , int r , int gl , int gr) {
		if (gl <= l and r <= gr) {
			return tr[u] ;
		}
		
		int mid = (l + r) >> 1 ;
		if (mid >= gr)	return Query(u * 2 , l , mid , gl , gr) ;
		else if (mid + 1 <= gl)	return Query(u * 2 + 1 , mid + 1,  r , gl , gr) ;
		else {
			int p = Query(u * 2 , l , mid , gl , gr) ;
			int q = Query(u * 2 + 1 , mid + 1,  r , gl , gr) ;
			return gcd(p , q) ;
		}
	}
	
	int Query1(int u , int l , int r , int val , int d) {
		//gcd(a[1,g]) == d
		
		if (l == r) {
			if (gcd(val , tr[u]) >= d) {
				return l ;
			}
			return l - 1 ;
		}
		
		int mid = (l + r) >> 1 ;
		
		int e = (val == 0 ? tr[u * 2] : gcd(val , tr[u * 2])) ;
		if (e >= d)	return Query1(u * 2 + 1 , mid + 1 , r , e , d) ;
		else	return Query1(u * 2 , l , mid , val , d) ;
	}
	
	int Query2(int u , int l , int r , int val , int d) {
		//gcd(a[g,n]) == d
		
		if (l == r) {
			if (gcd(val , tr[u]) >= d) {
				return l ;
			}
			return l + 1 ;
		}
		
		int mid = (l + r) >> 1 ;
		
		int e = (val == 0 ? tr[u * 2 + 1] : gcd(val , tr[u * 2 + 1])) ;
		if (e >= d)	return Query2(u * 2 , l , mid , e , d) ;
		else	return Query2(u * 2 + 1 , mid + 1 , r , val , d) ;
	}
}o ;

struct SegmentTree2 {
	ll tr[4 * MAXN] ;
	int lan[4 * MAXN] ;	//区间赋值
	int mx[4 * MAXN] ;
	
	void push_down(int u , int l , int r) {
		if (!lan[u])	return ;
		
		int mid = (l + r) >> 1 ;
		
		tr[u * 2] = 1ll * lan[u] * (mid - l + 1) ;
		tr[u * 2 + 1] = 1ll * lan[u] * (r - mid) ;
		mx[u * 2] = mx[u * 2 + 1] = lan[u] ;
		lan[u * 2] = lan[u * 2 + 1] = lan[u] ;
		
		lan[u] = 0 ;
		return ;
	}
	
	void push_up(int u) {
		tr[u] = tr[u * 2] + tr[u * 2 + 1] ;
		mx[u] = max(mx[u * 2] , mx[u * 2 + 1]) ;
	}
	
	void Change(int u , int l , int r , int gl , int gr , int val) {
		if (gl > gr)	return ;
		
		if (gl <= l and r <= gr) {
			tr[u] = 1ll * val * (r - l + 1) ;
			lan[u] = val ;
			mx[u] = val ;
			return ;
		}
		
		push_down(u , l , r) ;
		int mid = (l + r) >> 1 ;
		if (mid >= gl)	Change(u * 2 , l , mid , gl , gr , val) ;
		if (mid + 1 <= gr)	Change(u * 2 + 1 , mid + 1 , r , gl , gr , val) ;
		
		push_up(u) ;
	}
	
	int Query1(int u , int l , int r , int val) {
		//最后一个大于等于 val 的位置
		
		if (l == r) {
			if (mx[u] >= val)
				return l ;
			return l - 1 ;
		} 
		
		push_down(u , l , r) ;
		
		int mid = (l + r) >> 1 ;
		
		if (mx[u * 2 + 1] >= val)	return Query1(u * 2 + 1 , mid + 1 , r , val) ;
		else	return Query1(u * 2 , l , mid , val) ;
	}
}s ;

void solve() {
	int now = 1 ;
	
	while (now <= n) {
		int val = o.Query(1 , 1 , n , 1 , now) ;
		int gr = o.Query1(1 , 1 , n , 0 , val) ;
		
		s.Change(1 , 1 , n , now , gr , val) ;
		now = gr + 1 ;
	}
	
	now = n ;
	bool flag = 0 ;
	
	while (now >= 1) {
		int val = o.Query(1 , 1 , n , now , n) ;
		int gl = o.Query2(1 , 1 , n , 0 , val) ;
		
		int gr = now ;
		if (flag or (gr = min(gr , s.Query1(1 , 1 , n , val) + 1)) >= gl - 1) {
			s.Change(1 , 1 , n , max(gl - 1 , 1) , gr - 1 , val) ;
			flag = 1 ;
		}
		
		now = gl - 1 ;
	}
	
	cout << s.tr[1] << "\n" ;
}

signed main() {
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	cin >> n >> q ;
	
	for (int i = 1 ; i <= n ; i ++) {
		cin >> a[i] ;
	}
	
	o.BuildTree(1 , 1 , n) ;
	
	solve() ;
	
	for (int i = 1 ; i <= q ; i ++) {
		int pos , x ;
		cin >> pos >> x ;
		a[pos] = x ;
		o.Change(1 , 1 , n , pos , x) ;
		
		solve() ;
	}
	
	return 0 ;
}

```
