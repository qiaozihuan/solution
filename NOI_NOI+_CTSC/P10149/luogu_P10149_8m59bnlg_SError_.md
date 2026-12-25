怎么计算 $a_i=a_k$ 时有多少对 $(i,j,k)$ 时是简单的，记 $[1,i]$ 中有 $b_i$ 个数比 $a_i$ 小，那么 $(i,k)$ 的贡献就是 $b_k-b_i$，用树状数组直接扫一遍就行。

然后考虑莫队。

若 $r$ 往右移动，要计算所有 $i\in[l,r)$ 且 $a_i=a_r$ 的 $(i,r)$ 的贡献。

记录 $[l,r)$ 中 $a_r$ 出现的次数，对每种 $a_i$ 的 $b$ 数组作前缀和 $s$，再记 $lp(r)$ 为 $[1,r)$ 中最大的使得 $a_i=a_r$ 的 $i$，$L(x)$ 为区间 $[l,r)$ 中最小的使得 $a_i=x$ 的 $i$。

那么答案变化量就是 $cnt_{a_r}\cdot b_r-(s_{lp(r)}-s_{lp(L(a_r))}))$。

同理左指针移动时类似地记录 $rp(l)$ 和 $R(a_l)$ 即可，变化量为 $(s_{R(a_l)}-s_l)-cnt_{a_l}\cdot b_l$。

$L(x)$ 和 $R(x)$ 可以在指针移动时维护，其他均可预处理。时间复杂度 $O(n\sqrt{n})$。

```cpp
#include<bits/stdc++.h>
#define ll long long 
#define N 500010
using namespace std;
int read(){
	int x=0,w=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')w=-1;ch=getchar();}
	while(isdigit(ch))x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	return x*w;
}
int n,m,B,a[N];
int lst[N],lp[N],rp[N];
int c[N],pref[N];
#define lb(x) x&-x
void add(int x){
	for(;x<=n;x+=lb(x))c[x]++;
}
int qry(int x){
	int ret=0;
	for(;x;x-=lb(x))ret+=c[x];
	return ret;
}
struct Q{
	int l,r,id;
	bool operator<(const Q &x)const{
		if(l/B!=x.l/B)return l<x.l;
		return (l/B)&1?r>x.r:r<x.r;
	}
}q[N];ll ans[N],sum;
int L[N],R[N];
ll s[N];int cnt[N];
void addr(int x){
	if(!L[a[x]])L[a[x]]=R[a[x]]=x;
	else R[a[x]]=x,sum+=1ll*cnt[a[x]]*pref[x]-s[lp[x]]+s[lp[L[a[x]]]];
	cnt[a[x]]++;
}
void addl(int x){
	if(!R[a[x]])L[a[x]]=R[a[x]]=x;
	else L[a[x]]=x,sum+=s[R[a[x]]]-s[x]-1ll*cnt[a[x]]*pref[x];
	cnt[a[x]]++;
}
void delr(int x){
	cnt[a[x]]--;
	if(L[a[x]]==x)L[a[x]]=R[a[x]]=0;
	else{
		sum-=1ll*cnt[a[x]]*pref[x]-s[lp[x]]+s[lp[L[a[x]]]];
		if(x==R[a[x]])R[a[x]]=lp[x];
	}
}
void dell(int x){
	cnt[a[x]]--;
	if(R[a[x]]==x)L[a[x]]=R[a[x]]=0;
	else{
		sum-=s[R[a[x]]]-s[x]-1ll*cnt[a[x]]*pref[x];
		if(x==L[a[x]])L[a[x]]=rp[x];
	}
}
int main(){
	n=read(),m=read(),B=sqrt(n);
	for(int i=1;i<=n;i++){
		a[i]=read();
		pref[i]=qry(a[i]-1),add(a[i]);
		s[i]=s[lst[a[i]]]+pref[i];
		if(lst[a[i]])rp[lst[a[i]]]=i;
		lp[i]=lst[a[i]],lst[a[i]]=i;
	}
	for(int i=1,l,r;i<=m;i++){
		l=read(),r=read();
		q[i]={l,r,i};
	}
	sort(q+1,q+1+m);
	for(int i=1,l=1,r=0;i<=m;i++){
		while(r<q[i].r)addr(++r);
		while(l>q[i].l)addl(--l);
		while(r>q[i].r)delr(r--);
		while(l<q[i].l)dell(l++);
		ans[q[i].id]=sum;
	}
	for(int i=1;i<=m;i++)
		printf("%lld\n",ans[i]);

	return 0;
}
```
