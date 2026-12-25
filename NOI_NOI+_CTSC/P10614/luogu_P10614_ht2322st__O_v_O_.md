我们首先会想到一个 DP：设 $f_{i,j}$ 表示对于长度为 $i$ 的 $T$，和 $S$ 的最长公共子序列为 $j$ 的方案数。但是这样无法转移，我们发现主要的问题是：我们不知道这个最长公共子序列对应的是哪些字符。

考虑朴素求最长公共子序列的过程：设 $g_{i,j}$ 表示考虑 $T$ 的前 $i$ 位和 $S$ 的前 $j$ 位，最长公共子序列的长度。我们发现，对于一个 $i$，只需要记录 $g_i$ 这个一维数组每一位的值，就能准确维护当前 $S$ 与 $T$ 前 $i$ 位最长公共子序列的状态。因为 $S$ 长度只有 $15$，我们发现这个思想是可行的。

于是重新设状态 $f_{i,x}$ 表示对于长度为 $i$ 的 $T$，与 $S$ 的 DP 数组（就是 $g_i$）状态为 $x$ 的方案数。这个 DP 看起来状态数很多，然而我们可以发现 $g_{i,j}-g_{i,j-1}\le 1$，于是维护 $g_i$ 的差分数组，状态数是 $2^{|S|}$ 的。

现在思考怎么转移。容易发现，如果我们知道了 $g_i$ 这个数组，也知道了 $T_{i+1}$，就能通过朴素 LCS 转移求出 $g_{i+1}$。于是朴素的 LCS 就成为了帮助 $f$ 转移的内层 DP。

于是我们枚举 $T_{i+1}$，计算出 $x$ 转移后的状态 $x'$，$f_{i+1,x'}$ 加上 $f_{i,x}$ 即可。最后答案是好求的（$f$ 都把所有 DP 数组的情况转移出来了怎么不好求）。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pc __builtin_popcount
const int mo=1e9+7;
int T,a[101],nx[70001][5],h[101];
int g[101],f[1001][70001],m,n,an[101];
void pl(int &x,int y){x=(x+y)%mo;}
int ca(int no,int x){
	int re=0;
	for(int i=0;i<n;i++)
		g[i+1]=g[i]+(no>>i&1);
	for(int i=1;i<=n;i++){
		if(a[i]==x)h[i]=g[i-1]+1;
		else h[i]=max(h[i-1],g[i]);
	}
	for(int i=1;i<=n;i++)
		re|=((1<<(i-1))*(h[i]-h[i-1]));
	return re;
}
signed main(){
	ios::sync_with_stdio(0);
	cin>>T;
	while(T--){
		string S;cin>>S>>m,n=S.size();
		memset(an,0,sizeof an),f[0][0]=1;
		for(int i=0;i<n;i++){
			if(S[i]=='A')a[i+1]=0;
			if(S[i]=='C')a[i+1]=1;
			if(S[i]=='G')a[i+1]=2;
			if(S[i]=='T')a[i+1]=3;
		}
		for(int i=0;i<(1<<n);i++)
			for(int j=0;j<4;j++)nx[i][j]=ca(i,j);
		for(int i=0;i<m;i++)
			for(int j=0;j<(1<<n);j++)
				for(int k=0;k<4;k++)
					pl(f[i+1][nx[j][k]],f[i][j]);
		for(int i=0;i<(1<<n);i++)
			pl(an[pc(i)],f[m][i]);
		for(int i=0;i<=n;i++)cout<<an[i]<<'\n';
		for(int i=0;i<=m;i++)
			for(int j=0;j<(1<<n);j++)f[i][j]=0;
	}
	return 0;
}
```
