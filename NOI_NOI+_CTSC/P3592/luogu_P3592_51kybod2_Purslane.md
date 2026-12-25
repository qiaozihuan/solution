# Solution

NOIp 2023 RP++！

考虑先找到 $[1,n]$ 的最小值在哪里。假设在 $p$。

所有跨过它的消费者如果消费，必定在此处消费。

那么把这些能消费的人抛去，剩下的消费者只能在 $[1,p-1]$ 或者 $[p+1,n]$ 处消费。而且**这两个子区间的最小值必定大于等于 $p$ 处的值**。

于是可以想到一个很自然的区间 DP。设 $dp_{l,r,k}$ 表示我们考虑所有在包含于 $[l,r]$ 中的消费者，如果这个区间的最小值是 $k$，那么这些消费者最大能产生的收益是多少。那么转移为：

$$dp_{l,r,k}=\max_{l \le t \le r} \{\max_{k' \ge k} dp_{l,t-1,k'}+\max_{k' \ge k} dp_{t+1,r,k'}+\sum_{i=1}^m k[a_i \ge l][a_i \le t][b_i \ge t][b_i \le r][c_i \ge k]\}$$

这样可以做到 $O(n^3 (m+V))$，$V$ 是值域。

然而很容易发现事实上最优情况下每个 $k$ 都只能在 $c$ 中选取。于是将其离散化即可。

复杂度 $O(n^3 m)$，足以通过本题。

代码：

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=50+5,MAXM=4000+5;
int n,m,ans[MAXN],a[MAXM],b[MAXM],c[MAXM],lsh[MAXM],tot;
int dp[MAXN][MAXN][MAXM],frmp[MAXN][MAXN][MAXM],frml[MAXN][MAXN][MAXM],frmr[MAXN][MAXN][MAXM],pre[MAXM];
void gain(int l,int r,int v) {
	if(l>r) return ;
	ans[frmp[l][r][v]]=lsh[v];
	gain(l,frmp[l][r][v]-1,frml[l][r][v]);
	gain(frmp[l][r][v]+1,r,frmr[l][r][v]);
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; ffor(i,1,m) cin>>a[i]>>b[i]>>c[i],lsh[++tot]=c[i];
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,m) c[i]=lower_bound(lsh+1,lsh+tot+1,c[i])-lsh;
	ffor(len,1,n) for(int l=1,r=len;r<=n;l++,r++) {
		ffor(k,l,r) {
			ffor(i,1,tot) pre[i]=0;
			ffor(i,1,m) if(a[i]>=l&&a[i]<=k&&b[i]>=k&&b[i]<=r) pre[c[i]]++;
			roff(i,tot-1,1) pre[i]+=pre[i+1];
			int lmxval=0,lmxpos=0,rmxval=0,rmxpos=0;
			roff(i,tot,1) {
				if(dp[l][k-1][i]>=lmxval) lmxval=dp[l][k-1][i],lmxpos=i;
				if(dp[k+1][r][i]>=rmxval) rmxval=dp[k+1][r][i],rmxpos=i;
				if(lmxval+rmxval+pre[i]*lsh[i]>=dp[l][r][i]) {
					dp[l][r][i]=lmxval+rmxval+pre[i]*lsh[i];
					frml[l][r][i]=lmxpos;
					frmr[l][r][i]=rmxpos;
					frmp[l][r][i]=k;
				}
			}
		}
	}
	int mx=0;
	ffor(i,1,tot) mx=max(mx,dp[1][n][i]);
	ffor(i,1,tot) if(dp[1][n][i]==mx) {
		gain(1,n,i);
		cout<<mx<<'\n';
		ffor(j,1,n) cout<<ans[j]<<' ';
		return 0;	
	}
	return 0;
}
```
