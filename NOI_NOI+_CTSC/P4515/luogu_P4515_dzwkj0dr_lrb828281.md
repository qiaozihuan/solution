似乎题解区没有这种做法（？

容易想到只需算出每一块面积，子集容斥即可

code:
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,x[15],y[15],r[15];
int nx,ny,nr;
long long ans,dp[1<<15];
int main(){
	cin>>n;
	for(int i=0;i<n;i++)cin>>x[i]>>y[i]>>r[i];
	for(int i=1;i<(1<<n);i++){
		nx=ny=0,nr=4000000;
		for(int j=0;j<n;j++)
			if(i&(1<<j)){
				nr=max(0,min(nx+ny+nr,x[j]+y[j]+r[j])-max(nx,x[j])-max(ny,y[j]));
				nx=max(nx,x[j]);
				ny=max(ny,y[j]);
			}
		dp[i]=1ll*nr*nr;
	}
	for(int i=(1<<n)-1;i>=0;i--)
		for(int j=i+1;j<(1<<n);j++){
			if((j&i)!=i)continue;
			dp[i]-=dp[j];
		}
	for(int i=0;i<(1<<n);i++)
		if(__builtin_popcount(i)&1)ans+=dp[i];
	if(ans&1)cout<<ans/2<<".5";
	else cout<<ans/2<<".0";
	return 0;
}
```
