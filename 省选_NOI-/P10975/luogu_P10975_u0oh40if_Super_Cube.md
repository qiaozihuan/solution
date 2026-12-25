# Solution

设 $dp_{i,j}$ 表示第 $i$ 行突起处集合为 $j$ 的方案数。转移为 $dp_{i,j}=\displaystyle\sum_{f(k,j)} dp_{i-1,k}$，其中 $f(j,i)$ 表示若上一行突起状态为 $j$，当前行突起状态为 $i$ 是否符合条件。若 $j\cap i=\varnothing$ 且 $j\cup i$ 没有连续奇数个 $0$ 则 $f(j,i)=1$。初始化 $dp_{1,i}=f(0,i)$，答案为 $dp_{n,0}$。

# Code

```cpp
#include<stdio.h>
int n,m;
inline bool check(int j,int i){
	if(i&j)return false;
    i|=j;
	static int c;c=0;
	for(int k=0;k<m;++k){
		if(i>>k&1){
			if(c&1)return false;
			c=0;
		}else ++c;
	}
	return !(c&1);
}
long long dp[12][2048];
int main(){
	while(scanf("%d%d",&n,&m)){
		if(!n&&!m)break;
		for(int i=(1<<m)-1;~i;--i)
			dp[1][i]=check(0,i);
		for(int i=2;i<=n;++i)
			for(int j=(1<<m)-1;~j;--j){
				dp[i][j]=0;
				for(int k=(1<<m)-1;~k;--k)
					if(check(k,j))dp[i][j]+=dp[i-1][k];
			}
		printf("%lld\n",dp[n][0]);
	}
	return 0;
}
```
