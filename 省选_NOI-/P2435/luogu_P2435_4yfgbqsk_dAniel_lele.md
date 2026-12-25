解法 1：轮廓线 dp

考虑 $dp_{i,j,S}$ 表示看到 $i$ 行 $j$ 列，目前最下面一层每个位置的值状压后为 $S$ 的方案数。暴力枚举 $(i,j)$ 这里选哪种颜色，判断是否和左边和上面重复即可。总复杂度 $O(nmk^{m+1})$。

解法 2：FWT

考虑 $dp_{i,S}$ 表示第 $i$ 行每个位置的值状压后为 $S$ 的方案数。可以暴力枚举下一行并转移，但是这样时间复杂度太大。考虑 FWT，容易发现每个位置独立。每次 FWT 的时候找出 $S=a_{x+0k^p}+a_{x+1k^{p}}+a_{x+2k^p}+a_{x+3k^p}$，再令 $a_{x+bk^p}=S-a_{x+bk^p}$ 即可。总复杂度 $O(nmk^m)$。

解法 1 参考代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
#define add(i,j) ((i+j)>=mod?i+j-mod:i+j)
using namespace std;
const int mod=376544743;
int a[1000005],b[1000005];
int dp[2][65536],pw[10];
signed main(){
	int n,m,k; cin>>n>>m>>k;
	pw[0]=1; for(int i=1;i<=m;i++) pw[i]=pw[i-1]*k;
	for(int i=1;i<=m;i++) cin>>a[i];
	for(int i=1;i<=m;i++) cin>>b[i];
	int ok=1;
	for(int i=1;i<m;i++) ok&=(a[i]!=a[i+1]);
	for(int i=1;i<m;i++) ok&=(b[i]!=b[i+1]);
	if(!ok){
		cout<<0;
		return 0;
	}
	if(k==2){
		cout<<(a[1]^b[1]^(n&1));
		return 0;
	}
	int now=0;
	for(int i=1;i<=m;i++) now+=pw[i-1]*a[i];
	dp[0][now]=1;
	for(int i=1;i<=(n-1)*m;i++){
		memset(dp[i&1],0,sizeof(dp[i&1]));
		int x=(i-1)/m+1,y=(i-1)%m+1;
		for(int j=0;j<pw[m];j++){
			int v=(j/pw[y-1])%k,u;
			if(y!=1) u=((j/pw[y-2])%k);
			else u=5;
			for(int p=0;p<k;p++){
				if(p==v||p==u) continue;
				dp[i&1][j-v*pw[y-1]+p*pw[y-1]]=add(dp[i&1][j-v*pw[y-1]+p*pw[y-1]],dp[(i&1)^1][j]);
			}
		}
	}
	now=0;
	for(int i=1;i<=m;i++) now+=pw[i-1]*b[i];
	cout<<dp[((n-1)*m)&1][now]; 
	return 0; 
}
```

解法 2 参考代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
#define add(i,j) ((i+j)>=mod?i+j-mod:i+j)
using namespace std;
const int mod=376544743;
int a[1000005],b[1000005];
int dp[65536],pw[10],ok[65536];
signed main(){
	int n,m,k; cin>>n>>m>>k;
	pw[0]=1; for(int i=1;i<=m;i++) pw[i]=pw[i-1]*k;
	for(int i=1;i<=m;i++) cin>>a[i];
	for(int i=1;i<=m;i++) cin>>b[i];
	int o=1;
	for(int i=1;i<m;i++) o&=(a[i]!=a[i+1]);
	for(int i=1;i<m;i++) o&=(b[i]!=b[i+1]);
	if(!o){
		cout<<0;
		return 0;
	}
	if(k==2){
		cout<<(a[1]^b[1]^(n&1));
		return 0;
	}
	int now=0;
	for(int i=1;i<=m;i++) now+=pw[i-1]*a[i];
	dp[now]=1;
	for(int i=0;i<pw[m];i++){
		ok[i]=1;
		for(int j=1;j<m;j++){
			ok[i]&=(((i/pw[j-1])%k)!=((i/pw[j])%k));
		}
	}
	for(int i=1;i<n;i++){
		for(int j=1;j<=m;j++){
			for(int l=0;l<pw[m];l++){
				if((l/pw[j-1])%k==0){
					int p=pw[j-1],tot=0;
					for(int t=0;t<k;t++) tot=add(tot,dp[l+t*p]);
					for(int t=0;t<k;t++) dp[l+t*p]=add(tot,mod-dp[l+t*p]);
				}
			}
		}
		for(int l=0;l<pw[m];l++) dp[l]*=ok[l];
	}
	now=0;
	for(int i=1;i<=m;i++) now+=pw[i-1]*b[i];
	cout<<dp[now];
	return 0; 
}
```
