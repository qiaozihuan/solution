挺有意思的一道题。

## 题意
给定一个字符串 $s$，定义一个字符串 $t$ 的分数为 $t$ 的每个后缀和 $s$ 的最长公共前缀长度之和。求出长度为 $m$ 的字符串的最大分数。

## 分析
考虑 dp。我们可以算出每个位置上的字符的贡献，也就是它让那些后缀与 $s$ 的最长公共前缀延长了。状态呼之欲出：$dp_{i,j}$ 表示某一类字符串的最大分数，这些字符串的特征有：

- 长度为 $i$；
- 此字符串最长的、是 $s$ 的前缀的后缀的长度为 $j$。

dp 转移时，枚举填什么字母。填了字母以后，后缀的情况改变了，可以 kmp 辅助。贡献也容易用 kmp 维护。

具体的可以看代码。

复杂度应该是 $O(|S|n^2)$，$S$ 表示字符集，跑得挺快的。

## 代码
细节并不多。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2005;
int n,m,w[N],p[N],to[N][26],dp[N][N];string s;
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>s>>m;n=s.size();s=' '+s;
	//kmp
	w[1]=1;
	for(int i=2;i<=n;i++){
		int j=p[i-1];
		while(j&&s[j+1]!=s[i])j=p[j];
		if(s[j+1]==s[i])p[i]=j+1;
		w[i]=1+w[p[i]];
		//w数组是贡献，考虑abab->ababa的过程，贡献为aba的公共前后缀个数 
	}
	for(int i=0;i<=n;i++){
		for(int j=0;j<26;j++){
			int cur=i;
			while(cur&&s[cur+1]!=j+'a')cur=p[cur];
			if(s[cur+1]==j+'a')to[i][j]=cur+1;
			//to数组表示原本长度为i后缀是s的前缀，填了第j个字母后最长的这种后缀最长有多长
			//过程类似kmp的匹配（同样考虑abab->ababa） 
		}
	}
	//dp 
	memset(dp,0xc0,sizeof(dp));dp[0][0]=0;
	for(int i=0;i<m;i++)for(int j=0;j<=i&&j<=n;j++){
		if(dp[i][j]==0xc0c0c0c0)continue;
		for(int k=0;k<26;k++){
			dp[i+1][to[j][k]]=max(dp[i+1][to[j][k]],dp[i][j]+w[to[j][k]]);
		}
	}
	int ret=0;
	for(int k=0;k<=n;k++)ret=max(ret,dp[m][k]);
	cout<<ret<<'\n';
}
```
