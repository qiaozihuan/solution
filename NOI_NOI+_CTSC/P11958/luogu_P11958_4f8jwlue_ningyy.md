## 题意
给定一个长度为 $n$ 的序列 $a$，你需要将 $a$ 划分成若干个非空连续子段。

对于每个子段 $[l,r]$，定义其贡献 $w=(\min_{i=l}^{r}a_i)\times(\max_{i=l}^{r}a_i)$。你需要找出一种划分方式，使 $\sum w$ 的值最小。

## 思路
先考虑全正或全负的情况，显然是分成一段最优，直接输出即可。

再考虑有正有负的情况，答案一定为一个负数，分开后的每段肯定都有至少一正一负，否则会对答案产生正的贡献，不如把这一段合并到相邻段优，那不妨直接将一段的 $\min,\max$ 改为左右端点，问题转化为在序列里找若干不交线段，使得 $\sum l_i\times r_i$ 最大，没有取到线段里的点显然对答案无影响，随便合并到相邻段即可。

这个问题就很显然了，考虑 dp，记 $f_i$ 表示考虑到第 $i$ 个数的最优解，转移显然：

$$f_i=\min_{j=1}^{i}(a_j\times a_i+\min_{k=0}^{j-1}f_k)$$

很显然的直线，直接上李超树即可。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10;
int n,a[N];
struct line{
	int k,b;
	int operator [] (int x){
		return k*x+b;
	}
}L[N];
struct Tree{
	int t[N<<3];
	#define ls (p<<1)
	#define rs (ls|1)
	#define mid ((l+r)>>1)
	void update(int i,int p=1,int l=-1e6,int r=1e6){
		if(L[i][mid]<L[t[p]][mid]) swap(t[p],i);
		if(L[i][l]<L[t[p]][l]) update(i,ls,l,mid);
		if(L[i][r]<L[t[p]][r]) update(i,rs,mid+1,r);
	}
	int query(int x,int p=1,int l=-1e6,int r=1e6){
		if(l==r) return L[t[p]][x];
		if(x<=mid) return min(L[t[p]][x],query(x,ls,l,mid));
		else return min(L[t[p]][x],query(x,rs,mid+1,r));
	}
	void operator () (int i){
		update(i);
	}
	int operator [] (int x){
		return query(x);
	}
	#undef ls
	#undef rs
	#undef mid
}T;
signed mian(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	bool f1=1,f2=1;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],f1&=(a[i]>=0),f2&=(a[i]<=0);
	if(f1||f2){
		int mn=1e9,mx=-1e9;
		for(int i=1;i<=n;i++) mn=min(mn,a[i]),mx=max(mx,a[i]);
		return cout<<mx*mn,0;
	}
	int mn=0;
	L[0]={0,0};
	for(int i=1;i<=n;i++){
		L[i]={a[i],mn};
		mn=min(mn,T[a[i]]);
		T(i);
	}
	cout<<mn;
	return 0;
}

```
