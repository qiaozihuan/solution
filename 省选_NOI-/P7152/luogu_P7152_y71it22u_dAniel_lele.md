首先，显然每种合法划分方式对应唯一原字符串。

考虑一种划分方式是合法的条件。假设有 $m$ 段，每一段开始结束分别为 $l_i,r_i$，那么我们显然需要 $s_{l_i}=s_{r_{i+1}}$，其中 $s_i$ 表示字符串第 $i$ 位。

同时，同一段内不能有连续字符。

充分性：考虑同一段内不能有连续字符，所以原串一定不会在段中间断开。同时相邻两段首位相同，故一定会在两段中间断开。

必要性：与充分性类似，反证一下即可。

于是设计 $dp_{i,j,k,l}$ 表示 $i$ 位置，$s_{l_{x-1}}$ 是哪个字符，$s_{l_x}$ 是哪个字符，$s_i$ 是哪个字符的划分方案数。转移的时候到这一段结束位置时，首先 $s_i=s_{l_{x-1}}$，其次下一位也会被钦定好，使用一个前缀和转移即可。总复杂度 $O(nV^4)$，其中 $V$ 为字符集大小。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
int dp[100005][4],pre[100005][4][4][4];
char qval(char c){
	if(c=='A') return 0;
	if(c=='C') return 1;
	if(c=='G') return 2;
	if(c=='T') return 3;
}
signed main(){
	string s; cin>>s; int n=s.size(); s=" "+s+" ";
	if(s[1]=='?'){
		for(int i=0;i<4;i++) for(int j=0;j<4;j++) pre[1][i][j][j]=1;
	}
	else{
		for(int i=0;i<4;i++) pre[1][i][qval(s[1])][qval(s[1])]=1;
	}
	for(int i=1;i<=n;i++){
		for(int j=0;j<4;j++){
			for(int k=0;k<4;k++){
				for(int p=0;p<4;p++){
					for(int q=0;q<4;q++){
						if(qval(s[i-1])==p||s[i-1]=='?'){
							if(qval(s[i])==q||s[i]=='?'){
								if(p!=q){ 
									(pre[i][j][k][q]+=pre[i-1][j][k][p])%=mod;
								}
							}
						}
					}
				}
			}
		}
		for(int j=0;j<4;j++){
			for(int k=0;k<4;k++){
				if(qval(s[i])==j||s[i]=='?'){
					(dp[i][k]+=pre[i][j][k][j])%=mod;
				}
			}
		}
		for(int j=0;j<4;j++){
			if(s[i+1]=='?'){
				for(int k=0;k<4;k++) (pre[i+1][j][k][k]+=dp[i][j])%=mod;
			}
			else{
				(pre[i+1][j][qval(s[i+1])][qval(s[i+1])]+=dp[i][j])%=mod;
			}
		}
	}
	int ans=0;
	for(int j=0;j<4;j++) (ans+=dp[n][j])%=mod;
	cout<<ans;
	return 0;
}
```
