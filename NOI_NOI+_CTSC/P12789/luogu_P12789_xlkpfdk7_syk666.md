这一题最难处理的部分是，删完若干个区间，**合并**之后继续可以删除，一般的区间 dp 无法处理这样的问题。

**性质一**：考虑一个区间能删 $m$ 次，其中 $ \sum a_i \equiv k\times r (\bmod ~d) $，假如最小的满足是 $k_{min}$，而我们现在 $m > k_{min}$，那么我们一定可以用 $k_{min}$ 次删除完。

证明：考虑把删前 $k-1$ 次，剩下的区间作为第 $k$ 次删除。

那么，我们肯定想一个区间删除的次数**越多越好**，因为意味着更多的“机动”空间，于是求 $cnt_{l,r}$ 表示区间 $[l,r]$ 最多能删除多少次。

回过头来，我们重新审视这个问题，删完若干区间后，合并再删除一次，这一定恰好对应一个区间**全部**删除完。

那么只需要在加上一个传统区间 dp 加上这个转移即可，如果 $ \sum a_i \equiv k\times r (\bmod ~d) $，我们删除的次数 $ \ge k$ 次（根据性质一），一定便存在一种方法，把这个区间全部删完。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int N=505;
int n,d,ys;
long long a[N],sum[N];
long long dp[N][N],cnt[N][N];

unordered_map<int,int> mp;

void solve(){
	cin>>n>>d>>ys;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		sum[i]=sum[i-1]+a[i];
	}
	for(int i=1,tmp=0;i<=n;i++){
		tmp+=ys;
		tmp%=d;
		if(mp.find(tmp)==mp.end()) mp[tmp]=i;
	}
	
	for(int i=1;i<=n;i++){
		if(a[i]%d==ys){
			dp[i][i]=(a[i]-ys)/d;
			cnt[i][i]=1;
		}
	}
	
	for(int len=2;len<=n;len++){
		for(int l=1,r=len;r<=n;l++,r++){
			
			int maxx=0;
			for(int k=l;k<r;k++){
				dp[l][r]=max(dp[l][r],dp[l][k]+dp[k+1][r]);
				maxx=max(maxx,cnt[l][k]+cnt[k+1][r]);
			}
			int Sum=(sum[r]-sum[l-1])%d;
			if(mp.find(Sum)!=mp.end()&&mp[Sum]==maxx+1) maxx++;
			
			cnt[l][r]=maxx;
			if(mp.find(Sum)!=mp.end()&&maxx>=mp[Sum]) 
				dp[l][r]=max(dp[l][r],(sum[r]-sum[l-1]-mp[Sum]*ys)/d);
			
		}
	}
	
	cout<<dp[1][n]<<endl;
	
}
signed main(){
	int T=1;
//    scanf("%d",&T);
	while(T--) solve();
	return 0;
}

```
