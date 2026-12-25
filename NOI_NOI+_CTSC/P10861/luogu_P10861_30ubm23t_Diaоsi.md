[MACARON Likes Happy Endings](https://www.luogu.com.cn/problem/P10861)

首先能写出一个暴力的 DP，设 $f_{i,j}$ 表示前 $i$ 个位置分了 $j$ 段所需要的最小代价，有转移：

$$
f_{i,j}\leftarrow\min_{p=0}^{i-1}\left\{f_{p,j-1}+w(p+1,i)\right\}
$$

$w(l,r)$ 表示区间 $[l,r]$ 内有多少个子区间满足其所有元素的异或和为 $d$。

通常这类 DP 都考虑利用决策单调性进行优化，关键在于证明：

$$
w(l,r)+w(l+1,r+1)\leq w(l+1,r)+w(l,r+1)
$$

注意到等式右边会多考虑子区间 $[l,r+1]$，而其余的子区间都与左边一一对应，所以右边的值一定不小于左边。$\ \Box$

所以这个 DP 方程具有决策单调性。具体地说，固定 $k$ ，设 $f_{i,k}$ 由 $f_{p_i,k-1}$ 转移而来，则 $p_i$ 单调不降。

考虑整体二分，设 $solve(k,l,r,L,R)$ 表示当前进行 $f_{k-1}\rightarrow f_k$ 的转移，已知 $f_{[l,r],k}$ 的决策点在 $[L,R]$ 内，对 $f_{[l,r],k}$ 进行求解的函数。

设 $mid=\dfrac{l+r}{2}$，考虑暴力求出 $f_{mid,k}$ 的答案，$w$ 函数用类似于莫队的指针移动进行增量维护，时间复杂度 $\mathcal{O}(R-L+1)$，得到决策点 $p$。


由决策单调性可知，$f_{[l,mid],k}$ 的决策点一定在 $[L,p]$ 中，另一半同理。于是整个问题被划分成两个子问题 $solve(k,l,mid,L,p)$ 和 $solve(k,mid+1,r,p,R)$。

由于分治最多有 $\mathcal{O}(\log n)$ 层，而每层指针移动次数是均摊 $\mathcal{O}(n)$ 的，所以单次分治的时间复杂度为 $\mathcal{O}(n\log n)$。

转移总共有 $k$ 层，故总时间复杂度为 $\mathcal{O}(nk\log n)$。


```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
using namespace std;
const int N=100010,M=2000010;
const ll INF=0x3f3f3f3f3f3f3f3f;
inline int max(int x,int y){return x>y?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline void swap(int &x,int &y){x^=y^=x^=y;}
int n,k,d,ql=1,qr,s[N],t[M]={1};
ll res,f[N][21];
ll calc(int tl,int tr){
	while(ql<tl)--t[s[ql-1]],res-=t[s[ql-1]^d],ql++;
	while(qr>tr)--t[s[qr]],res-=t[s[qr]^d],qr--;
	while(ql>tl)--ql,res+=t[s[ql-1]^d],++t[s[ql-1]];
	while(qr<tr)++qr,res+=t[s[qr]^d],++t[s[qr]];
	return res;
}
void solve(int x,int l,int r,int ls,int rs){
	int mid=(l+r)>>1,p=rs;f[mid][x]=INF;
	for(int i=max(1,ls);i<=min(mid,rs);i++){
		ll val=f[i-1][x-1]+calc(i,mid);
		if(val<f[mid][x])f[mid][x]=val,p=i;
	}
	if(l>=r)return;
	solve(x,l,mid,ls,p);
	solve(x,mid+1,r,p,rs);
}
int main(){
	scanf("%d%d%d",&n,&k,&d);
	for(int i=1;i<=n;i++){
		scanf("%d",&s[i]);
		s[i]^=s[i-1];
		f[i][0]=INF;
	}
	for(int i=1;i<=k;i++)solve(i,1,n,1,n);
	printf("%lld\n",f[n][k]);
	return 0;
}
```
