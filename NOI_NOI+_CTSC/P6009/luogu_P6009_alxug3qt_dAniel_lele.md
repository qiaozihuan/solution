值域较小，考虑离线猫树分治。

每次分治取 $mid$ 后分别往两边计算选出一些位置使得其形成值域在 $[1,t]$ 或 $[t,k]$ 之间的不下降子序列。可以使用动态规划算出方案数。计算过程中记录 $f_{i,j,l}$ 表示看到 $i$ 位置，值域在 $[j,l]$ 中间，最后 $dp_{i,j}=\sum_{l=1}^jf_{i,l,j}$ 即可。（这里以左边为例，右边是镜像的）

每次询问时，只需要枚举左边和右边分别到多少或者只在一边的情况即可。也就是说 $ans=\sum_{i=1}^k\sum_{j=i}^kdp_{l,i}dp_{r,j}+\sum_{i=1}^kdp_{l,i}+\sum_{i=1}^kdp_{r,i}$。前缀和优化即可做到 $O(k^2n\log n+kq)$。具体细节可以见代码。

```cpp
#include <bits/stdc++.h>
#define mid ((l+r)>>1)
#define int long long 
using namespace std;
const int mod=1e9+7;;
int ans[200005];
struct qry{
	int l,r,pos;
}q[200005],tq[200005];
int a[50005];
int dp[50005][22][22],cnt[50005][22],tot[50005];
void solve(int l,int r,int ql,int qr){
	if(ql>qr) return ;
	if(l==r){
		for(int i=ql;i<=qr;i++){
			ans[q[i].pos]=1;
		}
		return ;
	}
//	cout<<l<<" "<<r<<" "<<ql<<" "<<qr<<"\n";
	for(int i=l;i<=r;i++) memset(dp[i],0,sizeof(dp[i])),memset(cnt[i],0,sizeof(cnt[i])),tot[i]=0;
	for(int i=mid;i>=l;i--){
		if(i!=mid)
		for(int k=0;k<=21;k++){
			for(int j=0;j<=21;j++) dp[i][k][j]=dp[i+1][k][j];
			for(int j=a[i];j<=21;j++) (dp[i][k][a[i]]+=dp[i+1][k][j])%=mod;
		}
		dp[i][a[i]][a[i]]++;
		for(int k=0;k<=21;k++){
			for(int j=0;j<=k;j++) (cnt[i][k]+=dp[i][k][j])%=mod;
			if(k!=0) (cnt[i][k]+=cnt[i][k-1])%=mod;
		}
	}
	for(int i=mid+1;i<=r;i++){
		if(i!=mid+1)
		for(int k=0;k<=21;k++){
			for(int j=0;j<=21;j++) dp[i][k][j]=dp[i-1][k][j];
			for(int j=a[i];j>=0;j--) (dp[i][k][a[i]]+=dp[i-1][k][j])%=mod;
		}
		dp[i][a[i]][a[i]]++;
		for(int k=0;k<=21;k++){
			for(int j=k;j<=21;j++) (cnt[i][k]+=dp[i][k][j])%=mod;
			(tot[i]+=cnt[i][k])%=mod;
		}
	}
	int it1=ql-1,it2=qr+1;
	for(int i=ql;i<=qr;i++){
		if(q[i].l<=mid&&q[i].r>mid){
			int tmp=0;
			for(int j=0;j<=21;j++){
				(tmp+=cnt[q[i].l][j]*cnt[q[i].r][j])%=mod;
			}
			(tmp+=cnt[q[i].l][21]+tot[q[i].r])%=mod;
			ans[q[i].pos]=tmp;
		}
		else if(q[i].r<=mid) tq[++it1]=q[i];
		else if(q[i].l>mid) tq[--it2]=q[i];
	}
	for(int i=ql;i<=it1;i++) q[i]=tq[i];
	solve(l,mid,ql,it1);
	for(int i=qr;i>=it2;i--) q[i]=tq[i];
	solve(mid+1,r,it2,qr);
}
signed main(){
	int n,k; cin>>n>>k;
	for(int i=1;i<=n;i++) cin>>a[i];
	int m; cin>>m;
	for(int i=1;i<=m;i++){
		cin>>q[i].l>>q[i].r;
		q[i].pos=i;
	}
	solve(1,n,1,m);
	for(int i=1;i<=m;i++) cout<<ans[i]+1<<"\n";
	return 0;
}
```
