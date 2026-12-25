这道题你可能不熟，但是我给你换一道[题](https://www.luogu.com.cn/problem/P11233)呢？

沿用染色的思路，我们令 $dp_i$ 表示前 $i$ 个的答案，则我们有：

$$dp_i=\min(dp_{j+1}+\operatorname{cost}(j+1,i-1)+(S_i-S_j)^2)$$

（大体意思是：枚举当前子序列上一个元素，那么中间部分都属于另一个子序列，贡献可以前缀和快速计算。因为中间部分的第一个元素可能和前面有贡献所以不是 $dp_j$ 而是 $dp_{j+1}$。）

但是这个真的对吗？染色可以这样做是因为枚举的 $j$ 和 $j+1$ 之间有贡献一定不优，但这个题不是这样的。所以我们再设一维，将状态换为 $dp_{i,0/1}$ 表示是否可以从 $i-1$ 转移来，这样就可以了，代码长这样：

```cpp
for(int i=2;i<=n;++i){
	for(int j=0;j<i-1;++j){
		int cost=f[i-2]-f[j];
		dp[i][1]=min(dp[i][1],dp[j+1][0]+cost+(j?(a[i]-a[j])*(a[i]-a[j]):0ll));
	}
	dp[i][0]=dp[i][1];
	dp[i][1]=min(dp[i][1],dp[i-1][1]+(a[i]-a[i-1])*(a[i]-a[i-1]));
}
```

这个代码是 $O(n^2)$ 的，考虑优化，注意到转移可以斜率优化，直接上李超树就可以优化到 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
using namespace std;
int n,b[N],dp[N][2],f[N],V=1e6;
struct Seg{
	int k,b;
	int f(int x)const{
		return k*x+b;
	}
}a[N*4];
bool cmp(const Seg&a,const Seg&b,int x){
	return a.f(x)<b.f(x);
}
void update(signed x,int l,int r,Seg s){
	if(l==r){
		if(cmp(s,a[x],l))a[x]=s;
		return;
	}
	int mid=(l+r)>>1;
	if(cmp(s,a[x],mid))swap(a[x],s);
	if(cmp(s,a[x],l))update(x*2,l,mid,s);
	if(cmp(s,a[x],r))update(x*2+1,mid+1,r,s);
}
int query(int x,int l,int r,int k){
	if(!x)return 1e18;
	if(l==r)return a[x].f(k);
	int mid=(l+r)>>1;
	if(k<=mid)return min(a[x].f(k),query(x*2,l,mid,k));
	else return min(a[x].f(k),query(x*2+1,mid+1,r,k));
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)cin>>b[i],dp[i][0]=dp[i][1]=1e18;
	for(int i=1;i<n;++i)f[i]=f[i-1]+(b[i+1]-b[i])*(b[i+1]-b[i]);
	dp[1][0]=dp[1][1]=0;
	for(int i=2;i<=n;++i){
		dp[i][1]=min(f[i-2],query(1,1,V,b[i])+f[i-2]+b[i]*b[i]);
		dp[i][0]=dp[i][1];
		dp[i][1]=min(dp[i][1],dp[i-1][1]+(b[i]-b[i-1])*(b[i]-b[i-1]));
		update(1,1,V,{-2*b[i-1],b[i-1]*b[i-1]-f[i-1]+dp[i][0]});
	}
	cout<<dp[n][1];
	return 0;
}

```
