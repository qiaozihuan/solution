被校线卡了没有 D 的场外选手/ll

考虑一个数变为 $0$ 后两端就是互不相关的子问题，并且可以给 $(i,i+1)$ 的边定向，表示这个值传递方向。现在连通块就形如一堆段，每个段中间至多一个位置是 $>0$ 的，两侧是 $=0$ 的（可能有全 $0$）。

分析一下，这个值是唯一的，也就是 $[l,r]$ 中奇数的和减去偶数的和的绝对值。并且要求传递过程中非负，可以处理 $p_l,q_r$ 分别表示 $l,r$ 向右，向左传递过程中在什么位置第一次不合法。对于一个分段方式，固定 $l,r$ 之后合法的位置一定在 $[p_l,q_r]$ 且奇偶正确的位置（如果差为 $0$ 那么 $p$ 本身不重要，如果奇数和大于偶数和，$p$ 必须是奇数，否则 $p$ 为偶数），这样用一个 $\text{1D-1D}$ 的 dp，枚举分段 $[l,r]$，找到其中  $\min b$，就可以 $\mathcal O(n^2)$ 解决第一问。

考虑拓展到第二问，需要精细的刻画使得计数的合法序列**不重**不漏，因为一个最终序列可能由多种划分方式得到。一个显然的必要条件是，如果一段 $[l,r,p]$ 满足在 $p$ 前面的前缀使得奇数偶数和相等，那么可以进一步拆分掉这个前缀，后缀同理。因此对“极小”的段划分方式进行计数，也就是 $[l,r,p]$ 必须满足 $[l,p-1]$ 不存在奇数和等于偶数和，$[p+1,r]$ 同理。这样限制对于 $l,r$ 依旧是独立的，这些条件放在一起可以得到合法的 $p$ 的范围是一个区间 $[L,R]$，并且满足奇偶性限制。再做一些优化就容易快速计算贡献。转移的时候，特判总和为 $0$ 的情况，只需要保证极小，$p$ 的选取并不是重要的。

时间复杂度 $\mathcal O(n^2)$。


``` cpp
int a[maxn],n,testid,b[maxn],c[maxn];
ll pre[maxn][2],preb[maxn];
ll qodd(int l,int r){ return l>r?0:pre[r][0]-pre[l-1][0]; }
ll qeven(int l,int r){ return l>r?0:pre[r][1]-pre[l-1][1]; }
ll qry(int l,int r){ return qodd(l,r)-qeven(l,r); }
ll qsumb(int l,int r){ return l>r?0:preb[r]-preb[l-1]; }
int tr[maxn],tl[maxn],nl[maxn],nr[maxn],invc[maxn];
int dp[maxn],mn[maxn][maxn][2],dp1[maxn],pr[maxn][maxn][2],rp[maxn][maxn];
ll mxdp[maxn];
void solve(){
	cin>>n;
	memset(dp1,0,sizeof dp1),memset(mxdp,0,sizeof mxdp),memset(dp,0,sizeof dp),memset(pre,0,sizeof pre);
	F(i,1,n)cin>>a[i],pre[i][0]=pre[i-1][0]+(i&1)*a[i],pre[i][1]=pre[i-1][1]+((i&1)==0)*a[i];
	F(i,1,n)cin>>b[i],preb[i]=preb[i-1]+b[i];
	F(i,1,n)cin>>c[i],invc[i]=qpow(c[i],mod-2);
	F(i,1,n)tl[i]=tr[i]=i;
	F(i,1,n)F(j,i+1,n){
		if((j&1)&&qry(i,j)>=0)tl[i]=j;
		else if(!(j&1)&&qry(i,j)<=0)tl[i]=j;
		else break;
	}
	F(i,1,n)dF(j,i-1,1){
		if((j&1)&&qry(j,i)>=0)tr[i]=j;
		else if(!(j&1)&&qry(j,i)<=0)tr[i]=j;
		else break;
	}
	memset(nl,0,sizeof nl),memset(nr,0,sizeof nr);
	F(i,1,n)F(j,i,tl[i])if(qry(i,j)==0){ nl[i]=j;break; }
	F(i,1,n)dF(j,i,tr[i])if(qry(j,i)==0){ nr[i]=j;break; }
	F(i,1,n){
		rp[i][i-1]=1;
		F(j,i,n)rp[i][j]=1ll*rp[i][j-1]*c[j]%mod;
	}
	F(l,1,n){
		mn[l][l-1][0]=mn[l][l-1][1]=inf;
		pr[l][l-1][0]=pr[l][l-1][1]=0;
		F(r,l,n){
			F(i,0,1)pr[l][r][i]=pr[l][r-1][i];
			F(i,0,1)mn[l][r][i]=mn[l][r-1][i];
			chkmin(mn[l][r][r&1],b[r]),inc(pr[l][r][r&1],invc[r]);
		}
	}
	dp[0]=dp1[0]=1;
	F(r,1,n)F(l,1,r){
		int L=max(l,tr[r]),R=min(r,tl[l]);
		if(L>R)continue;
		const ll val=qry(l,r);
		if(val==0){
			if(nl[l]&&r>nl[l])continue;
			if(nr[r]&&l<nr[r])continue;
			inc(dp[r],dp[l-1]);
			chkmax(mxdp[r],mxdp[l-1]+qsumb(l,r));
			inc(dp1[r],1ll*dp1[l-1]*rp[l][r]%mod);
			continue;
		}
		if(nl[l])chkmin(R,nl[l]);
		if(nr[r])chkmax(L,nr[r]);
		if(val>0){
			if(!(L&1))++L;
			if(!(R&1))--R;
			if(L>R)continue;
			const int val=((R-L)>>1)+1;
			inc(dp[r],1ll*val*dp[l-1]%mod);
			chkmax(mxdp[r],mxdp[l-1]+qsumb(l,r)-mn[L][R][1]);
			inc(dp1[r],1ll*dp1[l-1]*rp[l][r]%mod*pr[L][R][1]%mod);
		} else{
			if(L&1)++L;
			if(R&1)--R;
			if(L>R)continue;
			const int val=((R-L)>>1)+1;
			inc(dp[r],1ll*val*dp[l-1]%mod);
			chkmax(mxdp[r],mxdp[l-1]+qsumb(l,r)-mn[L][R][0]);
			inc(dp1[r],1ll*dp1[l-1]*rp[l][r]%mod*pr[L][R][0]%mod);
		}
	}
	cout<<mxdp[n]<<' '<<dp1[n]<<'\n';
}

```
