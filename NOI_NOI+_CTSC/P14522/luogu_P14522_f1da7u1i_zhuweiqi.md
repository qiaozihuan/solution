结论 $1$：

最后一次操作一定是两个数的 $x\ominus y$，而还原成三个数时，与其让 $x\ominus z$，不如让 $y\ominus z$，因此题意可以转换为：任意选定两个数 $x,y$，先让 $y$ 与剩下的数各进行一次 $\ominus$ 操作，最后再求 $x\ominus y$ 的值。此时我们称 $x$ 为被减数，原来的 $y$ 为基数，最终的 $y$ 为减数。

结论 $2$：当区间长度 $\geq 27$ 时，答案即为区间最大值。

更深入的理解一下：假设我们已经钦定被减数 $x$，最终 $y$ 会变成什么，显然当一个二进制位中 $y$ 的这位为 $1$，除去 $x,y$ 的以外，其余数的这位全部为 $0$ 时才对减数有贡献，那么这一位在被减数为 $x$ 的意义下是被 $y$ 独占的。一个减数最终要大于零，显然至少要有一位是独占的，最坏情况下 $25$ 个二进制位都被不同的基数独占，因此当数不少于 $27$ 个时，减数总能选择 $0$，答案即为最大值。

那么如何维护区间长度 $\leq 26$ 的答案呢？

被减数 $x$ 是要枚举的，不妨令左端点为 $l$，然后右端点扫过去，假如把一个数独占的位用状压刻画出来，我们会发现这个值越小越优。首先，$x$ 没有的位对减数没有影响，不用考虑独占情况。此时 $x\ominus z=x-z$，显然 $z$ 越小越好。

用状压记录此时还没被任何一个 $y$ 独占和被独占的二进制位，容易用二进制位与处理出这一轮刚被独占和由独占变为不独占的位，用 $\mathrm{lowbit}$ 优化后，每个二进制位最多被操作两次，不会产生额外的时间复杂度。其余部分是简单的，令 $V=2^{25}$ 为值域，则时间复杂度为 $O(n\log^2V)$。

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=2e5+5,mod=998244353;
int a[N],st[N],d[N],fs[N],mat[1<<25],tp=0;
int lowbit(int x){return x&(-x);}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,nw=0,ans=0;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],ans+=a[i];
	a[n+1]=mod,st[1]=n+1,tp=1,ans%=mod;
	for(int i=n;i>=1;i--){
		while(a[i]>a[st[tp]]) nw-=(st[tp-1]-st[tp])*a[st[tp]],tp--;
		nw+=(st[tp]-i)*a[i],st[++tp]=i;
		int j=min(n,i+26),tmp=nw,maxs=0;
		for(int k=i;k<=j;k++) maxs=max(maxs,a[k]),tmp-=maxs,fs[k]=0;
		ans=(ans+tmp)%mod;
		for(int k=i;k<=j;k++){
			int al=a[k],hav=0,mins=a[k],h,u;
			for(int o=i;o<=j;o++){
				if(o==k){fs[o]=max(fs[o],a[k]^mins);continue;}
				h=a[o]&hav,hav^=h;
				while(h) u=lowbit(h),d[mat[u]]^=u,mins=min(mins,d[mat[u]]),h^=u;
				h=a[o]&al,al^=h,hav|=h,d[o]=h,mins=min(mins,h);
				while(h) u=lowbit(h),mat[u]=o,h^=u;
				if(o>k) fs[o]=max(fs[o],a[k]^mins);
			}
		}
		for(int k=i;k<=j;k++) ans=(ans+fs[k])%mod;
	}
	cout<<ans;
    return 0;
}
```
