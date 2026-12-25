提供一种比较好想但复杂度是 $O(n\log n)$ 做法。

记当前子区间为 $b$，首先可以发现最小众数要么是 $b_l$，要么是 $1$，那么如果中间出现的 $a_i$ 都大于 $b_l$，并且 $b_r$ 大于 $b_l$ 的话，最小众数就是 $b_l$。只用考虑答案为 $b_l$ 的情况。

所以可以枚举每个 $a_i$，使它作为 $\min\{a_i\}$，可以用 st 表和二分来求出它可以作为哪个区间的 $\min\{a_i\}$。考虑左端点和右端点的取值，可以得出贡献为：

$$\sum_{j=1}^{a_i}(j-1)(i-L+1)(\sum_{k=i}^R a_k-(R-i+1)(j-1))$$

$L$ 和 $R$ 分别表示极大区间的左右端点。将上式的第二个求和用前缀和处理，再拆括号，发现得到形如 $a\sum i^2+b\sum i$，把公式套进去就好了。

瓶颈在于 $n$ 次二分，所以复杂度为 $O(n\log n)$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5,mod=998244353,inv6=166374059;
int n,a[N],st[N][22];
int pre[N];
int min_(int l,int r){
	if(l>r)return -1;
	int w=__lg(r-l+1);
	return min(st[l][w],st[r-(1<<w)+1][w]);
}
int sumi(int x){return 1ll*x*(x+1)/2%mod;}
int sumii(int x){return 1ll*x*(x+1)%mod*(2*x+1)%mod*inv6%mod;}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],st[i][0]=a[i];
	for(int i=1;i<=20;i++)for(int j=1;j<=n-(1<<i)+1;j++){
		st[j][i]=min(st[j][i-1],st[j+(1<<(i-1))][i-1]);
	}
	for(int i=1;i<=n;i++)pre[i]=(pre[i-1]+a[i])%mod;
	long long ans=0;
	for(int i=1;i<=n;i++){
		int L=1,R=i;
		while(L<R){
			int mid=(L+R)>>1;
			if(min_(mid,i-1)>=a[i])R=mid;
			else L=mid+1;
		}
		int l=i,r=n;
		while(l<r){
			int mid=(l+r+1)>>1;
			if(min_(i+1,mid)>a[i])l=mid;
			else r=mid-1;
		}
		(ans+=mod-1ll*(i-L+1)*(l-i+1)%mod*sumii(a[i]-1)%mod)%=mod;
		(ans+=1ll*(pre[l]-pre[i-1]+mod)*(i-L+1)%mod*sumi(a[i]-1)%mod)%=mod;
	} 
	cout<<(ans+(1ll*pre[n]*(pre[n]+1)/2%mod))%mod<<'\n';
}
```
