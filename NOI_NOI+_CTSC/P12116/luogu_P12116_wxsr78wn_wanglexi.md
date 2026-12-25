老师讲了一个卷积的做法和一个高维前缀和的做法，但是我都不会，所以这里提供一个两者都不用的做法。

简述题意：给出字符串 $w$（**长度小于等于 $3$**），求满足条件 $|s|=n$，$|t|=m$，$s$ 和 $t$ 的最长公共**子串**之一是 $w$ 的 $(s,t)$ 的数量。

考虑如何转化这个条件。$w$ 是 $s$ 和 $t$ 的最长公共子串之一等价于 $w$ 同时是 $s$ 和 $t$ 的子串且 $s$ 长为 $k+1$ 的子串没有和 $t$ 长为 $k+1$ 的子串相同的。

最自然的想法是枚举 $s$ 中所有长为 $k+1$ 的子串构成的集合，然后统计使 $t$ 中所有长为 $k+1$ 的子串构成的集合**恰好**为 $s$ 子串集合的补集，并要求这两个集合中都存在至少一个长为 $k+1$ 的子串使得它的一个子串是 $w$ 的方案数。仔细思考发现这个枚举方法是有问题的，因为并不是所有长度为 $k+1$ 的 $01$ 串都必须要出现在 $s$ 或 $t$ 的子串中。

因此，我们仍然枚举 $s$ 中所有长为 $k+1$ 的子统计使 $t$ 中所有长为 $k+1$ 的子串构成的集合为 $s$ 子串集合补集**的子集**，并要求这两个集合中都存在至少一个长为 $k+1$ 的子串使得它的一个子串是 $w$ 的方案数。要注意的是，由于我们现在 $t$ 中子串的的集合是我们钦定的集合的子集，所以无法保证出现了子串 $w$，需要容斥减去不合法的方案。

令 $dps_{k,i,j}$ 表示在考虑长为 $k+1$ 的子串时，考虑 $s$ 的前 $i$ 位，所有子串构成的集合状压后为 $j$ 的方案数，$dpt_{k,i,j}$ 表示在考虑长为 $k+1$ 的子串时，考虑 $t$ 的前 $i$ 位，所有子串构成的集合为状压后为 $j$ 的集合的子集的方案数。这两个数组可以 $O(n\times 2^{2^{k+1}+k+1})$ 用 dp 处理出来。

对于询问，只需要 $O(2^{2^{k+1}})$ 次方枚举 $s$ 的子串构成的集合，对于每种情况 $O(1)$ 统计答案即可。

代码：

```cpp
#include<bits/stdc++.h>
#include<cstring>
#define ll long long
#define mod (998244353ll)
#define pb emplace_back
using namespace std;
int T,n,m,k,p;
/*
cnts:s中包含的k+1位的子串的集合 
cntt:t中包含的k+1位的子串的集合，
其中cntt1是全部的，cntt2是不包含子串w的（用于容斥） 
flg1,flg2:cnts和cntt1中是否含有子串w 
*/
int dp[4][2][16][65536],dps[4][105][65536],dpt[4][105][65536],ans;
int cnts,cntt1,cntt2;
string str;
bool check(int x){
	if((x>>1)==p)return 1;
	if((x&((1<<k)-1))==p)return 1;
	return 0;
}
void dfs(int x,int flg1,int flg2){
	if(x==(1<<(k+1))){
		if(!flg1||!flg2)return; 
		(ans+=1ll*(dps[k][n][cnts])*
		(dpt[k][m][cntt1]-dpt[k][m][cntt2]+mod)%mod)%=mod; 
		return;
	}
	cnts+=(1<<x);
	dfs(x+1,flg1|check(x),flg2);
	cnts-=(1<<x);
	
	cntt1+=(1<<x);
	int flg=check(x);
	if(!flg)cntt2+=(1<<x);
	dfs(x+1,flg1,flg2|check(x));
	cntt1-=(1<<x);
	if(!flg)cntt2-=(1<<x);
}
int main(){
	// freopen("substring.in","r",stdin);
	// freopen("substring.out","w",stdout); 
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
    for(k=1;k<=3;k++){
    //	k=3;
    	//初始k+1 
    	for(int j=0;j<(1<<k+1);j++)
    		dp[k][(k+1)&1][j][1<<j]=1,
    		(dps[k][k+1][1<<j]+=dp[k][(k+1)&1][j][1<<j])%=mod;
    	for(int i=k+2;i<=100;i++){
    		memset(dp[k][i&1],0,sizeof dp[k][i&1]);
    		for(int j=0;j<(1<<k+1);j++){
    			int j1=(j>>1);
    			int j2=(j>>1)+(1<<k);
    			for(int st=0;st<(1<<(1<<k+1));st++){
    				if((st&(1<<j))==0)continue;
    				dp[k][i&1][j][st]=((ll)dp[k][i&1][j][st]+
    				dp[k][(i-1)&1][j1][st]+dp[k][(i-1)&1][j1][st^(1<<j)]+
    				dp[k][(i-1)&1][j2][st]+dp[k][(i-1)&1][j2][st^(1<<j)])%mod;
    				(dps[k][i][st]+=dp[k][i&1][j][st]);
    				if(dps[k][i][st]>=mod)dps[k][i][st]-=mod;
    			}
    		}
    	}//恰好
    	
    	
    	//t:出自st，不必全有 
    	memset(dp[k][(k+1)&1],0,sizeof dp[k][(k+1)&1]);
    	for(int j=0;j<(1<<k+1);j++)
    		for(int st=0;st<(1<<(1<<k+1));st++){
    			if((st&(1<<j))==0)continue;
    			dp[k][(k+1)&1][j][st]=1;
    			(dpt[k][k+1][st]+=dp[k][(k+1)&1][j][st])%=mod;
    		}
    	for(int i=k+2;i<=100;i++){
    		memset(dp[k][i&1],0,sizeof dp[k][i&1]);
    		for(int j=0;j<(1<<k+1);j++){
    			int j1=(j>>1);
    			int j2=(j>>1)+(1<<k);
    			for(int st=0;st<(1<<(1<<k+1));st++){
    				if((st&(1<<j))==0)continue;
    				dp[k][i&1][j][st]=((ll)dp[k][i&1][j][st]+
    				dp[k][(i-1)&1][j1][st]+dp[k][(i-1)&1][j2][st])%mod;
    				(dpt[k][i][st]+=dp[k][i&1][j][st]);
    				if(dpt[k][i][st]>=mod)dpt[k][i][st]-=mod;
    			}
    		}
    	}
    }	
	cin>>n>>m>>k>>str;
	str=" "+str;
	for(int i=1;i<=k;i++)p=p*2+(str[i]-'0');
	if(n<k||m<k)cout<<0<<"\n";
	else if(n==k&&m==k)cout<<1<<"\n";
	else if(n==k){
		for(int i=0;i<(1<<(k+1));i++){
			cntt1+=(1<<i);
			int flg=check(i);
			if(!flg)cntt2+=(1<<i);
		}
		cout<<(dpt[k][m][cntt1]-dpt[k][m][cntt2]+mod)%mod<<"\n";
	}
	else if(m==k){
		for(int i=0;i<(1<<(k+1));i++){
			cntt1+=(1<<i);
			int flg=check(i);
			if(!flg)cntt2+=(1<<i);
		}
		cout<<(dpt[k][n][cntt1]-dpt[k][n][cntt2]+mod)%mod<<"\n";
	}
    else dfs(0,0,0),cout<<ans<<"\n";
	return 0;
}
```
