小清新构造题，怎么评的紫？

考虑从大到小放，这样看起来很对。你贪心的找一个能选的贡献最大的位置插进去，并且要保证插完之后不能使 $k$ 变成 $1$，模拟即可，时间复杂度 $O(n^2)$。

那都贡献最大了，考虑扔个堆维护一下，然后随便二分一下就 $O(n \log n)$ 了。

贴个赛时通过的代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std ;
const int MAXN = 2e6 + 7 ;

inline ll read()
{
    ll x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')
            f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
        x=x*10+ch-'0',ch=getchar();
    return x*f;
}

void write(int x)
{
    if(x<0)
        putchar('-'),x=-x;
    if(x>9)
        write(x/10);
    putchar(x%10+'0');
    return;
}


struct Node {
	int u , v ;
	
	bool operator > (const Node& l) const {
		if (min(u , v) != min(l.u , l.v))
			return min(u , v) < min(l.u , l.v) ;
		return u > l.u ;
	}
	
	bool operator < (const Node& l) const {
		if (min(u , v) != min(l.u , l.v))
			return min(u , v) > min(l.u , l.v) ;
		return u < l.u ;
	}
};

set<Node> d ;
int lst ;
int nxt[MAXN] ;
void solve() {
	int n ;
	ll k ;
	n = read() , k = read() ;
	
	for (int i = 1 ; i <= n ; i ++) {
		nxt[i] = 0 ;
	}
	d.clear() ;
	
	if (n == 1) {
		if (k == 0) {
			write(1) ;
		}
		else {
			write(-1) ;
		}
		putchar('\n') ;
		return ;
	}
	if (n == 2) {
		if (k == 0) {
			putchar('1') ;
			putchar(' ') ;
			putchar('2') ;
			putchar('\n') ;
		}
		else {
			write(-1) ;
			putchar('\n') ;
		}
		return ;
	}
	
	if (k == 0) {
		for (int i = 1 ; i <= n ; i ++) {
			write(i) ;
			putchar(' ') ;
		}
		putchar('\n') ;
		return ;
	}
	
	d.insert({n , n - 1}) ;
	lst = n - 1 ;
	for (int i = n - 2 ; i >= 1 ; i --) {
		if (k > n) {
			auto p = d.begin() ;
			int u = p->u , v = p->v ;
			k -= min(u , v) ;
			d.erase(p) ;
			d.insert({u , i}) ;
			d.insert({i , v}) ;
			continue ;
		}
		
		auto p = d.lower_bound({(int)k , (int)k}) ;
		if (p == d.end()) {
			d.insert({lst , i}) ;
			lst = i ;
			continue ;
		}
		int u = p->u , v = p->v ;
		// if (min(u , v) == k - 1) {
		// 	p = d.lower_bound({(int)k - 2 , (int)k - 2}) ;
		// 	if (p == d.end()) {
		// 		d.insert({lst , i}) ;
		// 		lst = i ;
		// 		continue ;
		// 	}
		// 	u = p->u , v = p->v ;
		// }
		
		k -= min(u , v) ;
		d.erase(p) ;
		d.insert({u , i}) ;
		d.insert({i , v}) ;
	}
	
	if (k > 0) {
		write(-1) ;
		putchar('\n') ;
		return ;
	}
	
	for (auto e : d) {
		nxt[e.v] = e.u ;
	}
	
	int now = lst ;
	while (now) {
		write(now) ;
		putchar(' ') ;
		now = nxt[now] ;
	}
	putchar('\n') ;
}

signed main()
{
//	freopen("" , "r" , stdin) ;
//	freopen("" , "w" , stdout) ;

//	ios::sync_with_stdio(0) ;
//	cin.tie(0) ;
//	cout.tie(0) ;
	
	int t , c ;
	t = read() , c = read() ;
	while (t--) {
		solve() ;
	}
	
	return 0 ;
}

```

至于 $O(n)$，口胡一下，显然，设当前最大能选 $p$，若当前 $k>p+1$，显然选最大的对吧，否则，若 $k=p+1$，那就选一个 $p-1$ 选一个 $2$，其他情况你直接选 $k$ 即可。

证明的话，首先显然每个数最多选两次，然后 $n-1$ 最多选一次，当 $k>p+1$ 的时候，我们会把当前数插在两个大于当前数的数中间，这样的话，显然可以使贡献最大化。当 $k \le p+1$，显然正确。
