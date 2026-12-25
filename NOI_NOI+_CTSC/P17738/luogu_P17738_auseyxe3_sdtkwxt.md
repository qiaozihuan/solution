[P4587](https://www.luogu.com.cn/problem/P4587) 的带修版。建议先做 P4587，以便了解查询过程，更好理解下文的“加入”。

听说三只 log 的树套树能过？这是显然的思路，但在此显得如此 Naive，赛时没有勇气亦没有时间。

了解到一个 2log 的做法：值域倍增分块。按照 P4587 的大众主席树方法，对于固定的下标区间，每次查询的值域区间是不定的，那么扩展为带修，只有树套树一条出路。

如果按固定值域 $[2^i,2^{i+1})$ 分块的话，每次查询从小块到大块，尝试加入当前下标区间内，一个块内的所有数，设该块**最小值**为 $m$，目前表示范围的右端点为 $R$，那么若 $m\le R+1$，则加入它后发生扩展：
$$
R'=R+m\ge 2m+1\ge2^{i+1}+1>2^{i+1}-1
$$
此时右端点大于块的右端点，因此整块中的数都能加进去了（也可以感性理解，这个最小的数直接盖过该块了）。

反之，若区间内有值且 $m>R+1$，那么此处不能扩展，后面更大的数全部不能表示，亦不能促进扩展。

故这样分块的话，对于当前下标区间内有值的块（注意要有值才行，无值的块要特判跳过），$m\le R+1$ 是能扩展的**充要条件**。这就给维护带来了极大的方便。

每个块的线段树只需要存储**块内的值**，维护区间最小值与区间和。对于值不在块内的下标，该位置的最小值设为 $+\infty$，和设为 $0$。单点修改时，若新值和原值不在同一值域块中，则要先从旧的线段树中按上述方法移去，再加入新的线段树中，否则直接覆盖即可。

时间复杂度：$O(n\log A+q\log n\log A)$。

空间复杂度：$O(n\log A)$。

代码：

```cpp
#include<bits/stdc++.h>
#define CSP2026 using
#define RP namespace
#define PLUSPLUS std
CSP2026 RP PLUSPLUS;
#define debug(x) cout<<"clock="<<clock()<<' '<<#x<<'='<<(x)<<'\n'
using ll=long long;
using pli=pair<ll,int>;
inline int rd(){int x=0,f=1;char ch=getchar();for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-1;for(;isdigit(ch);ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
inline ll rdll(){ll x=0;int f=1;char ch=getchar();for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-1;for(;isdigit(ch);ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
constexpr int N=2e5+5;
int a[N],b[N];
struct sgt{
	ll sum[N<<2];int mn[N<<2];
	#define ls x<<1
	#define rs x<<1|1
	#define im int mid=(l+r)>>1
	void push_up(int x){
		sum[x]=sum[ls]+sum[rs];
		mn[x]=min(mn[ls],mn[rs]);
	}void build(int x,int l,int r,int L,int R){
		if(l==r){
			if(L<=a[l]&&a[l]<=R)sum[x]=mn[x]=a[l];
			else sum[x]=0,mn[x]=INT_MAX;
		}else{
			im;
			build(ls,l,mid,L,R);
			build(rs,mid+1,r,L,R);
			push_up(x);
		}
	}void update(int x,int l,int r,int k,int v){
		if(l==r){
			if(v==INT_MAX)sum[x]=0,mn[x]=INT_MAX;
			else sum[x]=mn[x]=v;
		}else{
			im;
			if(k<=mid)update(ls,l,mid,k,v);
			else update(rs,mid+1,r,k,v);
			push_up(x);
		}
	}pli query(int x,int l,int r,int L,int R){//返回(和，最小值)的pair
		if(L<=l&&r<=R)return make_pair(sum[x],mn[x]);
		else{
			im;
			if(R<=mid)return query(ls,l,mid,L,R);
			else if(L>mid)return query(rs,mid+1,r,L,R);
			else{
				pli retl=query(ls,l,mid,L,R);
				pli retr=query(rs,mid+1,r,L,R);
				return make_pair(retl.first+retr.first,min(retl.second,retr.second));
			}
		}
	}
}ds[20];
signed main(){
	int n=rd(),m=rd();
	for(int i=1;i<=n;++i)a[i]=rd();
	for(int i=1;i<N;++i)b[i]=__lg(i);
	for(int i=0;i<=b[N-1];++i)ds[i].build(1,1,n,1<<i,(2<<i)-1);
	while(m--){
		int o=rd(),L=rd(),R=rd();
		if(o==1){
			if(b[a[L]]!=b[R])ds[b[a[L]]].update(1,1,n,L,INT_MAX);//先移去
			ds[b[R]].update(1,1,n,L,R);a[L]=R;
		}else{
			ll sum=0,ans=1;
			for(int i=0;i<=b[N-1];++i){
				pli u=ds[i].query(1,1,n,L,R);
				if(u.second==INT_MAX)continue;//跳过空块
				if(0ll+u.second>sum+1)break;
				else sum+=u.first,ans=sum+1;
			}cout<<ans<<'\n';
		}
	}
}
```
