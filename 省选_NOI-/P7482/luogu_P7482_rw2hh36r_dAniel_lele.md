考虑分治，在每个 $[l,r]$ 区间计算 $L\in[l,mid],R\in(mid,r]$ 的答案。

首先 $[l,mid]$ 的每个后缀和 $(mid,r]$ 的每个前缀的答案是容易计算的。

考虑到 $mid$ 和 $mid+1$ 只能选其一，我们把每个位置选/不选 $mid$ 或 $mid+1$ 的差值排序，然后贪心考虑即可。

总复杂度 $O(n\log^2n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
const int mod=1e9+7;
int a[100005],f[100005][2][2],val[100005][2],ans;
void solve(int l,int r){
	if(l==r){
		(ans+=a[l])%=mod;
		return ;
	}
	vector<pair<int,int>> vc;
	int cntl=mid-l+1,cntr=r-mid;
	for(int i=l;i<=r;i++) for(int j=0;j<2;j++) for(int k=0;k<2;k++) f[i][j][k]=-1e18;
	f[mid][0][0]=f[mid][0][1]=f[mid][1][0]=0,f[mid][1][1]=a[mid];
	for(int i=mid-1;i>=l;i--){
		for(int j=0;j<2;j++){
			f[i][j][0]=max(f[i+1][j][0],f[i+1][j][1]);
			f[i][j][1]=f[i+1][j][0]+a[i];
		}
	}
	for(int i=mid;i>=l;i--)
		val[i][0]=max(f[i][0][0],f[i][0][1]),val[i][1]=max(f[i][1][0],f[i][1][1]),(ans+=val[i][0]%mod*cntr)%=mod,vc.push_back(make_pair(val[i][1]-val[i][0],0));
	f[mid+1][0][0]=f[mid+1][0][1]=f[mid+1][1][0]=0,f[mid+1][1][1]=a[mid+1];
	for(int i=mid+2;i<=r;i++){
		for(int j=0;j<2;j++){
			f[i][j][0]=max(f[i-1][j][0],f[i-1][j][1]);
			f[i][j][1]=f[i-1][j][0]+a[i];
		}
	}
	for(int i=mid+1;i<=r;i++)
		val[i][0]=max(f[i][0][0],f[i][0][1]),val[i][1]=max(f[i][1][0],f[i][1][1]),(ans+=val[i][0]%mod*cntl)%=mod,vc.push_back(make_pair(val[i][1]-val[i][0],1));
	sort(vc.begin(),vc.end());
	reverse(vc.begin(),vc.end());
	for(auto v:vc){
		if(v.second==0) (ans+=v.first%mod*cntr)%=mod,cntl--;
		else (ans+=v.first%mod*cntl)%=mod,cntr--;
	}
	solve(l,mid),solve(mid+1,r);
}
signed main(){
	int n; cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	solve(1,n);
	cout<<ans;
	return 0;
}

```
