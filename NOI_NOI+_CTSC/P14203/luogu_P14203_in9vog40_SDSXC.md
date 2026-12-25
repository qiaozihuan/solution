感谢 irris 的提醒，之前的代码实现上有些问题导致复杂度多了个 $\log n$，现已修改为严格 $O(n)$ 的实现。

造了一堆卡 $O(n\log n) \sim O(n\log^3 n)$ 的数据，然后根本没人写。

题意概述：给定一个序列，求 $\operatorname{mex}$ 大于绝对众数的区间数量，绝对众数不存在时视作 $+\infty$，复杂度 $O(n)$。

考虑枚举绝对众数 $x$，因为一个区间最多一个绝对众数，所以不会重复计数。

将 $a_i=x$ 的位置视为 $1$，$a_i\neq x$ 的位置视作 $-1$，求出前缀和，记作 $s$，然后 $[l,r]$ 绝对众数为 $x$ 相当于该区间和大于 $0$，也就是 $s_r-s_{l-1}>0$。然后 $\operatorname{mex}>x$ 的限制可以对每个 $l$ 求出最小的 $r$ 满足 $\operatorname{mex}(l,r)>x$，记作 $lim_l$。$s,lim$ 显然都可以 $O(n)$ 求出。

然后相当于要求 $r\geq lim_l,s_r>s_{l-1}$ 的 $[l,r]$ 个数，从左向右扫描 $l$，开个树状数组维护 $r\geq lim_l$ 的 $s_r$，$l\gets l+1$ 时删掉 $r\in [lim_l,lim_{l+1})$ 的 $s_r$，是 $O(n\log n)$ 的。

注意到 $|s_l-s_{l-1}|=1$，所以维护 $>s_{l-1}$ 的 $s_r$ 并不需要树状数组，开个桶维护。以 $s_l=s_{l-1}+1$ 为例，只需要先删除 $r\in [lim_l,lim_{l+1})$ 的 $s_r$，然后剩下的里面只有 $s_r=s_{l-1}$ 的由合法变为不合法，直接减掉即可。

这样就可以做到 $O(nV)$，然后注意到只有 $cnt_x> x$ 的才有贡献，剪枝完就是 $O(n\sqrt n)$。

考虑如何进一步优化到 $O(n)$ 注意到以 $x$ 为绝对众数的区间的并总长度不超过 $3cnt_x$。因为每增加一个 $x$，最多增加这个位置本身，以及将这个位置所在的区间像左右扩展一格。对每个 $x$ 找到这总长度 $O(cnt_x)$ 的区间，然后对每个区间跑前述算法，总复杂度 $O(\sum cnt_x)=O(n)$，这个可以把添加的区间放到栈里简单维护。

代码，为了方便实现，找的区间大小上界实际是 $4cnt_x$。

```cpp
#include<bits/stdc++.h>
#define N 3000009
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second
#define mp make_pair
using namespace std;
int n,a[N];
ll ans;
pii stk[N];int tp;
int lst[N],pre[N],cnt[N],cnt2[N<<1],nxt[N],nxt2[N],lim[N],s[N];
void solve(int l,int r,int x){
	s[l-1]=0;for(int i=l;i<=r;i++)s[i]=s[i-1]+((a[i]==x)?1:-1);
	for(int i=r;i>=l;--i)nxt[i]=nxt2[a[i]],nxt2[a[i]]=i;
	for(int i=r;i>=l;--i)nxt2[a[i]]=n+1;
	int k=0,li=l-1;
	while(k<x&&li<r){
		++li;cnt2[a[li]]++;
		while(cnt2[k])++k;
	}for(int i=l;i<=li;i++)cnt2[a[i]]--;
	if(li==r&&k<x)return;
	for(int i=l;i<=r;i++){lim[i]=li;if(a[i]<x)li=max(li,nxt[i]);li=max(li,i);}
	ll sum=0;
	for(int i=l;i<=r;i++)cnt2[N+s[i]]++,sum+=(s[i]>0);
	for(int i=l,k=l;i<=r;i++){
		if(lim[i]>r)break;
		while(k<lim[i])cnt2[N+s[k]]--,sum-=(s[k]>s[i-1]),++k;
		ans+=sum;if(s[i]>s[i-1])sum-=cnt2[N+s[i]];else sum+=cnt2[N+s[i-1]];
	}
	for(int i=l;i<=r;i++)cnt2[N+s[i]]=0;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n;for(int i=1;i<=n;i++)cin>>a[i],pre[i]=lst[a[i]],lst[a[i]]=i,nxt2[i]=n+1,cnt[a[i]]++;
	for(int i=0;cnt[i];++i){
		if(cnt[i]<i)continue;
		for(int j=lst[i];j;j=pre[j]){
			if(tp&&stk[tp].fi==j+1)stk[tp].fi=j;
			else if(!tp||(j<stk[tp].fi))stk[++tp]=mp(j,j);
			else{
				if(stk[tp].se!=n)stk[tp].se++;
				if(tp>=2&&stk[tp-1].fi==stk[tp].se+1)tp--,stk[tp].fi=stk[tp+1].fi;
				if(stk[tp].fi!=1)stk[tp].fi--;
			}
			if(stk[tp].se!=n)stk[tp].se++;
			if(tp>=2&&stk[tp-1].fi==stk[tp].se+1)tp--,stk[tp].fi=stk[tp+1].fi;
			if(stk[tp].fi!=1)stk[tp].fi--;
		}
		while(tp){
			int l=stk[tp].fi,r=stk[tp].se;
			solve(l,r,i);--tp;
		}
	}
	cout<<ans<<"\n";
	return 0;
}
```
