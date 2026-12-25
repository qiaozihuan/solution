已经完全不会了。

考虑冒泡排序会扫描一趟，说明有数还没到它该去的位置。那么扫描趟数就应该是 **一个数离它的目标位置的最远距离**。

$$\max_{i=1}^n\left(i-\sum_{j=1}^i[a_j\le a_i]\right)=\max_{i=1}^n\sum_{j=1}^i[a_j\gt a_i]$$

此时维护 $f_i=\sum_{j=1}^i[a_j\gt a_i]$ 的值，单点修改就变成数列区间，值域区间的二维修改，树套树 $O(n\log^2n)$，考虑优化。

设对于 $i$，有 $i\lt k$ 且 $a_i\ge a_k$，那么 $k$ 的答案比 $i$ 不劣，$i$ 没用了。**发现一个 $i$ 还有用，仅当 $\forall k\gt i,a_i\lt a_k$。**

考虑一个聪明的优化：**构造一个新式子，使得 $i$ 有用时，式子的结果就等于 $i$ 的正确值。$i$ 无用时，结果不优于 $i$ 的正确值。求 $\max$ 时这是正确的。**

容易构造：考虑 $\sum_{j}[a_j\gt a_i]$，当 $i$ 有用时等于 $f_i+(n-i)$，原因是 $i$ 有用时，$i+1,\cdots,n$ 都会被多算入答案。我们设 $g_i=\sum_j[a_j\gt a_i]-(n-i)$，在 $i$ 无用时 $g_i\lt f_i$，符合要求。

此时维护 $g_i$ 少了一维区间限制，上值域线段树即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5,S = N * 8;

int n,m,c,a[N],p[N],v[N];
tuple<int,int,int> b[N * 2];
int T[S],C[S],t[S];

#define lc (i << 1)
#define rc (lc | 1)
#define mid ((L + R) >> 1)
#define ls lc,L,mid
#define rs rc,mid + 1,R
#define _ int i = 1,int L = 1,int R = n + m
#define chg(i,x) T[i] += x,t[i] += x
#define psu(i) T[i] = max(T[lc],T[rc]),C[i] = C[lc] + C[rc]
#define psd(i) if(t[i]) chg(lc,t[i]),chg(rc,t[i]),t[i] = 0

void upd(int p,int x,_){
	if(L == R) return x ? (T[i] = x,C[i] = 1) : T[i] = C[i] = 0,void();
	psd(i); p <= mid ? upd(p,x,ls) : upd(p,x,rs); psu(i);
}

void add(int l,int r,int x,_){
	if(l > r) return;
	if(l <= L && R <= r) return chg(i,x),void();
	psd(i);
	if(l <= mid) add(l,r,x,ls);
	if(r > mid) add(l,r,x,rs);
	psu(i);
}

int qry(int l,int r,_,int s = 0){
	if(l > r) return 0;
	if(l <= L && R <= r) return C[i];
	if(l <= mid) s = qry(l,r,ls);
	if(r > mid) s += qry(l,r,rs);
	return s;
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i = 1;i <= n;++i) scanf("%d",a + i),b[i] = make_tuple(a[i],i,0);
	for(int i = 1;i <= m;++i) scanf("%d%d",p + i,v + i),b[i + n] = make_tuple(v[i],++p[i],i);
	sort(b + 1,b + n + m + 1);
	for(int i = 1,c = 0;i <= n + m;++i)
		if(!get<2>(b[i])) upd(i,get<1>(b[i]) + n - ++c),a[get<1>(b[i])] = i;
		else v[get<2>(b[i])] = i;
	for(int i = 1;i <= m;++i){
		if(a[p[i]] != v[i]){
			upd(a[p[i]],0);
			add(1,a[p[i]] - 1,-1);
			upd(v[i],qry(v[i] + 1,n + m) + p[i]);
			add(1,v[i] - 1,1);
			a[p[i]] = v[i];
		}
		printf("%d\n",T[1] - n);
	}
	return 0;
}
```
