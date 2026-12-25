如果我们最终序列总是小于 $2^{13}$，我们设 $dp_{i,j}$ 表示第 $i$ 个数变成了 $j$，并且 $i$ 到 $n$ 单调不降的最小代价。

然后随便优化转移就是 $O(nV)$。

然而事与愿违，我们在获得 $35$ 分成功发现序列可能大于 $2^{13}$，具体的，我们操作最后一个数，在 $2^{114514}$ 位添加 $1$，然后操作倒数第二个数干掉前缀，这样就只有最后一个数有这一位，自然最大，并且可以对前面没啥影响。

我们考虑如果操作，怎么最优。我们每个修改的数都连带着一段需要保证只考虑 $2^{13}$ 以内的位是单调不降，因为更高位肯定相同。

考虑向前时又要操作一个数，这时候这个数发现可以不必须影响 $2^{13}$ 情况下干掉上一个的最高位，然后新添加一个低一些的最高位，追求这一段一定都比后面那段小。

于是我们设 $dp_i$ 表示 $i$ 开始的后缀的答案，容易发现上面这些发生必须有最后一个数操作。

转移就是寻找 $i$ 之后第一个修改的位置 $j$，然后需要保证 $i$ 到 $j$ 仅考虑 $2^{13}$ 内位置足以通过都异或一个数来单调不降。

然后就可以由 $dp_{j+1}$ 转移了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a[5009];
int b[5009];
int dp[10009];
int mi[10009];
int d[10009];
void _main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n;i++){
		cin>>b[i];
	}
	int v;
	v=(1ll<<13);
	for(int i=0;i<v;i++){
		dp[i]=0;
	}
	for(int i=n;i>=1;i--){
		for(int i=0;i<v;i++){
			d[i]=1e18,mi[i]=1e18;
		}
		for(int j=0;j<v;j++){
			int z;
			if(i==n){
				z=a[i];
			}else
			z=a[i]^j^a[i+1];
			if(z<=j){
				d[z]=min(dp[j],d[z]);
			}
			mi[j]=min(mi[j],dp[j]);
		}
		for(int i=v-2;i>=0;i--){
			mi[i]=min(mi[i],mi[i+1]);
		}
		for(int j=0;j<v;j++){
			dp[j]=min(d[j],mi[j]+b[i]);
		}
	}
	int ans;
	ans=1e18;
	for(int i=0;i<v;i++){
		ans=min(ans,dp[i]);
	}
	dp[n+1]=0;
	for(int i=n;i>=1;i--){
		dp[i]=dp[i+1]+b[i];
		int q,x;
		q=x=0;
		for(int j=i+1;j<=n;j++){
			int z;
			z=(a[j]^a[j-1]);
			z=(1ll<<__lg(z));
			if(q&z){
				if((a[j]&z)^(x&z)){
					break;
				}
			}else{
				q|=z;
				x|=(a[j]&z);
			}
			dp[i]=min(dp[i],dp[j+1]+b[j]);
		}
	}
	ans=min(ans,dp[1]);
	cout<<ans<<endl;
}
signed main(){
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
