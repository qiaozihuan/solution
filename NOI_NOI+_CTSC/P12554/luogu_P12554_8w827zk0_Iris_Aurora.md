> 给定长度为 $n$ 的数组 $a$。
>
> $q$ 次操作，每次操作是以下两种类型之一：
>
> - `1 l r`：计算由 $[a_l,a_{l+1},\dots ,a_r]$ 组成的数组的权值。
>
> - `2 x v`：将 $a_x$ 修改为 $v$。
>
> 对于长度为 $m$ 的数组 $c$ 的一种划分方式
>
> （将 $c$ 划分为 $k(k\in [1,m])$ 段，$[c_{1},\dots,c_{p_1}],[c_{p_1+1},\dots,c_{p_2}],[c_{p_{k-1}+1}+\dots,c_{p_k}]$（其中 $1\le p_1<p_2<\dots<p_{l-1}<p_k=n$））
>
> 它的权值为 $\min\{|c_1+\dots+c_{p_1}|,|c_{p_1+1}+\dots+c_{p_2}|,\dots,|c_{p+{k-1}+1}+\dots +c_{p_k}|\}$。
>
> 数组 $c$ 的权值定义为所有可能的划分方式中权值的最大值。
>
> $1\le n,q\le 10^6,-10^9\le a_i\le 10^9$。



题目等价于寻找一种划分方案，使得分段后各段和的绝对值的最小值最大。

我们维护前缀和数组 $s_i=\sum_{j=1}^i a_i$。

那么子区间 $[l,r]$ 的和可以表示为 $s_{r}-s_{l-1}$，修改 $a_x$ 会使得 $s_x\sim s_n$ 发生变化，这是一个区间修改操作。

首先我们分出的段一定是和正负交替的，因为如果相邻两段正负性相同那么合并它们一定严格不劣。

我们假设我们分了 $4$ 段，为【正，负，正，负】，其他情况同理。

假设这四段的和分别为 $A,B,C,D$，权值为 $\min\{|A|,|B|,|C|,|D|\}$。

我们讨论 $B,C$ 的绝对值大小：

- $|B|\le|C|$：我们合并前三段，则新的权值为 $\min\{|A-B+C|,|D|\}$，显然 $|A-B+C|\ge |A|$。
- $|B|>|C|$：我们合并后三段，则新的权值为 $\min\{|A|,| -(B-C+D)|\}$，显然 $|B-C+D|>|D|$。

所以此时新划分的权值严格不劣于旧的划分。

于是我们发现一个区间的最大权值，只可能在以下三种情况中取到：

- 分 $1$ 段，权值为 $s_r-s_{l-1}$。

- 分 $2$ 段：

  - 【正，负】：我们记分割点为 $k$，那么我们希望 $s_k-s_l$ 越大越好，$s_r-s_{k}$ 越小越好，所以 $s_k$ 是前缀最大值，然后权值是 $\min\{s_k-s_{l},-(s_r-s_k)\}=s_k-\max(s_l,s_r)$。

    （对于正确性，如果存在一个有效的正负分割，那么一定存在 $s_k\ge \max(s_l,s_r)$，否则会计算出负数，不影响答案，下面的分割同理）。

  - 【负，正】：我们记分割点为 $k$，那么我们希望 $s_k-s_l$ 越小越好，$s_r-s_{k}$ 越大越好，所以 $s_k$ 是前缀最小值，然后权值是 $\min\{-(s_k-s_{l}),s_r-s_k\}=\min(s_l,s_r)-s_k$。

- 分 $3$ 段：

  假设总和 $s_r-s_{l-1}\ge 0$，我们倾向于构造【正，负，正】，

  于是我们令 $pre_i$ 表示 $[l,i]$ 区间最大的 $s$，$suf_i$ 表示 $[i,r]$ 区间最小的 $s$。

  于是我们需要找到一个位置 $k$，使得 $pre_k-s_{l-1}$ 和 $s_r-suf_{k+1}$ 平衡（即差尽可能小，因为最小值肯定在第 $1,3$ 段取到）。

  （为什么一定在 $1,3$ 段取到最小值，因为我们设三段和为 $A,B,C$，若 $|B|\le |A|$ 或者 $|B|\le |C|$，显然合并成一段严格不劣）。

  然后我们直接移动寻找位置 $k$ 是 $\mathcal{O}(n)$ 的，显然我们需要优化，我们考虑将 $[l,r]$ 包含的所有线段树区间记下来并移动寻找答案区间，这样移动次数是 $\mathcal{O}(\log n)$，我们先计算区间端点的答案，然后再在这个线段树区间上进行二分找最优的答案。

  $s_r-s_{l-1}< 0$ 同理。

于是总时间复杂度 $\mathcal{O}(q\log n)$。

附上代码：

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(ll i=(a);i<=(b);i++)
#define FR(i,a,b) for(ll i=(a);i>=(b);i--)
#define ll long long
#define ull unsigned long long
#define ld long double
#define PII pair<ll,ll>
using namespace std;
const ll MAXN = 1e6 + 10;
const ll inf = 0x3f3f3f3f3f3f3f3f;

ll n,q,ans=0;
ll a[MAXN],s[MAXN];
ll Q[MAXN],cnt=0;
ll pre[MAXN],suf[MAXN];

