感觉不是很难，花了40min想而已，但却调了5h。

# Solution
首先，这个问题显然要从 $1$ 到 $n$ 递推，于是考虑dp。

这有一个经典的思路，令 $dp_{i,j,k}$ 为第一个技能最后一次练习为 $i$，其他两个分别为 $j$ 和 $k$。注意到枚举到第 $i$ 个时，必然有一个技能被练习，于是优化成 $dp_{j,k,l}$，$l=0,1,2$，表示第 $l$ 个技能当次被练习。转移需要枚举每一个状态，然后选择一个技能练习更新到下一个状态。这样是 $O(n^3)$ 的。

现在考虑优化，我们发现这个状态转移已经很优了，所以应该找到一些这题独有的、更深层次的性质。

注意到如果一个技能熟练度非 $0$ 且触发“熟练度不小于 $0$ ”的机制时，必然是不优的，因为可以把这个技能前面的点数全部放到其他技能上。意味着一旦练习就再不能让其降为 $0$（暂不考虑 $a_i=0$的情况），这样，缺练的代价可以直接加到总价值里。

进一步地，如果一个技能至少 $200$ 天没练，必然可以选取其中点，改变决策，令缺练代价减半，而至多亏损 $a_{i,j}-a_{i,k}≤10000$。这显然更优。

于是只需更新 $i-j<200$ 的 $j$ 即可。

# Code
这里为了方便转移，改了一下状态定义：$dp_{j,k,l}$ 为第 $l$ 个技能上次练习，其余两个分别有 $j,k$ 天没练。剩下一维是滚动数组。

注意 $j,k$ 的有序性。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=207,S=1e3+7,inf=1e9+7;
int T,n,m,dp[2][N][N][3],a[S][3],c,ans;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n,c=0;
		for(int i=1;i<=n;i++){
			cin>>a[i][0]>>a[i][1]>>a[i][2];
			for(int j=0;j<N-1&&j<=i;j++){
				for(int k=0;k<N-1&&k<=i;k++){
					for(int l=0;l<3;l++){
						int la=dp[c^1][j][k][l],d=(l==2?0:l+1);
						int pos=(k?k+1:0),pos_=(j?j+1:0);
						dp[c][pos][1][d]=max(dp[c][pos][1][d],
						la-1-pos+a[i][d]);
						dp[c][1][pos_][3^l^d]=max(dp[c][1][pos_][3^l^d],
						la-1-pos_+a[i][3^l^d]);
						dp[c][pos_][pos][l]=max(dp[c][pos_][pos][l],
						la-pos-pos_+a[i][l]);
						dp[c^1][j][k][l]=0;
					}
				}
			}
			c^=1;
		}
		c^=1;
		for(int i=0;i<N&&i<=n;i++){
			for(int j=0;j<N&&j<=n;j++){
				for(int l=0;l<3;l++){
					ans=max(ans,dp[c][i][j][l]);
					dp[c][i][j][l]=0;
				}
			}
		}
		cout<<ans<<'\n',ans=0;
	}
	return 0;
}
```
