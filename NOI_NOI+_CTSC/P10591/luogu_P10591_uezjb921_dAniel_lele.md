考虑分别计数最终的图可以被分为 $S_1\cup S_2\cup\dots\cup S_k=\{1,2,\dots,n\}$ 且 $S_i\cap S_j=\emptyset$ 的互不联通的子集的方案数并容斥。这样的划分方案大约有 $C\approx1.1\times10^5$。

对于每个子问题，取出每个图中属于不同集合的边，将他们视为二进制数。问题转化为有多少个图的子集满足其权值异或和为 $0$，可以使用线性基解决。

考虑容斥。可以使用 dp 算出容斥系数。预处理出 $dp_{i,j}$ 表示大小为 $i$ 的集合拆分成 $j$ 个部分的方案数。$coef_i=-\sum_{j=1}^{i-1}dp_{i,j}\times coef_j$。

总复杂度 $O(Csn^2)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
#define lowbit(i) (i&(-i))
using namespace std;
char c[65][15][15];
long long n,m;
int a[15],bel[15],val[65];
__int128 ans;
int lnb[65],lft;
int C[15][15],dp[15][15][15],coef[15];
bool add(int val,int tcnt){
	for(int i=tcnt-1;i>=0;i--){
		if(val&(1ll<<i)){
			if(!lnb[i]){
				lnb[i]=val;
				return false;
			}
			val^=lnb[i];
		}
	}
	return true;
}
void dfs(int now,int p){
	if(now==(1ll<<m)-1){
		int cnt=0;
		for(int i=1;i<=n;i++){
			cnt=0,val[i]=0;
			for(int j=1;j<=m;j++){
				for(int k=j+1;k<=m;k++){
					if(bel[j]!=bel[k]){
						val[i]|=(c[i][j][k]-'0')*(1ll<<cnt);
						cnt++;
					}
				}
			}
		}
		lft=0; for(int i=0;i<cnt;i++) lnb[i]=0;
		for(int i=1;i<=n;i++) lft+=add(val[i],cnt);//cout<<val[i]<<" ";
		ans+=(__int128)(1ll<<lft)*coef[p];
//		cout<<p<<" "<<lft<<" "<<coef[p]<<"\n";
		return ;
	}
	int s=((1<<m)-1)^now,lb=lowbit(s); s^=lb;
	for(int i=s;;i=(i-1)&s){
		a[p+1]=i|lb;
		for(int j=1;j<=m;j++) if((a[p+1]>>(j-1))&1) bel[j]=p+1;
		dfs(now|i|lb,p+1);
		if(!i) break;
	}
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		string s; cin>>s;
		m=sqrt(s.size()*2)+1; 
		int cnt=0;
		for(int j=1;j<=m;j++){
			for(int k=j+1;k<=m;k++){
				c[i][j][k]=s[cnt++];
			}
		}
	}
	for(int i=0;i<=m;i++) C[i][0]=1;
	for(int i=1;i<=m;i++) for(int j=1;j<=i;j++) C[i][j]=C[i-1][j]+C[i-1][j-1];
	for(int i=0;i<=m;i++){
		dp[i][0][0]=1;
		for(int j=0;j<=m;j++){
			for(int k=0;k<=m;k++){
				for(int l=1;j+l<=m;l++){
					dp[i][j+l][k+1]+=dp[i][j][k]*C[j+l-1][l-1];
				}
			}
		}
	}
	coef[1]=1;
	for(int i=2;i<=m;i++){
		for(int j=1;j<i;j++){
			coef[i]+=dp[i][i][j]*coef[j];
		}
		coef[i]=-coef[i];
	}
	dfs(0,0);
	cout<<(long long)ans;
	return 0;
}
```
