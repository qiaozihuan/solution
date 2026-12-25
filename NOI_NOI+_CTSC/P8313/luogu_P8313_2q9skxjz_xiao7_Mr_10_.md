很不赖的题，分治做法感觉比三维前缀和的做法人性多了。

首先我们考虑一个 $O(n^2 \log n)$ 的做法，枚举一个数 $x$ 钦定为绝对众数，构造新序列 $b$ 满足：

- 如果 $a_i = x$，则 $b_i=1$。

- 否则 $b_i = -1$。

本质上就是做一个赋值法，然后查询区间和大于 $0$ 的区间个数，使用数据结构可以做到 $O(n \log n)$，但是这个做法在分治的时候用前缀和优化可以做到 $O(1)$ 查询，所以考虑把这个过程套进分治里面。

分治只处理跨域中点 $mid$ 的区间。首先我们需要明白的一点是：可能成为绝对众数的集合怎么找？

考虑一个比较简单的想法，我们猜测 $x$ 会成为一个区间 $[l,r]$ 的绝对众数，那么一定满足 $x$ 是 $[l,mid]$ 或 $[mid+1,r]$ 这两个区间其中一个的绝对众数。

很显然这个结论成立，不成立的话 $x$ 出现次数的总和不会超过区间的一半。然后我们只需要在意 $[i,mid]$ 或 $[mid+1,i]$ 的绝对众数，这样的数总量是 $O(\log n)$ 的，原因比较显然，一个绝对众数的变化意味着有另外一个数的出现次数比它更多，集合大小自然翻一倍。

所以我们只需要分治的时候先预处理所有可能成为绝对众数的所有数所代表的集合 $S$，然后对于 $S$ 里的每一个数跑暴力做法的桶计数做法，每次对左区间里的前缀和信息做前缀和然后就能 $O(1)$ 查了。

一层带个 $\log n$ 的，总体就是 $O(n \log ^2 n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ll __int128
const int N=2e5+5,inf=1e18;
int n,a[N],b[N],col[N<<2],vis[N],ans,c[N],sum[N],len,maxn=2e5;
int calc(int l,int x){
	if(a[l]==x)return 1;
	return -1;
}
void solve(int l,int r){
	if(l==r){
		ans++;
		return;
	}int mid=(l+r)>>1;len = 0;
	for(int i = mid;i >= l;i--){
		col[a[i]]++;
		if(col[a[i]]*2>(mid-i+1)&&!vis[a[i]])vis[a[i]]=1,c[++len]=a[i];
	}
	for(int i = l;i <= mid;i++)col[a[i]]=0;
	for(int i = mid+1;i <= r;i++){
		col[a[i]]++;
		if(col[a[i]]*2>(i-mid)&&!vis[a[i]])vis[a[i]]=1,c[++len]=a[i];
	}
	for(int i = mid+1;i <= r;i++)col[a[i]]=0;
	for(int i = 1;i <= len;i++){
		int x = c[i],l1 = inf,r1 = -inf;
		sum[l]=calc(l,x);
		for(int j = l +1;j <= r;j++)sum[j]=sum[j-1]+calc(j,x);
		for(int j = l;j <= mid;j++)col[sum[j]+maxn]++,l1 = min(sum[j]+maxn,l1),r1 = max(sum[j]+maxn,r1);
		col[sum[mid]+maxn]--;col[maxn]++;l1=min(l1,maxn),r1=max(r1,maxn);
		for(int j = l1+1;j <= r1;j++)col[j]+=col[j-1];
		for(int j = mid+1;j <= r;j++)if(maxn+sum[j]-1>=l1)ans += col[min(r1,maxn+sum[j]-1)];
		for(int j = l1;j <= r1;j++)col[j]=0;col[maxn]=0;
	}
	for(int i = l;i <= r;i++)vis[a[i]]=0;
	solve(l,mid),solve(mid+1,r);
}
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i = 1;i <= n;i++)cin >> a[i],b[i]=a[i];
	sort(b+1,b+n+1),len=unique(b+1,b+n+1)-b-1;
	for(int i = 1;i <= n;i++)a[i]=lower_bound(b+1,b+len+1,a[i])-b;
	solve(1,n);cout << ans;
	return 0;
}
```
