注：不保证做法是对的。

难死了。

考虑 CF1093F 怎么做，首先有一个容易的 dp，定义 $dp_{i,j,k}$ 表示考虑完第 $i$ 个元素，填的颜色是 $j$，目前极长同颜色段的长度是 $k$。

我们发现我们只关心让它的长度小于 $len$，具体长度不关心。

考虑 $dp_{i,j}$ 状态意义同上。

没有约束的时候转移是简单的，考虑在没有约束的基础上去除**第一次**不合法的情况，这个也是简单的。

:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=1e5+5;
const int maxk=105;
const int mod=998244353;
int dp[maxn][maxk];//第 i 位填 j 的方案数 
int a[maxn],sum[maxn][maxk];
int cnt[maxn];
//sum i j 前 i 位 j 的数量 k+1 为 -1 
int n,k,len;
int qry(int l,int r,int v){
	return sum[r][v]-sum[l-1][v];
}
void solve(){
	cin>>n>>k>>len;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++){
		for(int j=1;j<=k;j++){
			if(a[i]==j)sum[i][a[i]]=sum[i-1][a[i]]+1;
			else sum[i][j]=sum[i-1][j];
		}sum[i][k+1]=sum[i-1][k+1]+(a[i]==-1);
	}
//	for(int j=1;j<=k+1;j++){
//		for(int i=1;i<=n;i++)cout<<sum[i][j]<<" ";
//		cout<<"\n"; 
//	}
	if(len==1){cout<<"0";return;}
	for(int j=1;j<=k;j++){
		if(a[1]==-1)dp[1][j]=1;
		else dp[1][a[1]]=1;
		cnt[1]+=dp[1][j];
	}cnt[0]=1;
	for(int i=2;i<=n;i++){
		int tot=0;
		for(int j=1;j<=k;j++){
			if(a[i]!=j&&a[i]!=-1)continue;
			int los=0;
			int lst=cnt[i-1],l=i-len+1,r=i;
			if(l<=0){
				dp[i][j]=cnt[i-1];
				tot+=cnt[i-1];tot%=mod;
				continue;
			}
			int v1=qry(l,r,k+1);
			int v2=qry(l,r,j);
			//真唐，你已经钦定 a_i=j 
			//如果非法只能是 a_i-len+1~a_i 全部都是 j 
			//dp i-len c c 不为这个
			//c=1~k dp[i][j]-=(cnt[i-len]-dp[i-len][c];
			if(v1+v2==len){los=1;}
			//dp i j=dp i-1 c-unfa
			//dp i j=dp i-1 c-[can] dp[i-len][c]
			//对于每个 dp i j 记录 sum dp i c
			//其中 c 是 a_i 可以取到的值
			dp[i][j]=cnt[i-1]-cnt[i-len]*los%mod+dp[i-len][j]*los%mod;
			dp[i][j]%=mod;dp[i][j]+=mod;
			dp[i][j]%=mod;tot+=dp[i][j];tot%=mod;
		}cnt[i]=tot;
	}int ans=0;
	for(int i=1;i<=k;i++){
		ans+=dp[n][i];
		ans%=mod;
	}cout<<ans;
}
signed main(){
	int t=1;while(t--)solve();
}//sbdev
```
:::

注释是瞎写的，考虑 P14599 在 CF1093F 原做法上的优化。

这个式子不能套 DS，就只能考虑压缩状态。

定义 $f_i$ 是前 $i$ 个数的合法方案数，$nxt_i$ 是 $i$ 右侧第 $1$ 个确定的数，$g_i$ 为 $a_i=-1$ 的情况下，强制让 $i$ 填入 $nxt_i$ 的方案数。

接下来考虑位置 $i$，$[i-len+1,i]$ 都可以变成 $C$ 时需要容斥掉的方案数。

$a_{i-len}\neq -1$ 时： 若 $a_{i-len}\neq C$ ，方案数为 $f_{i-len}$，否则为 $0$。

$a_{i-len}=-1$ 时：若 $a_{nxt_{i-len}}=C$，方案数为 $f_{i-len}-g_{i-len}$，否则为 $f_{i-len}-\frac{f_{i-len}-g_{i-len}}{k-1}$。

这个是因为定义 $a_{nxt_{i-len}}=C$ 时为特殊容斥，$a_{nxt_{i-len}}\neq C$ 时为普通容斥，容易发现每个普通容斥都是等价的，记方案数为 $X$。

因此有 $f_{i-len}=g_{i-len}+(k-1)\times X$，$X=f_{i-len}-\frac{f_{i-len}-g_{i-len}}{k-1}$。

定义这个容斥方案数为 $bad_{i,C}$。

定义 $i$ 能填的颜色数为 $cnt_i$。

$f_i=cnt_u\times f_{i-1}-\sum_{C} bad_{i-len,C}$。

考虑维护一个滑动窗口中非 $-1$ 的不同颜色数量 $d_i$。

$d=1$ 时，只需要直接计算。

$d=0$ 时，减去 $(k-1) f_{i-len}-f_{i-len}+g_{i-len}$ 即可。

$2\leq d$ 时，啥都不用减。

$g_i$ 的维护也是类似的，但是因为你钦定了 $a_i$ 的颜色，因此 $g_i=f_{i-1}-bad_{i-len,a_{nxt_i}}$。

特别的，当 $i<len$ 时 $g_i=f_{i-1}$。
