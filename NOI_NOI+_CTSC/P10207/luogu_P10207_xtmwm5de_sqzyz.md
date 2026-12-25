先找找有没有贪心策略，由于拿到球后速度减慢，因此如果多次经过一个球，一定是最后一次经过的时候拿。

那么第一次拿到球一定是第一个或者最后一个，并且任意时刻没拿到球的区间是连续的。

由此不难想到维护没拿的球的区间，考虑区间 dp 。

状态里先设上区间端点是显然的，由于转移时候肯定要计算距离，所以要记录位置，那么就记录一维表示当前在区间左端点还是右端点。

最后统计答案时候需要计算从起点到第一个球的距离，再加一维表示第一个取的是第一个球还是最后一个球。

就有 $f_{l,r,0/1,0/1}$ 表示当前 $[l,r]$ 区间的求没取，在区间的左/右端点，第一个取的是第一个/最后一个球，由于只有有球的位置需要记录，这里的端点是指球的编号（按位置排序后）。

那么区间 $[l,r]$ 由区间 $[l-1,r]$ 和区间 $[l,r+1]$ 转移。

虽然数据范围很大，但是球的数量最多只能有不到 1000，否则时间一定会超过时间的范围。

那么 $O(n^2)$ 的时间复杂度足以通过。

最后统计答案的时候可以二分找到距离终点最近的位置，加上该位置到终点的消耗并在多个位置的答案中取最小值。

代码：
```
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=5e5+10;
const int M=1050;
int Q,n,L,s,t,T;
int sum[N],x[N]; 
int f[M][M][2][2];
signed main(){
	cin>>n>>L;
	for(int i=1;i<=n;i++)cin>>x[i],sum[x[i]]++;
	for(int i=1;i<=L;i++)sum[i]+=sum[i-1];
	sort(x+1,x+1+n);
	n=unique(x+1,x+1+n)-x-1;
	cin>>Q;
	if(n>=1000){
		while(Q--){
			cout<<"No"<<endl;
		}
		return 0;
	}
	memset(f,0x3f,sizeof(f));
	f[1][n][0][0]=f[1][n][1][1]=0;
	for(int len=n-1;len>=1;len--){
		for(int l=1;l+len-1<=n;l++){
			int r=l+len-1;
			int s=sum[x[l]-1]+sum[L]-sum[x[r]];
			f[l][r][0][0]=min(f[l-1][r][0][0]+(s+1)*(x[l]-x[l-1]),f[l][r+1][0][1]+(s+1)*(x[r+1]-x[l]));
			f[l][r][0][1]=min(f[l-1][r][0][0]+(s+1)*(x[r]-x[l-1]),f[l][r+1][0][1]+(s+1)*(x[r+1]-x[r]));
			f[l][r][1][0]=min(f[l-1][r][1][0]+(s+1)*(x[l]-x[l-1]),f[l][r+1][1][1]+(s+1)*(x[r+1]-x[l]));
			f[l][r][1][1]=min(f[l-1][r][1][0]+(s+1)*(x[r]-x[l-1]),f[l][r+1][1][1]+(s+1)*(x[r+1]-x[r]));	
		}
	}
	while(Q--){
		cin>>s>>t>>T;
		int ans=0x3f3f3f3f;
		if(x[n]>=t){
			int p=lower_bound(x+1,x+1+n,t)-x;
			ans=min(ans,f[p][p][0][0]+(sum[L]+1)*abs(x[p]-t)+abs(s-x[1]));
			ans=min(ans,f[p][p][1][0]+(sum[L]+1)*abs(x[p]-t)+abs(s-x[n]));		
		}
		if(x[1]<=t){
			int p=upper_bound(x+1,x+1+n,t)-x-1;
			ans=min(ans,f[p][p][0][0]+(sum[L]+1)*abs(x[p]-t)+abs(s-x[1]));
			ans=min(ans,f[p][p][1][0]+(sum[L]+1)*abs(x[p]-t)+abs(s-x[n]));
		}
		ans+=sum[L];
		if(ans>T)cout<<"No"<<endl;
		else cout<<"Yes"<<endl;
	}
	return 0;
}
```
