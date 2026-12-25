# 题意

给定 $s$ 和 $t$ 的长度 $n$。求 $t$ 对于 $s$ 的最大收益。$t$ 对于 $s$ 的收益定义为 $t$ 的每个后缀与 $s$ 最长公共前缀的长度之和。

# 分析

考虑建出 KMP 自动机，以方便我们知道当前的状态。设 $f_{i,j}$ 表示考虑了 $t$ 的前 $i$ 个字符，这个前缀在 KMP 自动机上处于状态 $j$ 时的最大得分。

转移时枚举填什么字母。考虑计算这个新字符的贡献，就是是考虑新的串有多少个后缀是 $s$ 的前缀，其实也就相当于是当前状态在适配树上的深度。

时间复杂度：$O(\left | \sum \right |n \left | s \right | )$

::::success[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2005;
string s;
int n,dp[N][N],w[N],m,f[N],a[N][30];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>s>>n;
	m=s.size();
	s=" "+s;
	w[1]=1;
	for(int i=2;i<=m;++i){
		int j=f[i-1];
		while(j&&s[j+1]!=s[i]) j=f[j];
		if(s[j+1]==s[i]) f[i]=j+1;
		w[i]=1+w[f[i]];
	}
	for(int i=0;i<=m;++i){
		for(int j=0;j<26;++j){
			int k=i;
			while(k&&s[k+1]!=j+'a') k=f[k];
			if(s[k+1]==j+'a')a[i][j]=k+1;
		}
	}
	memset(dp,-0x3f,sizeof(dp));
	dp[0][0]=0;
	for(int i=0;i<n;++i){
		for(int j=0;j<=m&&j<=i;++j){
			for(int k=0;k<26;++k){
				dp[i+1][a[j][k]]=max(dp[i][j]+w[a[j][k]],dp[i+1][a[j][k]]);
			}
		}
	}
	int ans=0;
	for(int k=0;k<=m;++k) ans=max(ans,dp[n][k]);
	cout<<ans;
	return 0;
}
```


::::
