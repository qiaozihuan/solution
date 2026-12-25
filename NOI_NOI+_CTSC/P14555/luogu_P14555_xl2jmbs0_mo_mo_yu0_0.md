牛逼，场上会了没写完啊。

发现答案为 $n$ 减去连续段的个数。考虑最大化连续段个数。

$dp_{i,0/1}$ 表示第 $i$ 个位置为 $0/1$，并且是一个连续段的开头的答案。我们考虑转移到 $i$ 的 $j$ 是一个区间，直接线段树优化 dp 可以得到 80。常数小就过了。

线段树用不了，我们单调队列即可。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=2e5+10;

int n,s,a[N],dp[N][2],pre[N][2],b[N];
int q[2][N];

void solve(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	cin>>s;

	int ver=0,ans=n+1;

	for(int k=1;k<=s;k++){
		int l[2],r[2];
		cin>>l[0]>>r[0]>>l[1]>>r[1];
		int h[2]={1,1},t[2]={0,0};
		int nxt[2]={2,2},mn[2]={1,1};
		dp[1][0]=dp[1][1]=1;
		pre[1][0]=pre[1][1]=0;
		for(int i=2;i<=n;i++){
			for(int p=0;p<2;p++){
				int o=p^1;
				if(i>=3){
					int tmp=a[i-1]-a[i-2];
					if(tmp<l[o]||tmp>r[o])mn[p]=i-1;
				}
				while(nxt[p]<i&&a[i]-a[nxt[p]-1]>=l[p]){
					int x=nxt[p]++;
					if(dp[x][o]<0)continue;
					while(h[p]<=t[p]&&dp[q[p][t[p]]][o]<=dp[x][o])t[p]--;
					q[p][++t[p]]=x;
				}
				while(h[p]<=t[p]&&(q[p][h[p]]<mn[p]||a[i]-a[q[p][h[p]]-1]>r[p]))h[p]++;
				dp[i][p]=-1;
				pre[i][p]=0;
				if(mn[p]==1){
					dp[i][p]=2;
					pre[i][p]=1;
				}
				if(h[p]<=t[p]){
					int x=q[p][h[p]];
					if(dp[x][o]+1>dp[i][p]){
						dp[i][p]=dp[x][o]+1;
						pre[i][p]=x;
					}
				}
			}
		}
		int mx=-1,id=0,p=0;
		bool ok[2]={1,1};
		for(int i=n;i>=1;i--){
			if(i<n){
				int tmp=a[i+1]-a[i];
				for(int j=0;j<2;j++){
					if(tmp<l[j]||tmp>r[j])ok[j]=0;
				}
			}

			for(int j=0;j<2;j++){
				if(ok[j]&&dp[i][j]>mx){
					mx=dp[i][j];
					id=i;
					p=j;
				}
			}
		}
		if(mx<0||n-mx>=ans)continue;
		ans=n-mx;
		ver=k;
		int now=id,rr=n+1;
		while(now){
			for(int i=now;i<rr;i++)b[i]=p+1;
			rr=now;
			now=pre[now][p];
			p^=1;
		}
	}
	if(!ver){
		cout<<0<<'\n';
		return;
	}
	cout<<ver<<' '<<ans<<'\n';
	for(int i=1;i<=n;i++)cout<<b[i];
	cout<<'\n';
}

signed main(){
	freopen("dynasties.in","r",stdin);
	freopen("dynasties.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	solve();

	return 0;
}
```
