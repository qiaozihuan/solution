设最终每个题是否被通过的情况为 $tag_i$。不难发现 $\sum_{i=1}^nc_itag_i=\sum_{i=1}^nc_i-\sum_{i=1}^nc_i(1-tag_i)$，即 $(\sum_{i=1}^nc_itag_i)^k=(\sum_{i=1}^nc_i-\sum_{i=1}^nc_i(1-tag_i))^k$。于是我们把通过的题价值和的 $k$ 次方转化为没通过的题价值和的 $0\sim k$ 次方。

考虑钦定一些位置不选，最后给答案的贡献。设计 $dp_{i,l}$ 表示看到 $i$ 位置不选，目前 $k$ 次方展开中有 $l$ 个位被钦定了。我们发现 $dp_{i,l}\times c_j^{l'}\times\binom{l+l'}{l}\to dp_{j,l+l'}$。然而此时我们需要保证 $j$ 不选，也就是选的人通过的题目 $\in[i+1,j-1]$。我们考虑最初钦定都不选，选出 $[i+1,j-1]$ 这一段的时候将这些数的逆元乘回来，即 $dp_{i,l}\times c_j^{l'}\times\binom{l+l'}{l}\times pre_{i+1,j-1}\to dp_{j,l+l'}$，其中 $pre_{i,j}$ 表示 $i\leq l_x\leq r_x\leq j$ 的所有 $x$ 的 $\frac{1}{1-p_x}$ 的乘积，默认 $l_x,r_x$ 均离散化过。

上述 dp 看似是四次方，其实可以通过拆分两维的转移变成三方。

最后有些 corner case，也就是 $p_i=0$，$\frac{1}{1-p_i}$ 未定义，但是这说明所有与 $[l_x,r_x]$ 有交的 $pre_{i,j}$ 均为 $0$。特殊标记一下即可。数据恨水，直接 $O(mn^2)$ 标记即可（当然显然可以通过简单的优化做到 $O(mn)$）。

总复杂度 $O(n^3+nm)$，可以通过。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
int qp(int a,int b){
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
int lsh[405],d[405],c[405],v[405];
int dp[405][405],pre[405][405],C[405][405],ppw[405],ban[405][405];
signed main(){
	for(int i=0;i<=400;i++) C[i][0]=1;
	for(int i=1;i<=400;i++) for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	int n,m,k; cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		cin>>d[i]>>c[i];
		lsh[i]=d[i];
	}
	sort(lsh+1,lsh+n+1);
	int t=unique(lsh+1,lsh+n+1)-lsh-1;
	int tot=0;
	for(int i=1;i<=n;i++){
		d[i]=lower_bound(lsh+1,lsh+t+1,d[i])-lsh;
		(v[d[i]]+=c[i])%=mod;
		(tot+=c[i])%=mod;
	}
	ppw[0]=1; for(int i=1;i<=k;i++) ppw[i]=ppw[i-1]*tot%mod;
	for(int i=0;i<=n+1;i++) for(int j=i-1;j<=n;j++) pre[i][j]=ban[i][j]=1;
	int pp=1;
	for(int i=1;i<=m;i++){
		int l,r,p; cin>>l>>r>>p;
		l=lower_bound(lsh+1,lsh+t+1,l)-lsh,r=upper_bound(lsh+1,lsh+t+1,r)-lsh-1;
		if(l>r) continue;
		if(p==1){
			for(int i=0;i<=t;i++){
				for(int j=l-1;j<r;j++){
					ban[i][j]=0;
				}
			}
			continue;
		}
		(pp*=(mod+1-p))%=mod;
		(pre[l][r]*=qp(mod+1-p,mod-2))%=mod;
	}
	for(int len=2;len<=t;len++){
		for(int l=1,r=len;r<=t;l++,r++){
			(pre[l][r]*=pre[l][r-1]*pre[l+1][r]%mod*qp(pre[l+1][r-1],mod-2)%mod)%=mod;
		}
	}
	for(int i=0;i<=n+1;i++) for(int j=i-1;j<=n;j++) pre[i][j]*=ban[i][j];
	for(int i=1;i<=t+1;i++) dp[i][0]=pre[1][i-1];
	for(int i=1;i<=t;i++){
		int tmp[405]; memset(tmp,0,sizeof(tmp));
		int pw[405]; pw[0]=1; for(int j=1;j<=k;j++) pw[j]=pw[j-1]*v[i]%mod;
		for(int j=0;j<=k;j++){
			for(int l=1;j+l<=k;l++){
				(tmp[j+l]+=dp[i][j]*pw[l]%mod*C[j+l][l])%=mod;
			}
		}
		for(int j=i+1;j<=t+1;j++){
			for(int l=0;l<=k;l++){
				(dp[j][l]+=tmp[l]*pre[i+1][j-1]%mod)%=mod;
			}
		}
	}
	int mul=mod-1,ans=0;
	for(int i=0;i<=k;i++){
		(mul*=(mod-1))%=mod;
		(ans+=dp[t+1][i]*C[k][i]%mod*mul%mod*ppw[k-i])%=mod;
	}
	cout<<ans*pp%mod;
	return 0;
}
```
