一个简单的写法。

首先处理掉次数超过 $n!$ 的部分，然后一直进行如下操作：

- 找到 $p$ 最长的后缀，满足这段后缀有序且长度 $l$ 的阶乘不超过 $k$，一并处理这 $l!$ 次操作。

具体地，对于这段长为 $l$ 的后缀，由于此时后缀字典序最小，因此接下来的 $l!$ 轮重排中后缀内的每个数会在每个位置均匀地出现 $(l-1)!$ 次，而对于后缀外的部分，由于位置没有改变，直接将答案加上 $l!$ 个 $p_i$ 即可。

长为 $l$ 的后缀最多被枚举 $l$ 次，因此时间复杂度为 $O(n \log^2 k)$，精细实现应该能 $O(n +\log^3 k)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

ll i,j,k,n,m,t,p[200005],res[200005],jc[66];

int main(){
	ios::sync_with_stdio(0); cin.tie(0);
	for(i=jc[0]=1;i<=15;i++)jc[i]=jc[i-1]*i;
	cin>>i>>n>>t;
	for(i=1;i<=n;i++)cin>>p[i];
	next_permutation(p+1,p+n+1);
	k=jc[min(n,15ll)];
	for(i=1;i<=n;i++)res[i]+=(t/k)*k*(n+1)/2;
	t%=k;
	while(t){
		i=n;
		while(i>1&&p[i-1]<p[i]&&jc[n+1-(i-1)]<=t)i--;
		for(j=1;j<i;j++)res[j]+=jc[n+1-i]*p[j];
		ll t1=0;
		for(j=i;j<=n;j++)t1+=p[j];
		for(j=i;j<=n;j++)res[j]+=jc[n-i]*t1;
		reverse(p+i,p+n+1);
		next_permutation(p+1,p+n+1);
		t-=jc[n+1-i];
	}
	for(i=1;i<=n;i++)cout<<res[i]<<'\n';
}
```
