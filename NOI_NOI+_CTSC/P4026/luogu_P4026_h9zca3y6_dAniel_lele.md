设 $v_{i,j}$ 表示第 $i$ 人拥有的 $j$ 种钞票数量。 

考虑 $dp_{x,i,j}$ 表示目前考虑到的人/面值对应状态为 $x$，第一个和第二个人分别有 $i,j$ 元的情况下最少动用多少张钞票。这样，我们也可以推出第三个人的钞票数量。

考虑转移，枚举这个人给其他两个人的该种钞票数量 $l_1,l_2$，设目前钞票的面值为 $val$。以第一个人为例，$dp_{x,i,j}+l_1+l_2\to dp_{x+1,i-(l_1+l_2)\times val,j+l_1\times val}$。

总复杂度 $O(tot^2)$ 带一定的常数，其中 $tot$ 为面值总额。

```cpp
#include <bits/stdc++.h>
#define int long long
#define s(i,j) ((i-1)*m+j)
#define add(i,j) ((i+j>=mod)?i+j-mod:i+j)
using namespace std;
int x[4];
int v[4][105],tot[4];
int atot[4],mz[6]={100,50,20,10,5,1};
int dp[1005][1005];
signed main(){
	cin>>x[1]>>x[2]>>x[3];
	for(int i=1;i<=3;i++){
		for(int j=0;j<6;j++) cin>>v[i][j];
		for(int j=0;j<6;j++) tot[i]+=mz[j]*v[i][j];
	}
	atot[1]=tot[1]-x[1]+x[3];
	atot[2]=tot[2]-x[2]+x[1];
	atot[3]=tot[3]-x[3]+x[2];
	if(atot[1]<0||atot[2]<0||atot[3]<0){
		cout<<"impossible";
		return 0;
	}
	memset(dp,1,sizeof(dp));
	dp[tot[1]][tot[2]]=0;
	for(int t=0;t<6;t++){
		for(int i=0;i<=1000;i++){
			for(int j=0;i+j<=1000;j++){
				int k=tot[1]+tot[2]+tot[3]-i-j;
				for(int l1=0;l1<=v[1][t];l1++){
					for(int l2=0;l1+l2<=v[1][t];l2++){
						if((l1+l2)*mz[t]<=i){
							dp[i-(l1+l2)*mz[t]][j+l1*mz[t]]=min(dp[i-(l1+l2)*mz[t]][j+l1*mz[t]],dp[i][j]+l1+l2);
						}
					}
				}
			}
		}
	}
	for(int t=0;t<6;t++){
		for(int j=0;j<=1000;j++){
			for(int i=0;i+j<=1000;i++){
				int k=tot[1]+tot[2]+tot[3]-i-j;
				for(int l1=0;l1<=v[2][t];l1++){
					for(int l2=0;l1+l2<=v[2][t];l2++){
						if((l1+l2)*mz[t]<=j){
							dp[i+l1*mz[t]][j-(l1+l2)*mz[t]]=min(dp[i+l1*mz[t]][j-(l1+l2)*mz[t]],dp[i][j]+l1+l2);
						}
					}
				}
			}
		}
	}
	for(int t=0;t<6;t++){
		for(int j=1000;j>=0;j--){
			for(int i=1000-j;i>=0;i--){
				int k=tot[1]+tot[2]+tot[3]-i-j;
				for(int l1=0;l1<=v[3][t];l1++){
					for(int l2=0;l1+l2<=v[3][t];l2++){
						if((l1+l2)*mz[t]<=k){
							dp[i+l1*mz[t]][j+l2*mz[t]]=min(dp[i+l1*mz[t]][j+l2*mz[t]],dp[i][j]+l1+l2);
						}
					}
				}
			}
		}
	}
	if(dp[atot[1]][atot[2]]<=1e9) cout<<dp[atot[1]][atot[2]];
	else cout<<"impossible";
	return 0;
}
```
