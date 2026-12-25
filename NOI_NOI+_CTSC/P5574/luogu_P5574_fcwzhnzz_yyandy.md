提供一个不一样的解法，这个解法没有用到 $k\le 25$ 的限制。

~~主要还是学 WQS 二分学魔怔了。~~

观察到区间顺序对数量满足

$w_{i,j+1}+w_{i+1,j} \le w_{i,j}+w_{i+1,j+1}$。

也就是满足四边形不等式。

根据这篇[博客](https://www.cnblogs.com/Itst/p/12805678.html)的证明可以知道这个答案是有凸性的。

故可以使用 WQS 二分进行优化。

WQS 二分之后，$k$ 的限制就已经被解除了。

我们要求的就是任意分段，但每分一段的贡献 $w'_{i,j}$ 是 $w_{i,j}$ 减去固定值的一个问题。

显然 $w'_{i,j}$ 仍然满足四边形不等式，于是这个 DP 就有决策单调性。

但是区间顺序对非常难以计算，所以考虑分治加上莫队再套上一个树状数组维护顺序对，来进行转移。

这个过程，其他题解都写得比较清楚了，我就不再赘述了。

这样，我们就能够从一个区间 $[l,r]$ 转移到另外一个区间 $[x,y]$。

为了让数列内所有可能进行转移的位置对都进行转移，需要在外层再套上一层 CDQ 分治。

首先解决左半边内部的转移，然后从左半边向右半边转移，最后初一右半边内部的转移，这样一直分治下去，可以发现所有可能转移的位置对都被转移了。

时间复杂度为 $O(n \log^4 n)$，但常数较小，卡常之后可以通过。

如果用分块预处理，可以做到 $O(n\sqrt{n}+n\log^3 n)$。

~~也许有更优秀的做法，但是既然能跑过，我就懒得想了~~。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
static struct node{
	int w,c;
	inline void operator += (const int T){
		w+=T;c++;
	}
	inline bool operator < (const node T)const{
		return w==T.w?c>T.c:w<T.w; 
	}
}F[25005];
int n,k,a[25005],Sum[25005],nowval;
int tot=0;
inline void add(int x){
	for(;x<=n;x+=x&-x)
		Sum[x]++;
}
inline void del(int x){
	for(;x<=n;x+=x&-x)
		Sum[x]--;
}
inline int query(int x){
	int ans=0;
	for(;x;x-=x&-x)
		ans+=Sum[x];
	return ans;
}
int v[25005][256];
int l=1,r=0,ans;
inline int rangeq(int x,int y){
	while(l>x)add(a[--l]),ans+=r-l+1-query(a[l]);
	while(r<y)add(a[++r]),ans+=query(a[r])-1;
	while(l<x)ans-=r-l+1-query(a[l]),del(a[l++]);
	while(r>y)ans-=query(a[r])-1,del(a[r--]);
	return ans;	
}
inline int calc(int x,int y){
	return (y-x<256)?(v[y][y-x]):(rangeq(x,y)); 
}
inline void Merge(int x,int y,int L,int R){
	if(x>y)return;
	int mid=L+R>>1,mi=x;
	node val=F[x];val+=(calc(x+1,mid)-nowval);
	for(int i=x+1;i<=y;++i){
		node tmp=F[i];tmp+=(calc(i+1,mid)-nowval);
		if(tmp<val)
			val=tmp,mi=i;
	}
	F[mid]=min(F[mid],val);
	if(L==R)return;
	Merge(x,mi,L,mid);
	Merge(mi,y,mid+1,R);
}
inline void CDQ(int x,int y){
	if(x==y)return;int mid=x+y>>1;
	CDQ(x,mid),Merge(x,mid,mid+1,y),CDQ(mid+1,y);
}
inline pair<int,int> check(int x){
	nowval=x;
	for(int i=1;i<=n;++i)
		F[i]=(node){1000000000,1};
	CDQ(0,n);
	return make_pair(F[n].w,F[n].c);
} 
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;++i)
		cin>>a[i];
	for(int i=1;i<=n;++i){
		for(int j=0;j<256&&i+j<=n;++j)
			v[j+i][j]=rangeq(i,i+j);
	}
	int L=-calc(1,n)-1,R=(k==1)?L:0,mn=1;
	pair<int,int> ans;
	while(L<=R){
		int mid=L+R>>1;
		auto C=check(mid);
		if(C.second==k){
			cout<<C.first+mid*k<<'\n';
			return 0;
		}
		if(C.second>=k){
			R=mid-1;
			if(mid<mn){
				mn=mid;
				ans=C;
			}
		}
		else L=mid+1;
	}
	cout<<ans.first+mn*k<<'\n';
}
```
