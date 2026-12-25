先破环成链，然后对新字符串建后缀数组，那么此时比较两个数的大小只需要比较它们的 $rk$。

观察到一个性质，就是数字的长度要么是 $\lceil\dfrac{n}{k}\rceil-1$，要么是 $\lceil\dfrac{n}{k}\rceil$。

考虑二分最大的数 $x$ 的 $rk$，因为 $x$ 最大，所以 $rk \leq rk_x$ 的数一定可以选 $\lceil\dfrac{n}{k}\rceil$ 位，所有 $rk>rk_x$ 的数只能选 $\lceil\dfrac{n}{k}\rceil-1$ 位，所以我们贪心地让拿的位最多。

那有小朋友就要问了：

要是拿的位数太多拿爆了怎么办？

我们此时可以把之前 $rk \leq rk_x$ 的数的位数减个 $1$ 嘛。
 
注意到不同的开始拿的位置可能导致不同的结果，那该从哪里开始？

一个显然的做法是枚举，肯定不行。

其实我们只需要枚举前 $\lceil\dfrac{n}{k}\rceil$ 位，因为再往下枚举的位置一定可以从前 $\lceil\dfrac{n}{k}\rceil$ 位转移过来，是一个类似循环节的东西。

```cpp
#include<bits/stdc++.h>
#define re register
#define mid ((l+r)>>1)
#define rep(x,a,b) for(re int (x)=(a);(x)<=(b);++(x))
#define per(x,a,b) for(re int (x)=(a);(x)>=(b);--(x))
using namespace std;
#define maxn 400010
int n,k;
string s;
#define v 400000
int sa[maxn],rk[maxn<<1],oldsa[maxn],oldrk[maxn<<1];
int cnt[maxn];
int len;
inline bool chck(int x){
	bool ok=false; 
	rep(i,1,len){
		int cnt=0;
		rep(j,1,k){//最多拿k次 
			int now=(i+cnt-1)%n+1;
			if(rk[now]>x)cnt+=(len-1);
			else cnt+=len; 
	    }
		ok|=(cnt>=n);
	}
	return ok;
}
int ans;
int b[maxn];
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>k;
	len=ceil(1.0*n/k);
	cin>>s;
	n+=n,s=" "+s+s;
	rep(i,1,n)++cnt[rk[i]=s[i]];
	rep(i,1,v)cnt[i]+=cnt[i-1];
	per(i,n,1)sa[cnt[rk[i]]--]=i;
	memcpy(oldrk,rk,sizeof rk);
	for(re int i=1,p=0; i<=n; ++i) {
		if(oldrk[sa[i]]==oldrk[sa[i-1]])rk[sa[i]]=p;
		else rk[sa[i]]=++p;
	}
	for(re int w=1; w<=n; w<<=1) {
		memset(cnt,0,sizeof cnt);
		memcpy(oldsa,sa,sizeof sa);
		rep(i,1,n)++cnt[rk[sa[i]+w]];
		rep(i,1,v)cnt[i]+=cnt[i-1];
		per(i,n,1)sa[cnt[rk[oldsa[i]+w]]--]=oldsa[i];
		memset(cnt,0,sizeof cnt);
		memcpy(oldsa,sa,sizeof sa);
		rep(i,1,n)++cnt[rk[sa[i]]];
		rep(i,1,v)cnt[i]+=cnt[i-1];
		per(i,n,1)sa[cnt[rk[oldsa[i]]]--]=oldsa[i];
		memcpy(oldrk,rk,sizeof rk);
		for(re int i=1,p=0; i<=n; ++i) {
			if(oldrk[sa[i]]==oldrk[sa[i-1]]&&oldrk[sa[i]+w]==oldrk[sa[i-1]+w])rk[sa[i]]=p;
			else rk[sa[i]]=++p;
		}
	}
	int l=1,r=n;
	n>>=1;
	while(l<=r){
		if(chck(mid))ans=mid,r=mid-1;
		else l=mid+1;
	}
	rep(i,1,len)cout<<s[sa[ans]+i-1];//ans=rk[i],sa[ans]=i
	return 0;
}
/*
input:

output:


*/


```
