小清新计数题。

直接统计出每个极长颜色段限制比较复杂不太好搞，考虑去掉极长这个限制。

注意到一个长度为 $len_i$ 极长颜色段有 $\frac{len_i(len_i-1)}{2}$ 个子颜色段。然后有 $\sum len_i^2=2\sum \frac{len_i(len_i-1)}{2}+\sum len_i=2\sum \frac{len_i(len_i-1)}{2}+n$。所以只需要统计出不一定极长的颜色段个数的和期望，就可以简单算出权值的期望。

令 $pre_i$ 表示 $a_{[1,i]}$ 随便填的方案数，$suf_i$ 表示 $a_{[i,n]}$ 随便填的方案数，这两个显然都可以 $O(n)$ 简单预处理出来。然后拆下贡献，枚举每个子段 $[x,y]$ 考虑 $[x,y]$ 为一个颜色段的序列数，显然是 $pre_{x-1}suf_{y+1}\max(0,\min\limits_{j\in[x,y]}r_i-\max\limits_{j\in[x,y]}l_i+1)$。

所以要算的就是 $\sum\limits_{1\leq x\leq y\leq n} pre_{x-1}suf_{y+1}\max(0,\min\limits_{j\in[x,y]}r_i-\max\limits_{j\in[x,y]}l_i+1)$。

考虑对 $y$ 扫描线，然后维护出 $\sum pre_{x-1}\max(0,\min\limits_{j\in[x,y]}r_i-\max\limits_{j\in[x,y]}l_i+1)$。首先如果没有对 $0$ 取 $\max$ 这个操作的话是单调栈板子，加上的话注意到满足 $\min\limits_{j\in[x,y]}r_i-\max\limits_{j\in[x,y]}l_i+1\geq 0$ 的是一个形如 $[lim,y]$ 的区间，且 $lim$ 单调不减，直接双指针即可。

代码，看起来很赤石实则不难写。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define p 998244353ll
#define N 2000009
using namespace std;
ll pre[N],suf[N],ans;
int L[N],R[N];
int n;
ll qpow(ll x,ll y){
	ll z=1;while(y){
		if(y&1)z=z*x%p;
		x=x*x%p;y>>=1;
	}return z;
}
int ql[N],qr[N],hdl,hdr,tal,tar,lim;
ll sml[N],smr[N],sl,sr;
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n;for(int i=1;i<=n;i++)cin>>L[i]>>R[i],++R[i];
	pre[0]=1;for(int i=1;i<=n;i++)pre[i]=pre[i-1]*(R[i]-L[i])%p;
	suf[n+1]=1;for(int i=n;i;--i)suf[i]=suf[i+1]*(R[i]-L[i])%p;
	hdl=hdr=lim=1;
	for(int i=1;i<=n;i++){
		while(tal>=hdl&&L[ql[tal]]<=L[i]){
			sl-=sml[ql[tal]]%p*L[ql[tal]]%p;
			sml[i]+=sml[ql[tal]]%p;--tal;
		}(sml[i]=sml[i]+pre[i-1])%p;sl=(sl%p+sml[i]*L[i]%p+p)%p;ql[++tal]=i;
		while(tar>=hdr&&R[qr[tar]]>=R[i]){
			sr-=smr[qr[tar]]%p*R[qr[tar]]%p;
			smr[i]+=smr[qr[tar]]%p;--tar;
		}(smr[i]=smr[i]+pre[i-1])%p;sr=(sr%p+smr[i]*R[i]%p+p)%p;qr[++tar]=i;
		int x=0;
		if(L[ql[hdl]]>R[i]){
			int t=hdl;while(L[ql[t]]>R[i])++t;x=ql[t-1];
		}
		else if(R[qr[hdr]]<L[i]){
			int t=hdr;while(R[qr[t]]<L[i])++t;x=qr[t-1];
		}
		while(lim<=x){
			sl-=L[ql[hdl]]*pre[lim-1]%p;
			sml[ql[hdl]]+=p-pre[lim-1];
			sr-=R[qr[hdr]]*pre[lim-1]%p;
			smr[qr[hdr]]+=p-pre[lim-1];
			if(ql[hdl]==lim)++hdl;
			if(qr[hdr]==lim)++hdr;++lim;
		}sr=(sr%p+p)%p;sl=(sl%p+p)%p;
		ans+=(sr-sl+p)*suf[i+1]%p;
	}
	ans%=p;ans=ans*2*qpow(pre[n],p-2)%p;ans=(ans+p-n)%p;
	cout<<ans<<"\n";return 0;
}
```
