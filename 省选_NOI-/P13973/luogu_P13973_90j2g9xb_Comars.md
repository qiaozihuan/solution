很棒的一道题。

首先我们发现 $max$ 与 $min$ 如果都在变化的话就会很难做，于是我们考虑固定 $min$，那么不难想出使用单调栈对于每一个 $i$ 来维护出左边第一个比 $a_i$ 小的和右边第一个比 $a_i$ 大的。

接下来我们可以思考一下原序列有什么优秀的性质，发现如果我们固定 $a_i$，他所有产生贡献的商 $\left\lfloor\frac{\max}{\min}\right\rfloor \le \left\lfloor\frac{\max(a_1,a_2,\ldots,a_n)}{a_i}\right\rfloor$。那么最有只有 $\sum\limits_{i=1}^{c} \left\lfloor\frac{c}{i}\right\rfloor$ 个不同的点对 $(i,\left\lfloor\frac{\max(a_l,a_{l+1},\ldots,a_r)}{a_i}\right\rfloor)$ 会对答案产生贡献，这个点对个数是 $O(c\ln(c))$ 量级的，其中 $c=\max(a_1,a_2,\ldots,a_n)$。

接下来就变成了该如何高效统计所有点对对答案产生的贡献，现在假设我们知道了 $\min(a_l,a_{l+1},\ldots,a_r)=i$，$\left\lfloor\frac{\max}{\min}\right\rfloor=j$，问题就变成了点对 $(i,j)$ 能对答案产生多少贡献。设 $i$ 左边第一个大于等于 $i\times j$ 的下标为 $lnpos$，右边第一个大于等于 $i\times j$ 的下标为 $rnpos$，左边第一个大于等于 $i\times (j+1)$ 的下标为 $lpos$，右边第一个大于等于 $i\times (j+1)$ 的下标为 $rpos$。我们可以发现对于所有 $\min(a_l,a_{l+1},\ldots,a_r)=a_i$ 且 $\left\lfloor\frac{\max(a_{l},a_{l+1},\ldots,a_{r})}{\min(a_{l},a_{l+1},\ldots,a_{r})}\right\rfloor=j$ 的区间 $[l,r]$，要么 $lpos<l\le lnpos$，要么 $rnpos\le r<rpos$，容斥一下就可以知道这样的区间有 $(lnpos-lpos)\times (rpos-i)+(rpos-rnpos)\times (i-lpos)-(rpos-rnpos)\times (lnpos-lpos)$ 个。

问题转化为了该如何快速的求出 $i$ 左（右）边第一个大于等于 $k$ 的 $a_j$，不难想到可以维护一个区间 $max$ 的 $st$ 表，对下标进行二分，这样每次查找时间复杂度是 $O(\log(n))$ 的。

总时间复杂度 $O(c\ln(c)\log(n))$，由于时限给到了 $3$ 秒，所以可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int st[300005][20],n,a[300005],l[300005],r[300005],lg2[300005],c,ans;
stack<int>s;
int query(int L,int R){
	int lglen=lg2[R-L+1];
	return max(st[L][lglen],st[R-(1<<lglen)+1][lglen]);
}
int findlmax(int x,int d){
	int l=1,r=x;
	while(r-l>3){
		int mid=(l+r)>>1;
		if(query(mid,x)<d) r=mid;
		else l=mid;
	}
	for(int i=r;i>=l;i--)
		if(query(i,x)>=d) return i;
	return 0;
}
int findrmax(int x,int d){
	int l=x,r=n;
	while(r-l>3){
		int mid=(l+r)>>1;
		if(query(x,mid)<d) l=mid;
		else r=mid;
	}
	for(int i=l;i<=r;i++)
		if(query(x,i)>=d) return i;
	return n+1;
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],st[i][0]=a[i],c=max(c,a[i]);
	for(int i=2;i<=n;i++) lg2[i]=lg2[i>>1]+1;
	for(int i=1;(1<<i)<=n;i++)
		for(int j=1;j+(1<<i)-1<=n;j++) st[j][i]=max(st[j][i-1],st[j+(1<<(i-1))][i-1]);
	for(int i=1;i<=n;i++){
		while(s.size()&&a[s.top()]>=a[i]) s.pop();
		l[i]=(s.size()?s.top():0);s.push(i);
	}
	while(s.size()) s.pop();
	for(int i=n;i>=1;i--){
		while(s.size()&&a[s.top()]>=a[i]) s.pop();
		r[i]=(s.size()?s.top():n+1);s.push(i);
	}
	for(int i=1;i<=n;i++){
		int lpos=l[i],rpos=r[i];
		for(int j=c/a[i];j>=2;j--){
			int lnpos=findlmax(i-1,a[i]*j),rnpos=findrmax(i+1,a[i]*j);
			if(lnpos>lpos) ans+=j*(lnpos-lpos)*(rpos-i);
			if(rnpos<rpos) ans+=j*(rpos-rnpos)*(i-lpos);
			if(lnpos>lpos&&rnpos<rpos) ans-=j*(lnpos-lpos)*(rpos-rnpos);
			if(lnpos>lpos) lpos=lnpos;
			if(rnpos<rpos) rpos=rnpos;
		}
		ans+=(rpos-i)*(i-lpos);
	}
	cout<<ans;
}
```
