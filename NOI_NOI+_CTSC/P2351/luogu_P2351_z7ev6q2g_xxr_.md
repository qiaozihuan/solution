性质好题。

本题性质：
1. 答案 $k$ 一定是满足 $k \mid n,k\leq n$ 的，要不然你无法恰好覆盖完。
2. 如果有解，肯定存在子树大小 $sz_u = k$ 的节点 $u$。
    - 证明：假设我们当前到了点 $u$ 其儿子节点是 $\{v\}$。我们这里可以证明这个树一定有节点 $u$ 满足 $|\{v\}| \ge 2$ 的。
      - 不然的话只有一种情况，就是一条链的情况，这个时候得从链底顺着铺，铺到链头，这个时候显然是有 $sz_x = k$ 的，因为是一条链且 $k\leq n$ 的。
    - 那么此时一定能证明 $u$ 子树内部是无法满足条件且一定整颗树是无解的。
        - 因为这个时候设 $v' = \max_{v\in son_u} sz_v$ 的那个儿子节点，如果 $sz_{v'} > k$ 变成子问题求解，否则，如果要满足 $v'$ 的限制，肯定它选的颜色联通块是会覆盖到 $u$ 的，那么因为 $u$ 有不止一个儿子，且 $u$ 的其他儿子的颜色不能和 $v'$ 所在的联通块的颜色相同，但是 $u$ 的其他儿子要想符合条件也要自然覆盖到 $u$ 就和 $v'$ 的选择矛盾了，自然是不合法的。

那么我们就有一种简单判断有解无解的方法了，我们对树进行一次 DFS 然后定义 $f_x$ 表示 $x$ 子树尽量删，还剩多少个点，合法即为 $f_1 = 0$。

递归的过程中，如果某个点满足此时 $f_x = k$ 那么肯定能把这 $k$ 个点删了，因为我们 $f_i$ 是基于 $i$ 还没有删的前提下的，所以此时 $u$ 子树内没删的点只能是儿子，或者儿子的儿子....他们是联通的。

上述证明过有 $sz_u = k$ 所以有解一定可以判断出来的，也就是给 DFS 边界一样的东西。

并且，我们发现，如果有解，一定会删恰好 $\frac {n}{k}$ 次，因为每次只会删 $k$ 个点。一个子树能删，当且仅当 $k \mid sz_u$ 的，那么有解的条件自然就是能删 $\frac {n}{k}$ 次，即满足 $k \mid sz_u$ 的个数恰好是 $\frac {n}{k}$ 了。

时间复杂度是一个调和级数，是 $O(Tn\log n)$ 的，这里 $T = 10$。

至此，已经可以通过这个题，并且拿到 [最优解](https://www.luogu.com.cn/record/list?pid=P2351&orderBy=1&status=&page=1)。

代码（C++20）：
```cpp
#include<iostream>
#define getchar getchar_unlocked
const int N = 1200005;

int cnt[N],sz[N],fa[N],d[1005],tot = 0,n;

inline void rd(int & x){
	char c = getchar();
	x = 0;
	while(!(c >= '0' && c <= '9')) c = getchar();
	while(c >= '0' && c <= '9') x = (x << 3) + (x << 1) + (c ^ 48),c = getchar();
}
int main(){
	rd( n );
	for(int i = 2;i <= n; ++i){
		rd( fa[i] );
	}
	for(int i = 1;i <= n; ++i){
		if(n % i == 0){
			d[++tot] = i;
		}
	}
	for(int i = 1;i <= 10; ++i){
		for(int j = 1;j <= n; ++j){
			sz[j] = 1;cnt[j] = 0;
		}
		for(int j = n; j > 1 ;-- j){
			sz[fa[j]] += sz[j];
		}
		std::cout << "Case #" << i << ":\n";
		for(int i = 1;i <= n; ++i) ++cnt[sz[i]];
		for(int k = 1;k <= tot; ++k){
			int ans = 0;
			for(int p = d[k];p <= n;p += d[k]){
				ans += cnt[p];
			}
			if(ans == n / d[k]){
				std::cout << d[k] << '\n';
			}
		}
		for(int j = 2;j <= n; ++j){
			fa[j] = (fa[j] + 19940105) % (j - 1) + 1;
		}
	}
	return 0;
}
```
