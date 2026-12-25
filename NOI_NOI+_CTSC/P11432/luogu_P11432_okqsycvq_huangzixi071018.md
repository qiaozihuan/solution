# 题目大意:
需要我们在特定的时间后熄灭 $l$ 到 $r$ 盏灯，初始时在原点上。

# 思路:
有一个特别难想的做法，可以将区间拆解为两个点在 $t$ 这个时刻之前这两盏灯不能熄灭，所以可以先对它进行排序。然后设计区间 $DP$。$dp_{i,j,0/1}$ 表示除了 $i$ 和 $j$ 之间的灯是亮的其他都熄灭了且当前在区间的最左边或最右边。每一种情况都可以由 $i-1$ 和 $j+1$ 转移过来（详细转移请看代码），但是要和时间取一个最大值，因为没到时间不能熄灭。最后因为空间会爆，所以要记录上一个长度的 $dp$ 数组，来消掉一维。

# 三维代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5005;
const ll inf=LONG_LONG_MAX;
ll dp[2*N][2*N][2];
struct node{
	ll x,t;
}a[2*N];
bool cmp(node x,node y){
	if(x.x==y.x){
		return x.t<y.t;
	}
	return x.x<y.x;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	ll n,ans=inf;
	cin>>n;
	for(int i=1;i<=n;i++){
		ll l,r,t;
		cin>>l>>r>>t;
		a[i*2-1]={l,t};
		a[i*2]={r,t};
	}
	n=n*2;
	sort(a+1,a+1+n,cmp);
	for(int i=0;i<=n;i++){
		for(int j=0;j<=n;j++){
			dp[i][j][0]=inf;
			dp[i][j][1]=inf;
		}
	}
	dp[1][n][0]=max(a[1].x,a[1].t);
	dp[1][n][1]=max(a[n].x,a[n].t);
	for(int len=n;len>=1;len--){
		for(int i=1;i+len-1<=n;i++){
			int j=i+len-1;
			if(i-1>=1){
				dp[i][j][0]=min(dp[i][j][0],dp[i-1][j][0]+a[i].x-a[i-1].x);
				dp[i][j][1]=min(dp[i][j][1],dp[i-1][j][0]+a[j].x-a[i-1].x);
			}
			if(j+1<=n){
				dp[i][j][1]=min(dp[i][j][1],dp[i][j+1][1]+a[j+1].x-a[j].x);
				dp[i][j][0]=min(dp[i][j][0],dp[i][j+1][1]+a[j+1].x-a[i].x);
			}
			dp[i][j][0]=max(dp[i][j][0],a[i].t);
			dp[i][j][1]=max(dp[i][j][1],a[j].t);
			if(len==1){
				ans=min(ans,min(dp[i][j][1],dp[i][j][0]));
			}
		}
	}
	cout<<ans<<"\n";
	return 0;
}
```
# 正解代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5005;
const ll inf=LONG_LONG_MAX;
ll dp[2*N][2],p[2*N][2];
struct node{
	ll x,t;
}a[2*N];
bool cmp(node x,node y){
	if(x.x==y.x){
		return x.t<y.t;
	}
	return x.x<y.x;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	ll n,ans=inf;
	cin>>n;
	for(int i=1;i<=n;i++){
		ll l,r,t;
		cin>>l>>r>>t;
		a[i*2-1]={l,t};
		a[i*2]={r,t};
	}
	n=n*2;
	sort(a+1,a+1+n,cmp);
	for(int i=0;i<=n;i++){
		for(int j=0;j<=n;j++){
			dp[i][0]=inf;
			dp[i][1]=inf;
		}
	}
	dp[1][0]=max(a[1].x,a[1].t);
	dp[1][1]=max(a[n].x,a[n].t);
	for(int len=n;len>=1;len--){
		for(int i=1;i+len-1<=n;i++){
			int j=i+len-1;
			if(i-1>=1){
				dp[i][0]=min(dp[i][0],p[i-1][0]+a[i].x-a[i-1].x);
				dp[i][1]=min(dp[i][1],p[i-1][0]+a[j].x-a[i-1].x);
			}
			if(j+1<=n){
				dp[i][1]=min(dp[i][1],p[i][1]+a[j+1].x-a[j].x);
				dp[i][0]=min(dp[i][0],p[i][1]+a[j+1].x-a[i].x);
			}
			dp[i][0]=max(dp[i][0],a[i].t);
			dp[i][1]=max(dp[i][1],a[j].t);
			if(len==1){
				ans=min(ans,min(dp[i][1],dp[i][0]));
			}
		}
		for(int i=1;i<=n;i++){
			p[i][0]=dp[i][0];
			p[i][1]=dp[i][1];
			dp[i][0]=inf;
			dp[i][1]=inf;
		}
	}
	cout<<ans<<"\n";
	return 0;
}
```
