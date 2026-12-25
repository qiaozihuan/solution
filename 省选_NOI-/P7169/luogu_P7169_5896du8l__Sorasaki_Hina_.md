模拟赛 T3，赛时没有时间了，拼了 Sub 2、3，差点拼出来 4。

## sol

Sub 很有启发，我们根据 Sub 想。

### Sub 3

梦开始的地方。

从 $B_i$ 的视角看，我们找到 $A_j=B_i$ 的位置 $j$。

如果 $j<i$ 说明 $A_i>B_i$。由于操作不能使数变小，所以这个 $i$ 会被否掉，没贡献。

否则这个 $A_i$ 就是可以变成 $B_i$ 的。

考虑 $B$ 中两个位置 $B_{i1},B_{i2}(i1<i2)$，在 $A$ 中对应 $A_{j1},A_{j2}$。

如果 $j1<j2$，说明我们有一种操作方案是把 $A_{i1}$ 变成 $B_{i1}$，再将 $A_{i2}$ 变成 $B_{i2}$（由 $A$ 的单调性可以保证）。

否则就会有一个一定被较大的数覆盖掉。

令 $pos_i=j$ 表示 $B_i=A_j$，我们直接做 $pos$ 的 LIS 即可。

### Sub 4

回顾 Sub 3，这个做法真的必须 $A_i$ 单增吗？

显然我们让她们的覆盖尽量不重叠即可，什么意思呢，我们考虑构建这样一个模型：

>把 $A$ 放在上一行，$B$ 放在下一行；  
>如果 $B_i=A_j$，就从第二行的 $i$ 向第一行的 $j$ 连边。

当然你 $A_i$ 到 $A_j$ 如果有比 $B_i$ 大的就连不了，必须保证 $A_j$ 是 $A$ 中 $[\min(i,j),\max(i,j)]$ 的最大值（Sub 3 的单增对这个点做了保证所以我们在 Sub 3 不用考虑）。

欸你发现会连好多线段对吧，我们希望选出最多的互不相交线段，因为第二行 $i$ 是单增的，我们只需对第一行 $j$ 求 LIS 即可。

### 正解

此时就是 $B_i=A_j$ 的 $j$ 可能有好多个了，我们到底该连哪个（些）呢？

这里要贪心地考虑，如果你有一个离 $i$ 较近的 $j$ 和 较远的 $j'$，显然我们希望选较近的，因为和较远的去连可能会和更多的线段相交，这明显是我们不希望的。

所以根据贪心，我们选择离 $i$ 左边和右边最近的 $j$ 即可，比如叫 $L_i,R_i$；  
需要满足 $B_i=A_{L_i}$（前提 $A_{L_i}$ 是 $[L_i,i]$ 中最大的；$R_i$ 同理）。注意 $L_i,R_i$ 是俩独立的决策，可以只存在一个，也可以都不存在。

我们还是考虑做类 LIS 的转移，只不过就是在 $i$ 的时候多了两个决策而已。

一定要在有 $L_i/R_i$ 的时候才能对 $L_i/R_i$ 做转移哦。

## code

```cpp
const int N = 1e5 + 2 ;
int n,a[N],b[N] ;
int L[N],R[N] ;
int lg[N],f[N][18] ;
gp_hash_table<int,int> pos ;
class BIT {
	private :
	#define lb(x) ((x) & -(x))
	int t[N] ;
	public :
	inline void update (int x,fi k) {while (x <= n) t[x] = max(t[x],k),x += lb(x) ;}
	inline int query (int x) {
		re int res = 0 ;
		while (x) res = max(res,t[x]),x -= lb(x) ;
		return res ;
	}
};
BIT T ;
inline void init () {
	for (re int i = 1 ; i <= n ; ++i) f[i][0] = a[i] ;
	for (re int i = 2 ; i <= n ; ++i) lg[i] = lg[i >> 1] + 1 ;
	for (re int j = 1 ; j <= lg[n] ; ++j) 
		for (re int i = 1 ; i + (1 << j) - 1 <= n ; ++i) 
			f[i][j] = max(f[i][j - 1],f[i + (1 << (j - 1))][j - 1]) ;
}
inline int query (fi l,fi r) {
	re int k = lg[r - l + 1] ;
	return max(f[l][k],f[r - (1 << k) + 1][k]) ;
}
inline void solve () {
	read(n) ;
	for (re int i = 1 ; i <= n ; ++i) read(a[i]) ;
	for (re int i = 1 ; i <= n ; ++i) read(b[i]) ;
	init() ;
	for (re int i = 1,p ; i <= n ; ++i) {
		if (a[i] > b[i]) ;
		else if (a[i] == b[i]) L[i] = i ;
		else {
			p = pos.find(b[i]) == pos.end() ? -1 : pos[b[i]] ;
			if (p != -1 && query(p,i) == b[i]) L[i] = p ;
		}
		pos[a[i]] = i ;
	}
	pos.clear() ;
	for (re int i = n,p ; i >= 1 ; --i) {
		if (a[i] > b[i]) ;
		else if (a[i] == b[i]) R[i] = i ;
		else {
			p = pos.find(b[i]) == pos.end() ? -1 : pos[b[i]] ;
			if (p != -1 && query(i,p) == b[i]) R[i] = p ;
		}
		pos[a[i]] = i ;
	}
	for (re int i = 1,fL,fR ; i <= n ; ++i) {
		if (L[i]) fL = T.query(L[i]) + 1 ;
		if (R[i]) fR = T.query(R[i]) + 1 ;
		if (L[i]) T.update(L[i],fL) ;
		if (R[i]) T.update(R[i],fR) ;
	}
	write(T.query(n)) ;
}
int main () {
	solve() ;
	return 0 ;
}
```
