考虑设计状态 $dp_{i,j}$ 表示匹配到串的第 $i$ 位并考虑了前 $j$ 个氨基酸的方案数。有转移方程：

$$dp_{i,j} = \sum dp_{i - len_{j,k},j-1} \times [a_{j,k} = s[i-len_{j,k}+1,i] ]$$

并且因为从哪个位置开始匹配都可以所有初始状态为 $dp_{i,0} = 1$。

转移过程中判断字符串是否相同的问题交给哈希解决即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define gethash(l,r) (pre[r]-pre[l-1])
#define ull unsigned long long
const int mod = 1e9+7;
const ull base = 1331;
const int maxn = 1e4+114,maxk = 114;
int dp[maxn][maxk];
char s[maxn],t[maxn];
ull pre[maxn];
ull _pow[maxn];
int ch[maxn];
ull a[maxk][maxk];
int Len[maxk][maxk];
int k,len;
signed main(){
	cin>>k;
	scanf("%s",s+1);
	s[0]=' ';
	len=strlen(s)-1;
	_pow[0]=1;
	for(int i=1;i<=len;i++) _pow[i]=_pow[i-1]*base;
	for(int i=1;i<=len;i++) pre[i]=pre[i-1]+s[i]*_pow[i];
	for(int i=1;i<=k;i++){
		cin>>ch[i];
		for(int j=1;j<=ch[i];j++){
			scanf("%s",t+1);	
			t[0]=' ';
			Len[i][j]=strlen(t)-1;
			for(int u=1;u<=Len[i][j];u++) a[i][j]+=_pow[u]*t[u];
		}
	}
	for(int i=0;i<=len;i++) dp[i][0]=1;
	for(int i=1;i<=len;i++){
		for(int j=1;j<=k;j++){
			for(int u=1;u<=ch[j];u++){
				if(i<Len[j][u]) continue;
				if(gethash(i-Len[j][u]+1,i)==a[j][u]*_pow[i-Len[j][u]]){
					dp[i][j]+=dp[i-Len[j][u]][j-1];
					dp[i][j]%=mod;
				}
			}
		}
	}
	int ans=0;
	for(int i=1;i<=len;i++) ans=(ans+dp[i][k])%mod;
	cout<<ans<<'\n';
	return 0;
}
 
```
