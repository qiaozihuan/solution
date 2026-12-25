题目大意：

有 $n$ 天，每天可以选择三个技能中的一个进行学习，会对这个技能增加 $a_i$的熟练度，当一天过去了，如果技能 $i$ 有 $x$ 天没有学，会对技能 $i$ 扣除 $x$ 熟练度，熟练度最低是 $0$，最大化最后的各技能熟练度之和。

解答：

我们可以设计一个dp方程为 $dp_{i,j,a,b}$ 表示第 $i$ 天学了技能 $j$，$j$ 前一个技能 $a$ 天没有学，$j$ 后面的一个技能 $b$ 天没有学，最终的熟练度之和是多少。

可以发现，这个方程很好转移。

转移如下：

```c++
int j1=a+(a!=0),j2=b+(b!=0);
dp[i][j][j1][j2]=max(dp[i][j][j1][j2],dp[i-1][j][a][b]+a[i][j]-j1-j2);
dp[i][(j+1)%3][j2][1]=max(dp[i][(j+1)%3][j2][1],dp[i-1][j][a][b]+a[i][(j+1)%3]-1-j2);
dp[i][(j+2)%3][1][j1]=max(dp[i][(j+2)%3][1][j1],dp[i-1][j][a][b]+a[i][(j+2)%3]-j1-1);
```

这样时间复杂度太大了，我们可以发现，上面的 $a$ 和 $b$ 如果太大的话可能会抵消前面的熟练度，发现其上限是 $2×\sqrt{\max a}$ 大约是 $200$ 。这样子时间复杂度就降到 $O(nV)$ 了。

记得加上滚动数组优化。

code：

```c++
#include<bits/stdc++.h>
using namespace std;
int a[1003][4],dp[2][4][500][500];

signed main(){
	int T;
	cin>>T;
	while(T--){
		int n;
		cin>>n;
		for(int i=1;i<=n+2;i++){
			for(int j=0;j<=2;j++) a[i][j]=0;
		}
		for(int i=1;i<=n;i++){
			cin>>a[i][0]>>a[i][1]>>a[i][2];
		}
		int last=0;
		memset(dp,0,sizeof dp);
		for(int i=1;i<=n;i++){
			int p=i&1;
			for(int j=0;j<=2;j++)
				for(int x=0;x<=200;x++)
					for(int y=0;y<=200;y++) dp[p][j][x][y]=0;
			for(int j=0;j<=2;j++){
				for(int x=0;x<=min(i,202);x++){
					for(int y=0;y<=min(i,202);y++){
						int j1=x+(x!=0),j2=y+(y!=0);
						dp[p][j][j1][j2]=max(dp[p][j][j1][j2],dp[last][j][x][y]+a[i][j]-j1-j2);
						dp[p][(j+1)%3][j2][1]=max(dp[p][(j+1)%3][j2][1],dp[last][j][x][y]+a[i][(j+1)%3]-1-j2);
						dp[p][(j+2)%3][1][j1]=max(dp[p][(j+2)%3][1][j1],dp[last][j][x][y]+a[i][(j+2)%3]-j1-1);
					}
				}
			}
			last=p;
		}
		
		int ans=0;
		for(int j=0;j<=2;j++){
			for(int x=0;x<=200;x++){
				for(int y=0;y<=200;y++){
					ans=max(ans,dp[n&1][j][x][y]);
				}
			}
		}
		cout<<ans<<endl;
	}
	return 0;
}
```