struct Segment_Tree{
	#define ls (x<<1)
	#define rs (x<<1|1)
	struct node{
		ll l,r;
		ll mx,mn,tg;
		void tag(ll k){
			mx+=k,mn+=k;
			tg+=k;
		}
	}t[MAXN<<2];
	void pushup(ll x){
		t[x].mx=max(t[ls].mx,t[rs].mx);
		t[x].mn=min(t[ls].mn,t[rs].mn);
	}
	void pushdown(ll x){
		if(!t[x].tg) return ;
		t[ls].tag(t[x].tg);
		t[rs].tag(t[x].tg);
		t[x].tg=0;
	}
	void build(ll x,ll l,ll r){
		t[x].l=l,t[x].r=r,t[x].tg=0;
		if(l==r){
			t[x].mx=t[x].mn=s[l];
			return ;
		}
		ll mid=(l+r)>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
	}
	void update(ll x,ll l,ll r,ll k){
		if(l<=t[x].l&&t[x].r<=r){
			t[x].tag(k);
			return ;
		}
		pushdown(x);
		ll mid=(t[x].l+t[x].r)>>1;
		if(l<=mid) update(ls,l,r,k);
		if(r>mid) update(rs,l,r,k); 
		pushup(x);
	}
	void Get(ll x,ll l,ll r){
		if(l<=t[x].l&&t[x].r<=r){
			Q[++cnt]=x;
			return ;
		}
		pushdown(x);
		ll mid=(t[x].l+t[x].r)>>1;
		if(l<=mid) Get(ls,l,r);
		if(r>mid) Get(rs,l,r);
		pushup(x);
	}
	ll Qry_mx(ll x,ll l,ll r){
		if(l<=t[x].l&&t[x].r<=r) return t[x].mx;
		pushdown(x);
		ll mid=(t[x].l+t[x].r)>>1;
		if(r<=mid) return Qry_mx(ls,l,r);
		else if(l>mid) return Qry_mx(rs,l,r);
		else return max(Qry_mx(ls,l,r),Qry_mx(rs,l,r));
	}
	ll Qry_mn(ll x,ll l,ll r){
		if(l<=t[x].l&&t[x].r<=r) return t[x].mn;
		pushdown(x);
		ll mid=(t[x].l+t[x].r)>>1;
		if(r<=mid) return Qry_mn(ls,l,r);
		else if(l>mid) return Qry_mn(rs,l,r);
		else return min(Qry_mn(ls,l,r),Qry_mn(rs,l,r));
	}
	ll Qry(ll x,ll p){
		if(!p) return 0; 
		if(t[x].l==t[x].r) return t[x].mx;
		pushdown(x);
		ll mid=(t[x].l+t[x].r)>>1;
		if(p<=mid) return Qry(ls,p);
		else return Qry(rs,p);
	}
	ll Calc1(ll x,ll sl,ll sr,ll vl,ll vr){
		if(t[x].l==t[x].r) return 0;
		pushdown(x);
		ll vL=max(vl,t[ls].mx)-sl,vR=sr-min(vr,t[rs].mn);
		if(vL>=vR) return max(min(vL,vR),Calc1(ls,sl,sr,vl,min(vr,t[rs].mn)));
		else return max(min(vL,vR),Calc1(rs,sl,sr,max(vl,t[ls].mx),vr));
	}
	ll Calc2(ll x,ll sl,ll sr,ll vl,ll vr){
		if(t[x].l==t[x].r) return 0;
		pushdown(x);
		ll vL=sl-min(vl,t[ls].mn),vR=max(vr,t[rs].mx)-sr;
		if(vL>=vR) return max(min(vL,vR),Calc2(ls,sl,sr,vl,max(vr,t[rs].mx)));
		else return max(min(vL,vR),Calc2(rs,sl,sr,min(vl,t[ls].mn),vr));
	}
}T;

signed main(){
	freopen("array.in","r",stdin);
	freopen("array.out","w",stdout); 
	scanf("%lld%lld",&n,&q);
	FL(i,1,n) scanf("%lld",&a[i]),s[i]=s[i-1]+a[i];
	T.build(1,1,n);
	while(q--){
		ll op,l,r;
		scanf("%lld%lld%lld",&op,&l,&r);
		if(op==1){
			ans=cnt=0,T.Get(1,l,r);
			ll sl=T.Qry(1,l-1),sr=T.Qry(1,r),mx=T.Qry_mx(1,l,r),mn=T.Qry_mn(1,l,r);
			ans=max({abs(sr-sl),min(sl,sr)-mn,mx-max(sl,sr)});
			if(sl<=sr){
				pre[0]=-inf,suf[cnt+1]=inf;
				FL(i,1,cnt) pre[i]=max(pre[i-1],T.t[Q[i]].mx);
				FR(i,cnt,1) suf[i]=min(suf[i+1],T.t[Q[i]].mn);
				ll i=0;
				while(i+1<=cnt&&pre[i+1]-sl<=sr-suf[i+2]) i++;
				ans=max(ans,min(pre[i]-sl,sr-suf[i+1]));
				if(i+1<=cnt) ans=max(ans,min(pre[i+1]-sl,sr-suf[i+2]));
				if(i+1<=cnt) ans=max(ans,T.Calc1(Q[i+1],sl,sr,pre[i],suf[i+2]));
			}
			else{
				pre[0]=inf,suf[cnt+1]=-inf;
				FL(i,1,cnt) pre[i]=min(pre[i-1],T.t[Q[i]].mn);
				FR(i,cnt,1) suf[i]=max(suf[i+1],T.t[Q[i]].mx);
				ll i=0;
				while(i+1<=cnt&&sl-pre[i+1]<=suf[i+2]-sr) i++;
				ans=max(ans,min(sl-pre[i],suf[i+1]-sr));
				if(i+1<=cnt) ans=max(ans,min(sl-pre[i+1],suf[i+2]-sr));
				if(i+1<=cnt) ans=max(ans,T.Calc2(Q[i+1],sl,sr,pre[i],suf[i+2]));
			}
			printf("%lld\n",ans); 
		}
		else T.update(1,l,n,r-a[l]),a[l]=r;
	}
} 
```
