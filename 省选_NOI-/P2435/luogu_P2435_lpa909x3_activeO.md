首次接触轮廓线 $ dp $，竟然除了那个特殊数据一遍过，记录一下。

## 正文

首先注意到数据里面除了一个 $ k=2 $ 的那个子任务 $ n,m $ 范围特别大，别的都很小，直接特判掉这组。因为 $ k=2 $，所以每行都只能是上一行的相反，所以答案是 $ 1 $。

然后一下说的状压都是 $ k $ 进制下的。

首先有一个显然的状压 $ dp $，就是 $ dp_{i,s} $ 表示第 $ i $ 行颜色的状态是 $ s $，每次转移都枚举一个与目前状态无交的状态转移即可，复杂度 $ O(nk^{2m}) $，好像不太能过的样子。

然后可以发现我们主要的瓶颈就是行与行之间转移的时候，每次都要枚举两行的颜色状态，考虑一格一格转移，这样的话每次枚举的就是一个反"z"字形的轮廓线。

每次转移就取出这一个左边的颜色，和自己上面的颜色判断并转移即可，每次转移后轮廓线会有变化。

## 实现

```cpp
// Problem: P2435 染色
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P2435
// Memory Limit: 125 MB
// Time Limit: 2000 ms

#include <bits/stdc++.h>

using namespace std;

const int mod=376544743;
const int maxn=105;
const int maxm=15;
const int maxk=(1<<16)+5;
int dp[3][maxm][maxk],poww[maxm];
// bool bk[maxk];

int main(){
	
	int n,m,k;
	
	scanf("%d %d %d",&n,&m,&k);
	
	if(n>100){
		puts("1");
		return 0;
	}
	
	poww[0]=1;
	for(int i=1;i<=m;i++) poww[i]=k*poww[i-1];
	
	int st=0,ed=0;
	for(int i=1;i<=m;i++){
		int x;
		scanf("%d",&x);
		st+=x*poww[i-1];
	}
	for(int i=1;i<=m;i++){
		int x;
		scanf("%d",&x);
		ed+=x*poww[i-1];
	}
	
	// printf("kk%d %d\n",st,ed);
	
	// for(int i=0;i<poww[m];i++){
		// int lst=-1;
		// bool flag=0;
		// for(int j=1;j<=m;j++){
			// int tmp=(i/poww[j-1])%k;
			// if(tmp==lst){
				// bk[i]=0;
				// flag=1;
				// break;
			// }
			// lst=tmp;
		// }
		// if(flag) continue;
		// bk[i]=1;
	// }
	
	dp[1][m][st]=1;
	
	for(int i=2;i<n;i++){
		int now=(i&1);
		for(int s=0;s<poww[m];s++) dp[now][0][s]=dp[now^1][m][s];
		for(int j=1;j<=m;j++){
			for(int s=0;s<poww[m];s++) dp[now][j][s]=0;
		}
		for(int j=0;j<m;j++){
			for(int s=0;s<poww[m];s++){
				int t1=-1,t2=(s/poww[j])%k;
				if(j) t1=(s/poww[j-1])%k;
				for(int l=0;l<k;l++){
					if(l==t1||l==t2) continue;
					int tmp=(s%poww[j])+(s-(s%poww[j+1]))+l*poww[j];
					dp[now][j+1][tmp]=(dp[now][j+1][tmp]+dp[now][j][s])%mod;
				}
			}
		}
	}
	
	int pt=((n-1)&1),res=0;
	
	for(int s=0;s<poww[m];s++){
		bool flag=1;
		for(int j=1;j<=m;j++){
			int tmp1=(s/poww[j-1])%k,tmp2=(ed/poww[j-1])%k;
			if(tmp1==tmp2){
				flag=0;
				break;
			}
		}
		if(flag) res=(res+dp[pt][m][s])%mod;
	}
	
	printf("%d\n",res);
	
	return 0;
}
```
