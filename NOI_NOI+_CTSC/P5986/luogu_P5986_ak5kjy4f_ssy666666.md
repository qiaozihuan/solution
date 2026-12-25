感觉是比较典的一道题。

考虑平衡树，对于操作 $2$ 和操作 $3$，就是平衡树加点和删点，考虑操作 $1$ 查询，我们先把平衡树分裂成两棵树 $u,v$，满足 $u$ 中所有元素都严格小于 $s$，$v$ 中都大于等于。

此时，鲨鱼要吃掉的鱼肯定是 $u$ 的一个后缀，吃掉这个后缀后，$s$ 必然要大于 $v$ 中最小的元素，才不会继续吃。那么此时，吃掉这个 $v$ 中最小的元素后，$s$ 必然会比一开始翻倍。重复这个操作，设值域为 $V$，则最多经过 $\log V$ 次操作，$s$ 会大于等于 $k$。模拟这个操作即可。至于撤销，把中间分裂出来的平衡树按时间顺序从后往前加回去即可。

## AC Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std ;
const int MAXN = 5e5 + 7 ;
mt19937 mt(time(0)) ;
int root ;
struct Treap {
	int val[MAXN] , sum[MAXN] , pri[MAXN] , son[MAXN][2] , sz[MAXN] , last ;
	
	#define lson(u) son[u][0]
	#define rson(u) son[u][1]
	
	int NewNode(int v) {
		val[++last] = v ;
		sum[last] = v ;
		pri[last] = mt() ;
		sz[last] = 1 ;
		return last ;
	}
	
	void push_up(int u) {
		sum[u] = sum[lson(u)] + sum[rson(u)] + val[u] ;
		sz[u] = sz[lson(u)] + sz[rson(u)] + 1 ;
		return ;
	}
	
	int merge(int u , int v) {
		if (!u or !v)	return u + v ;
		
		if (pri[u] > pri[v]) {
			rson(u) = merge(rson(u) , v) ;
			push_up(u) ;
			return u ;
		}
		else {
			lson(v) = merge(u , lson(v)) ;
			push_up(v) ;
			return v ;
		}
	}
	
	void split1(int u , int v , int& root1 , int& root2) {
		if (!u) {
			root1 = root2 = 0 ;
			return ;
		}
		
		if (val[u] <= v) {
			root1 = u ;
			split1(rson(u) , v , rson(u) , root2) ;
		}
		else {
			root2 = u ;
			split1(lson(u) , v , root1 , lson(u)) ;
		}
		
		push_up(u) ;
		return ;
	}
	
	void split2(int u , int v , int& root1 , int& root2) {
		if (!u) {
			root1 = root2 = 0 ;
			return ;
		}
		
		if (sum[rson(u)] >= v) {
			root1 = u ;
			split2(rson(u) , v , rson(u) , root2) ;
		}
		else {
			root2 = u ;
			split2(lson(u) , v - sum[rson(u)] - val[u] , root1 , lson(u)) ;
		}
		
		push_up(u) ;
		return ;
	}
	
	int GetMx(int u) {
		if (rson(u))	return GetMx(rson(u)) ;
		return val[u] ;
	}
	
	int GetMi(int u) {
		if (lson(u))	return GetMi(lson(u)) ;
		return val[u] ;
	}
};
Treap g ;

void AddFish(int w) {
	int root1 , root2 , root3 ;
	g.split1(root , w , root1 , root3) ;
	
	root2 = g.NewNode(w) ; 
	
	root1 = g.merge(root1 , root2) ;
	root = g.merge(root1 , root3) ;
	
	return ;
}

void DeleteFish(int w) {
	int root1 , root2 , root3 ;
	g.split1(root , w - 1 , root1 , root2) ;
	g.split1(root2 , w , root2 , root3) ;
	
	root2 = g.merge(g.son[root2][0] , g.son[root2][1]) ;
	
	root1 = g.merge(root1 , root2) ;
	root = g.merge(root1 , root3) ;
	
	return ;
}

vector<int> v ;	//Ò»Ð©ÖÐ¼äTreapµÄ¸ù 

void Clear(int root1 , int root2) {
	root1 = g.merge(root1 , root2) ;
	
	for (int i = v.size() - 1 ; i >= 0 ; i --) {
		int e = v[i] ;
		int l = g.GetMi(e) ;
		
		int r1 , r2 ;
		g.split1(root1 , l , r1 , r2) ;
		r1 = g.merge(r1 , e) ;
		root1 = g.merge(r1 , r2) ;
	}
	
	root = root1 ;
	return ;
}

void Solve(int w , int k) {
	v.clear() ;
	
	int root1 , root2 ;
	g.split1(root , w - 1 , root1 , root2) ;
	
	int ans = 0 ;
	while (1) {
		int root3 , root4 ;
		int p = root2 ? g.GetMi(root2) : k - 1 ;
		
		if (p >= k) {
			p = k - 1 ;
		}
		
		g.split2(root1 , p - w + 1 , root1 , root3) ;
		
		w += g.sum[root3] ;
		ans += g.sz[root3] ;
		v.push_back(root3) ;
		
		if (w <= p) {
			cout << -1 << "\n" ;
			Clear(root1 , root2) ;
			return ;
		}
		
		if (w >= k) {
			cout << ans << "\n" ;
			Clear(root1 , root2) ;
			return ;
		}
		
		g.split1(root2 , w - 1 , root4 , root2) ;
		root1 = g.merge(root1 , root4) ;
	}
}
signed main() {
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	int n , q ;
	cin >> n ;
	for (int i = 1 ; i <= n ; i ++) {
		int w ;
		cin >> w ;
		AddFish(w) ;
	}
	
	cin >> q ;
	for (int i = 1 ; i <= q ; i ++) {
		int opt , w , k ;
		cin >> opt >> w ;
		
		if (opt == 1) {
			cin >> k ;
			Solve(w , k) ;
			
		}
		if (opt == 2) {
			AddFish(w) ;
		}
		if (opt == 3) {
			DeleteFish(w) ;
		}
	}
	
	return 0 ;
}

```
