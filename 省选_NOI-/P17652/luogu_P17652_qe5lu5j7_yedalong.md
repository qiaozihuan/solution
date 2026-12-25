简单题。

首先，发现关键性质后，这道题目就画风突变了。

关键性质：回声者会呼喊只有可能是收到了歌者的呼喊。

理由是三角形任意两边之和大于第三边。

就算不成三角形也是同时到达，那也可以看作是歌者的呼喊。

所以我们可以枚举歌者 $i$。

然后，我们可以先假设所有昆虫都是回声者。

算出每名昆虫的声音到达原点的时间。

然后可以根据时间的前后排序一下，然后把用时一样的塞进一个桶里（这里需要注意 `double` 的精度问题）。

假设有 $K$ 个不一样的时间节点。

接下来就是要把 $k$ 个时刻对应到 $K$ 个时间节点里就可以了。

容易发现，这是简单 dp，设 $dp_{i,j}$ 表示枚举到第 $i$ 个时间节点，然后到第 $j$ 个时刻，可以从 $dp_{i-1,j-1}$ 和 $dp_{i-1,j}$ 转移过来。

转移简单，自己想。

时间复杂度 $O(n^2\log n+n^2k)$。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1005,mod=1e9+7;
const double eps=1e-9;
int T,n,k,x[N],y[N],c[N],d[N],dp[N][15],C[N][N],idx,ans,sum1,sum2;
double a[N];
double dist(int x,int y,int xx,int yy){return sqrt((x-xx)*(x-xx)+(y-yy)*(y-yy));}
signed main(){
//	freopen("big2.in","r",stdin);
//	freopen("my.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	C[0][0]=1,a[0]=-1e9;
	for(int i = 1;i<=N-5;i++){
		C[i][0]=1;
		for(int j = 1;j<=i;j++)
			C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
	while(T--){
		cin>>n>>k,ans=sum1=sum2=0;
		for(int i = 1;i<=n;i++) cin>>x[i];
		for(int i = 1;i<=n;i++) cin>>y[i];
		for(int i = 1;i<=k;i++) cin>>c[i]; 
//		sort(x+1,x+1+n,[](int a,int b){return abs(a)<abs(b);});
//		for(int i = 1;i<=n;i++){
//			if(x[i]>0) sum1++,(ans+=C[n-sum1][k-1])%=mod;
//			else sum2++,(ans+=C[n-sum2][k-1])%=mod;
//		}
//		cout<<ans<<'\n';
//		continue;
		for(int i = 1;i<=n;i++){
			idx=0;
			for(int j = 1;j<=n;j++)
				a[j]=dist(x[i],y[i],x[j],y[j])+dist(x[j],y[j],0,0);
			sort(a+1,a+1+n);
			for(int j = 1;j<=n;j++) if(abs(a[j]-a[j-1])<=eps) d[idx]++;else d[++idx]=1;
			for(int i = 0;i<=idx;i++) for(int j = 0;j<=k;j++) dp[i][j]=0;
			dp[1][1]=1;
//			for(int i = 1;i<=idx;i++) cout<<d[i]<<' ';cout<<'\n';
//			for(int i = 1;i<=idx;i++) cout<<a[i]<<' ';cout<<'\n';
			for(int i = 2;i<=idx;i++)
				for(int j = 1;j<=k;j++)
					if(!dp[i][j])
						dp[i][j]=(dp[i-1][j-1]*C[d[i]][c[j]]+dp[i-1][j])%mod;
//			for(int i = 1;i<=idx;i++){
//				for(int j = 1;j<=k;j++) cout<<dp[i][j]<<' ';
//				cout<<'\n';
//			}
			(ans+=dp[idx][k])%=mod;
		}
		cout<<ans<<'\n';
	}
	return 0;
}
