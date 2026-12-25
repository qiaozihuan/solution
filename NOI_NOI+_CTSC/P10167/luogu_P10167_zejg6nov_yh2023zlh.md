好题。

---

首先我们注意到 $x$ 的十进制位数不同，式子有极大的区别，所以考虑先枚举 $x$ 的位数 $d$。

“所有情况的和”有子问题结构，考虑 dp。但是我们甚至不能确定 $x$！所以 dp 的状态应该是含 $x$ 的表达式，更准确的，应该是含 $x$ 的多项式，因为这里只有加和乘。

把 $s$ 用问号切成 $n+1$ 个数，编号 $[0,n]$。设 $dp_i$ 是走到第 $i$ 个数时所有情况和，先确定 $dp_0$，然后从 $1$ 开始转移。

我们枚举上个乘号在哪（假设在第 $j$ 个数后面），然后用 $dp_j$ 乘上一个系数转移过来。这个系数就是把 $j+1$ 到 $i$ 的所有数中间搞一个 $x$ 拼起来的大数，是一个关于 $x$ 的一次函数。

于是转移如下：

$$dp_i=(a_{0,i}x+b_{0,i})+\sum_{j=0}^{i-1} dp_j(a_{j+1,i}x+b_{j+1,i})$$

其中 $a_{i,j}$ 为一次性系数，$b_{i,j}$ 为零次项系数。

但是 $dp_i$ 是个长度 $O(n)$ 的信息，直接转 $O(n^3)$，这咋办？

其实系数有递推关系，$i$ 对 $j$ 的系数和 $i-1$ 对 $j$ 的系数差不太多，或者说是应该有普遍的转换规律。以下不妨设 $sum_i$ 为 $[0,i]$ 内的所有 $dp$ 值的和，$cnta_i=\sum_{j=0}^{i-1} dp_j a_{j+1,i}$，$cntb_i=\sum_{j=0}^{i-1} dp_jb_{j+1,i}$，第 $i$ 个被问号划分出的数是 $c_i$，大小为 $len_i$。


有

$$cnta_i=10^{len_i}(sum_{i-2}+10^d cnta_{i-1})$$

$$cntb_i=10^{len_i+d}cntb_{i-1}+c_i sum_{i-1}$$

过程平凡。（真的是平凡的 QAQ）

---

最后我们知道了 $dp_n$，这时要求一个 $\sum_{i=l} ^ {r} i^k$，对 $dp_n$ 的各系数求一下就是答案。

转换一下，设 

$$f_n(V)=\sum_{i=1}^{V} i^n$$

这会是一个关于 $V$ 的 $n+1$ 次多项式。我会拉格朗日插值法！

$$f_n(V)=\sum_{t=0}^{n+1}(\sum_{i=0}^{t}i^n)(\prod_{j \in [0,n+1] \wedge j \ne t} \frac{V-j}{t-j})$$

预处理一下小值域的 $i^n$ 的前缀和，维护一下后面的系数就做完了。

:::success[代码]
```cpp
/*
123?13?23
1 10
*/
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=2007,mod=1e9+7;
int n,m,len[N];
ll l,r,L,R,ans,mi[N+20],dp[N][N],sum[N],c[N],h,a,b;
ll cnta[N],cntb[N],num[N][N],inv[N],wl[N],wr[N];//i^j
string s;
ll f_pow(ll a,ll b){
	ll w=a,ans=1;
	while(b){
		if(b&1) ans*=w,ans%=mod;
		w*=w,w%=mod,b>>=1;
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	mi[0]=1;
	for(int i=1;i<N;i++){
		mi[i]=mi[i-1]*10%mod;
		inv[i]=f_pow(i,mod-2);
	}
	cin>>s,m=s.size();
	int d=0;
	for(int i=0;i<m;i++){
		if(s[i]=='?') d++;
		else len[d]++,c[d]=(c[d]*10+s[i]-'0')%mod;
	}
	n=d;//[0,n]
	cin>>L>>R;
	for(int i=0;i<N;i++){
		num[i][0]=1;
		for(int j=1;j<N;j++){
			num[i][j]=(num[i][j-1]*i)%mod;
		}
	}
	for(int j=0;j<N;j++){
		for(int i=1;i<N;i++){
			(num[i][j]+=num[i-1][j])%=mod;
		}
	}
	h=1;
	for(int k=1;k<=18;k++){//[10^{i-1},10^i)
		h*=10,l=max(L,h/10),r=min(R,h-1);
		if(l>r) continue;
		l--;
		for(int i=0;i<=n;i++) cnta[i]=cntb[i]=sum[i]=0;
		dp[0][0]=c[0],sum[0]=c[0],a=0,b=c[0];
		//cout<<k<<":\n";
		for(int i=1;i<=n;i++){
			a=(a*mi[k]+1)%mod*mi[len[i]]%mod;
			b=(b*mi[k+len[i]]%mod+c[i])%mod;
			for(int j=0;j<=n;j++){
				cnta[j]=(cnta[j]*mi[k]%mod+sum[j]
				-dp[i-1][j]+mod)%mod*mi[len[i]]%mod;
				cntb[j]=(c[i]*sum[j]%mod+cntb[j]*
				mi[k+len[i]]%mod)%mod;
			}
			//(cntb[0]+=c[i])%=mod;
			for(int j=0;j<=n;j++){
				dp[i][j]=((j?cnta[j-1]:0)+cntb[j])%mod;
				if(j==0) dp[i][j]=(dp[i][j]+b)%mod;
				if(j==1) dp[i][j]=(dp[i][j]+a)%mod;
				(sum[j]+=dp[i][j])%=mod;
			}
			/*for(int j=0;j<=n;j++){
				cout<<dp[i][j]<<" ";
			}
			cout<<'\n';*/
		}
		wr[0]=wl[0]=1;
		for(int i=0;i<=n;i++){
			wl[i+1]=wr[i+1]=1;
			/*if(i==0){
				ans=(ans+(r-l)%mod*dp[n][0])%mod;
				continue;
			}*/
			for(int j=0;j<=i;j++){
				(wr[j]*=(r-i-1+mod)%mod*
				inv[i+1-j]%mod)%=mod;
				wr[j]=(mod-wr[j])%mod;
				(wl[j]*=(l-i-1+mod)%mod*
				inv[i+1-j]%mod)%=mod;
				wl[j]=(mod-wl[j])%mod;
				(wr[i+1]*=(r-j+mod)%mod*
				inv[i+1-j]%mod)%=mod;
				(wl[i+1]*=(l-j+mod)%mod*
				inv[i+1-j]%mod)%=mod;
			}
			for(int j=0;j<=i+1;j++){
				ans+=num[j][i]*(wr[j]-wl[j])%mod
				*dp[n][i]%mod;
				ans=(ans+mod)%mod;
			}
		}
		//cout<<ans<<'\n';
	}
	cout<<ans;
	return 0;
}
```

:::
