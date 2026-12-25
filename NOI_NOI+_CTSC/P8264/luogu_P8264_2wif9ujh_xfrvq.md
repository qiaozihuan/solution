做过 ez round 里面最有意思一道，作 39nd Ynoi 可以。

注意到 $n,v=10^5$，$\tt 2GB$，考虑分块，预处理出任意数经过一个块的结果。

不是很好算。但我们注意到：**有些数在某一轮计算后结果相同，那么在之后的运算中它们就可以一并处理**。随着运算，**有用的数的值域保持连续且不断缩小**。

考虑维护区间 $[l,r]$，它满足：**以 $[l,r]$ 的数作初值代入计算得到的结果代表了所有的结果，即 $[0,v]$ 的每一个初值都可以在 $[l,r]$ 中找到与之答案相同的一个位置**，同时整个区间都是**通过同种方式变换得到结果**，即 $\forall x\in[l,r]$，$x$ 能得到的结果均可以写作 $kx+b$ 形式，其中 $k=\pm1$。

维护 $[L,R]$ 代表以 $[l,r]$ 作初值算出的所有结果，即 $\{kx+b\}$，同时这也是 $[0,v]$ 作初值能得到的所有结果。可知 $[l,r]$ 与 $[L,R]$ 不重不漏按大小对应，当 $k=1$ 时 $l\to L,r\to R$，$k=-1$ 时 $l\to R,r\to L$。

对于当前的一次修改分类讨论：

+ $v\le L$，那么 $l,r$ 不变，其中的所有数都要减去 $v$（$L,R$ 也减去 $x$），相当于 `b-=v`
+ $v\ge R$，那么 $l,r$ 不变，其中的所有数都要被 $v$ 减去（$L,R$ 也被 $v$ 减去），相当于 `b=v-b,k*=-1`
+ $L\lt v\lt R$，那么这一轮值域在 $[L,v]$ 的数减去 $v$，$[v,R]$ 的数被 $v$ 减，值域大小缩小为 $\max(R-v+1,v-L+1)$。我们找到 $kp+b=v$ 的位置 $p$，$[l,r]$ 被划为 $[l,p]$ 和 $[p,r]$，沿 $p$ 对称的两个位置取值相等，此时必可以消去一个。
+ 我们对上种情况再分类讨论，如果 $p-l\lt p-r$ 就把 $p,p-1,\cdots,l$ 并到 $p,p+1,\cdots,2p-l$ 中同时删去 $[l,p]$，否则把 $p,p+1,\cdots,r$ 并到 $p,p-1,\cdots,2p-r$ 中同时删去 $[p,r]$。

考虑合并的过程是怎样的。你可以直接理解为并查集，最后我们算出 $[l,r]$ 的答案，一个集合内一定有且仅有一个数 $x\in[l,r]$，这个集合的答案就都是 $kx+b$。

但是并查集会弄出一个不好分析的 $\log$。我们注意到一个数最多有一次机会合并给另一个数，合并之后它就没用了。所以我们对于每次合并都理解为 **有用区间内的位置，像有用区间外的位置连边**，最后得到一些外向连通块（树），然后在上面 $\tt dfs$ 就代替了并查集的工作。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 1e5 + 5,S = 350;

int n,m,v,a[N],B,C,st[S],ed[S],bl[N],b[S][N];
vector<int> G[N];

void dfs(int i,int u,int x){
	b[i][u] = x;
	for(int v : G[u]) dfs(i,v,x);
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i = 1;i <= n;++i) scanf("%d",a + i);
	v = 1e5;
	B = sqrt(n * 2),C = (n - 1) / B + 1;
	for(int i = 1;i <= C;++i){
		st[i] = ed[i - 1] + 1;
		ed[i] = min(st[i] + B - 1,n);
		int add = 0,mul = 1;
		int l = 0,r = v;
		for(int i = 0;i <= v;++i) G[i].clear();
		for(int j = st[i];j <= ed[i];++j){
			bl[j] = i;
			int L = add + mul * l,R = add + mul * r;
			if(L > R) swap(L,R);
			if(R <= a[j])
				add = a[j] - add,mul = -mul;
			else if(a[j] <= L)
				add -= a[j];
			else {
				if(a[j] - L < R - a[j]){
					for(int k = a[j] - L;k;--k)
						G[(a[j] + k - add) * mul].push_back((a[j] - k - add) * mul);
					(mul == 1 ? l : r) = (a[j] - add) * mul;
					add -= a[j];
				} else {
					for(int k = R - a[j];k;--k)
						G[(a[j] - k - add) * mul].push_back((a[j] + k - add) * mul);
					(mul == 1 ? r : l) = (a[j] - add) * mul;
					add = a[j] - add,mul = -mul;
				}
			}
		}
		for(int j = l;j <= r;++j) dfs(i,j,add + j * mul);
	}
	int cc = 0;
	for(int l,r,v,ans = 0;m--;){
		scanf("%d%d%d",&l,&r,&v);
		l ^= ans,r ^= ans,v ^= ans;
		if(bl[l] == bl[r])
			for(int i = l;i <= r;++i) v = abs(a[i] - v);
		else {
			for(int i = l;i <= ed[bl[l]];++i) v = abs(a[i] - v);
			for(int i = bl[l] + 1;i < bl[r];++i) v = b[i][v];
			for(int i = st[bl[r]];i <= r;++i) v = abs(a[i] - v);
		}
		printf("%d\n",ans = v);
	}
	return 0;
}
```
