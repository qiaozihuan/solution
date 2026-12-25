我们先分析有啥性质。

每个 $x$ 只会选择一遍，不然就可以合并。我们发现，考虑选择的点集，我们将其看作分段点，每一段异或的值相同。我们可以用前缀异或构造出来。

因为 $y$ 没有上限，所以第 $i$ 段我们可以异或一个 $2^{10000000+i}$，这样肯定段和段之间有序。我们发现不是很对，因为最后一段有可能没有异或，也就是没选 $b_n$ 导致的。

那么我们就可以想到去分类讨论，讨论是否选择 $b_n$。

第一种我们选择 $b_n$，我们直接 $dp_{i,j}$ 表示前 $i$ 个目前以 $j$ 结尾。一个是不分段，这样我们需要保证异或值相同，枚举即可。另一个是分段，我们不需要保证有序，取 $\min$ 即可。时间复杂度是 $\mathcal O(NV)$ 的。

第二种是不选嘛，此时发现为了有序，我们所有位置肯定不超过 $b_n$，也就是我们的 $y$ 只能取 $2^{13}$ 以内的。枚举一下，前缀最小值 dp 即可。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

namespace Firefly{

	int n;const int N=10010;
	const int V=13;
	int a[N],b[N];
	int dp[N],nxtdp[N],premin[N];
	bool fl[N];
	void main(){
		cin>>n;
		for(int i=1;i<=n;i++)cin>>a[i];
		for(int i=1;i<=n;i++)cin>>b[i];
		bool sorted=1;
		for(int i=1;i<n;i++)sorted&=(a[i]<=a[i+1]);
		int fst=n;
		while(fst>1&&a[fst-1]<=a[fst])--fst;
		if(sorted){
			cout<<0<<'\n';
			return;
		}
		for(int i=0;i<(1<<13);i++)dp[i]=0;
		int ans=0x3f3f3f3f3f3f3f3f;
		if(fst==2)ans=min(ans,b[1]);
		for(int i=2;i<n;i++){
			for(int j=0;j<(1<<13);j++)
			if(j>=(a[i-1]^a[i]^j))nxtdp[j]=dp[a[i-1]^a[i]^j];
			else nxtdp[j]=0x3f3f3f3f3f3f3f3f;
			premin[0]=dp[0];
			for(int j=1;j<(1<<13);j++)premin[j]=min(premin[j-1],dp[j]);
			for(int j=0;j<(1<<13);j++)nxtdp[j]=min(nxtdp[j],premin[j]+b[i-1]);
			for(int j=0;j<(1<<13);j++){
				dp[j]=nxtdp[j];
				if(i+1>=fst&&j<=a[i+1])ans=min(ans,dp[j]+b[i]);
			}
		}
		for(int i=0;i<(1<<13);i++)dp[i]=0;
		for(int i=2;i<=n;i++){
			for(int j=0;j<(1<<13);j++)
			if(j>=(a[i-1]^a[i]^j))nxtdp[j]=dp[a[i-1]^a[i]^j];
			else nxtdp[j]=0x3f3f3f3f3f3f3f3f;
			int minx=0x3f3f3f3f3f3f3f3f;
			for(int j=0;j<(1<<13);j++)minx=min(minx,dp[j]);
			for(int j=0;j<(1<<13);j++)nxtdp[j]=min(nxtdp[j],minx+b[i-1]);
			for(int j=0;j<(1<<13);j++)dp[j]=nxtdp[j];
		}
		for(int j=0;j<(1<<13);j++)ans=min(ans,dp[j]+b[n]);
		cout<<ans<<'\n';
	}
}
signed main(){
	freopen("rockets.in","r",stdin);
	freopen("rockets.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T;cin>>T;while(T--)
	Firefly::main();
	return 0;
}
/*
We rise together as our destiny unfolds
We face the darkness and our trials are yet untold
Through the shadows of despair
Oh in silence hopes we share
To chase our dreams that we've declared
We glimpse through our eyes
Yet fools blind our sights
Can't make what they say
We'll find our way we'll find our way
Heads up The wheels are spinning
Across the plains in valleys deep
To dawn the wheels that sing
An unending dream
Heads up the tracks are running
Across the plains where shadows hide
We run we stride
*/
```
