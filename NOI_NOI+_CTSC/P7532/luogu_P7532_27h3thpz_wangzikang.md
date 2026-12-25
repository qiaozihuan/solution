超级简单题。

你考虑每一行上的一段一定是连续的区间，为了使每一列也满足这个条件，区间左端点一定是先减后增，右端点一定先增后减，其实就是凸多边形的形状。

然后我们直接设状态就是区间和现在左右端点是不是递增的，进行 dp 然后上个二位前缀和即可。
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int mod=1e9+7;
#define xxx const int mid=(l+r)>>1 
int dp[2][160][160][2][2],n,m,a[160][160],qzh[160][160],hzh[160][160][2][2];
int getsum(int is1,int is2,int a,int c,int b,int d){
	return hzh[c][d][is1][is2]-hzh[a-1][d][is1][is2]-hzh[c][b-1][is1][is2]+hzh[a-1][b-1][is1][is2]+mod+mod;
}
void sovle(){
	cin>>n;
	for(int i=1;i<=n;++i){
		for(int j=1;j<=n;++j){
			char c;
			cin>>c;
			a[i][j]=(c=='G');
			qzh[i][j]=qzh[i][j-1]+a[i][j];
		}
	}
	int ans=0;
	for(int TTT=1;TTT<=n;++TTT){
		auto f=dp[TTT&1],g=dp[(TTT&1)^1];
		memset(hzh,0,sizeof hzh);
		for(int i=1;i<=n;++i){
			for(int j=1;j<=n;++j){
				hzh[i][j][0][0]=hzh[i][j-1][0][0]+hzh[i-1][j][0][0]-hzh[i-1][j-1][0][0]+g[i][j][0][0]+mod;
				hzh[i][j][0][1]=hzh[i][j-1][0][1]+hzh[i-1][j][0][1]-hzh[i-1][j-1][0][1]+g[i][j][0][1]+mod;
				hzh[i][j][1][0]=hzh[i][j-1][1][0]+hzh[i-1][j][1][0]-hzh[i-1][j-1][1][0]+g[i][j][1][0]+mod;
				hzh[i][j][1][1]=hzh[i][j-1][1][1]+hzh[i-1][j][1][1]-hzh[i-1][j-1][1][1]+g[i][j][1][1]+mod;
			}
		}
		memset(dp,0,sizeof dp);
		for(int l=1;l<=n;++l){
			for(int r=l;r<=n;++r){
				if(qzh[TTT][r]-qzh[TTT][l-1]==r-l+1){
					f[l][r][0][0]++;
					f[l][r][0][0]+=getsum(0,0,l,r,l,r);
					f[l][r][0][1]+=getsum(0,1,l,r,r,n);
					f[l][r][1][0]+=getsum(1,0,1,l,l,r);
					f[l][r][1][1]+=getsum(1,1,1,l,r,n);
					f[l][r][0][1]+=getsum(0,0,l,r,r+1,n);
					f[l][r][1][1]+=getsum(1,0,1,l,r+1,n);
					f[l][r][1][0]+=getsum(0,0,1,l-1,l,r);
					f[l][r][1][1]+=getsum(0,1,1,l-1,r,n);
					f[l][r][1][1]+=getsum(0,0,1,l-1,r+1,n);
				}
			}
		}
		for(int i=1;i<=n;++i){
			for(int j=i;j<=n;++j){
				ans+=(f[i][j][0][0]%=mod)+(f[i][j][0][1]%=mod)+(f[i][j][1][0]%=mod)+(f[i][j][1][1]%=mod);
			}
		}
		ans%=mod;
	}
	cout<<ans;
}
signed main(){
	// freopen("subsets.in","r",stdin);
	// freopen("subsets.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0);
	int T=1;
	// cin>>T;
	while(T--)sovle();
	return 0;
}
//
```
