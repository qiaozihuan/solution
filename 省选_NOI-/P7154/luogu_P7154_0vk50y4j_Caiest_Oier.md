# [P7154](https://www.luogu.com.cn/problem/P7154)    

参照了机房某佬的思路，在此先 orz。     

首先将牛和牛棚混到一起按体积从小到大排个序。排完后就变成在一个序列上从小往大遍历配对的问题了。    

考虑极大匹配是一个什么意思的限制。对于最小的未分配牛棚的那只牛，则要满足后面不存在空牛棚。这个限制其实不是很难描述，于是我们考虑 DP。因为数据很小，所以随便设计一下就可以过了。令 $dp_{i,j,0/1}$ 表示对于前 $i$ 位而言，当前还剩 $j$ 只牛需要让后面的牛棚来匹配，是/否出现了放弃一头牛不选的情况。     

转移很简单。对于当前点是牛，考虑要不要放弃这头牛，转移即可。如果是牛棚，对于已经放弃牛不选的情况，这个牛棚是不能空置的，否则可以在所有剩余的牛中任选一头。      

代码：      


```cpp
#include<bits/stdc++.h>
#define int long long
#define MOD 1000000007
using namespace std;
int n;
struct obj{
	int v;
	int tp;
}P[10003];
bool comp(obj X,obj Y){
	if(X.v!=Y.v)return X.v<Y.v;
	return X.tp<Y.tp;
}
int dp[6003][3003][2];
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n*2;i++){
		scanf("%lld",&P[i].v);
		P[i].tp=(i>n);
	}
	sort(P+1,P+n*2+1,comp);
	dp[0][0][1]=1;
	for(int i=1;i<=n*2;i++){
		for(int j=0;j<=i&&j<=n;j++){
			if(P[i].tp==0){
				dp[i][j][0]+=dp[i-1][j][1]+dp[i-1][j][0];
				if(j)dp[i][j][0]+=dp[i-1][j-1][0],dp[i][j][1]+=dp[i-1][j-1][1];
				dp[i][j][0]%=MOD;
				dp[i][j][1]%=MOD;
			}
			else{
				dp[i][j][0]=(dp[i-1][j+1][0]*(j+1))%MOD;
				dp[i][j][1]=(dp[i-1][j+1][1]*(j+1)+dp[i-1][j][1])%MOD;
			}
		}
	}
	printf("%lld",(dp[n*2][0][0]+dp[n*2][0][1]+MOD*10ll)%MOD);
	return 0;
} 
```
