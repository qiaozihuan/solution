调了两个小时赛后发现前缀和数组忘记前缀和了。

### 思路

首先 $n^2=2\cdot{n\choose2}+n$，令 $pre_x=\prod\limits_{i=1}^{x}r_i-l_i+1,suf_x=\prod\limits_{i=x}^{n}r_i-l_i+1$，则一个点对 $(x,y)$ 的贡献为 $\max(\min\limits_{i=x}^{y}r_i-\max\limits_{i=x}^{y}l_i+1,0)\cdot pre_{x-1}\cdot suf_{y+1}$，对 $y$ 进行扫描线，令 $res=\sum\limits_{i=1}^{y}max(\min\limits_{j=i}^{y}r_j-\max\limits_{j=i}^{y}l_j+1,0)\cdot pre_{i-1}$，则贡献为 $res\cdot suf_{y+1}$，用单调栈 $stR$ 和 $stL$ 分别维护每个点到 $y$ 的 $\min r_i$ 和 $\max l_i$，维护 $sumL_x=\sum\limits_{i=1}^{x}l_{stL_i}\cdot\sum\limits_{j=stL_{i-1}+1}^{stL_i}pre_{j-1},sumR_x=\sum\limits_{i=1}^{x}(r_{stR_i}+1)\cdot\sum\limits_{j=stR_{i-1}+1}^{stR_i}pre_{j-1}$，然后 $res$ 就可以维护了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod=998244353;
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,pre[2000010],suf[2000010],sum[2000010],stL[2000010],sumL[2000010],sumR[2000010],topL,stR[2000010],topR;struct Info{int l,r;}a[2000010];
int qpow(int x,int y){int ans=1;for(;y;y>>=1,x=x*x%mod) if(y&1) ans=ans*x%mod;return ans;}
signed main(){
	n=read();for(int i=1;i<=n;i++) a[i]={read(),read()+1};pre[0]=1;for(int i=1;i<=n;i++) pre[i]=pre[i-1]*(a[i].r-a[i].l)%mod;
	sum[1]=1;for(int i=2;i<=n;i++) sum[i]=(sum[i-1]+pre[i-1])%mod;suf[n+1]=1;for(int i=n;i;i--) suf[i]=suf[i+1]*(a[i].r-a[i].l)%mod;
	int ans=0,now=a[1].r-a[1].l;stL[topL=1]=1;sumL[1]=a[1].l;stR[topR=1]=1;sumR[1]=a[1].r;
	for(int i=2;i<=n;i++){
		auto calc=[&](int L,int R,int v){
			if(L>R) return 0ll;
			int tmp=0,res=0;
			{
				int l=1,r=topR,mid;auto check=[&](int x){return a[stR[x]].r>v;};
				while(l<=r) check(mid=l+r>>1)?res=mid,r=mid-1:l=mid+1;
				if(!res||R<stR[res-1]+1) return 0ll;(tmp-=v*(sum[R]-sum[max(stR[res-1]+1,L)-1]+mod)%mod-mod)%=mod;
			}
			if(stR[res]<L) res=lower_bound(stR+1,stR+1+topR,L)-stR;
			int Res=topR;
			{
				int l=1,r=topR,mid;auto check=[&](int x){return stR[x]>=R;};
				while(l<=r) check(mid=l+r>>1)?Res=mid,r=mid-1:l=mid+1;
			}
			(tmp+=sumR[Res]-sumR[res-1]+mod)%=mod;(tmp-=a[stR[Res]].r*(sum[stR[Res]]-sum[R])%mod-mod)%=mod;
			if(stR[res-1]+1<=L) (tmp-=a[stR[res]].r*(sum[L-1]-sum[stR[res-1]])%mod-mod)%=mod;return tmp;
		};while(topL&&a[stL[topL]].l<=a[i].l){(now-=calc(stL[topL-1]+1,stL[topL],a[stL[topL]].l)-mod)%=mod;topL--;}
		(now+=calc(stL[topL]+1,i-1,a[i].l))%=mod;stL[++topL]=i;sumL[topL]=(sumL[topL-1]+a[i].l*(sum[i-1]-sum[stL[topL-1]]+mod)%mod)%mod;
		auto Calc=[&](int L,int R,int v){
			if(L>R) return 0ll;
			int tmp=0,res=0;
			{
				int l=1,r=topL,mid;auto check=[&](int x){return a[stL[x]].l<v;};
				while(l<=r) check(mid=l+r>>1)?res=mid,r=mid-1:l=mid+1;
				if(!res||R<stL[res-1]+1) return 0ll;(tmp+=v*(sum[R]-sum[max(stL[res-1]+1,L)-1]+mod)%mod)%=mod;
			}
			if(stL[res]<L) res=lower_bound(stL+1,stL+1+topL,L)-stL;
			int Res=topL;
			{
				int l=1,r=topL,mid;auto check=[&](int x){return min(stL[x],i-1)>=R;};
				while(l<=r) check(mid=l+r>>1)?Res=mid,r=mid-1:l=mid+1;
			}
			(tmp-=sumL[Res]-sumL[res-1]-mod)%=mod;(tmp+=a[stL[Res]].l*(sum[min(stL[Res],i-1)]-sum[R])%mod)%=mod;
			if(stL[res-1]+1<=L) (tmp+=a[stL[res]].l*(sum[L-1]-sum[stL[res-1]]+mod)%mod)%=mod;return tmp;
		};while(topR&&a[stR[topR]].r>=a[i].r){(now-=Calc(stR[topR-1]+1,stR[topR],a[stR[topR]].r)-mod)%=mod;topR--;}
		(now+=Calc(stR[topR]+1,i-1,a[i].r))%=mod;sumL[topL]=(sumL[topL-1]+a[i].l*(sum[i]-sum[stL[topL-1]]+mod)%mod)%mod;
		stR[++topR]=i;sumR[topR]=(sumR[topR-1]+a[i].r*(sum[i]-sum[stR[topR-1]]+mod)%mod)%mod;
		(ans+=now*suf[i+1]%mod)%=mod;(now+=(a[i].r-a[i].l)*pre[i-1]%mod)%=mod;
	}cout<<(2*ans%mod*qpow(pre[n],mod-2)%mod+n)%mod;
	return 0;
}
```
