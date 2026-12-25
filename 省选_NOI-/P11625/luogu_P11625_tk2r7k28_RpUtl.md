为什么我感觉这题做法很复杂？

# 思路分析

注意到 $c,d$ 是常数，我们可以预处理一下：对于每个 $i$，找到第一个 $L_i$ 满足 $[i,L_i]$ 区间逆序对 $\ge c$，找到最后一个 $R_i$ 满足 $[i,R_i]$ 区间逆序对数 $\le d$。此时，对于左边界为 $i$，只要右边界 $j\in [L_i,R_i]$，则区间 $[i,j]$ 都是符合条件的区间。

这个玩意可以通过双指针加树状数组预处理，时间复杂度 $O(n\log n)$。然后问题传化为，求出：

$$S(l,r)=\sum_{i=l}^r|[l,r]\cup[L_i,R_i]|$$

注意到查询为和的形式，可以差分降掉一维，分别求出 $S(1,l-1),S(1,r)$ 这两坨。

经典套路，将查询的右边界排序，然后扫描线，每次 $i\gets i+1$，就将 $[L_{i+1},R_{i+1}]$ 上的部分 $+1$。处理询问，就查询 $[l,r]$ 的区间和。线段树即可解决。

时间复杂度 $O(n\log n)$。

# Code

代码写的一坨，随便 Hack。

```cpp
#include <iostream>
#include <cstdio>
#include <cstring> 
#include <vector>
#define ls (p<<1)
#define rs (p<<1|1)
using namespace std;
const int N=5e5+10,inf=1e9+7;
typedef long long ll;
ll tr[N],n,c,d,a[N],L[N],R[N],mx,q,ans[N];
void add(int x,ll v){
    for(;x<=mx;x+=(x&-x))tr[x]+=v;
    return;
}
ll ask(int x){
    ll cnt=0;
    for(;x>0;x-=(x&-x))cnt+=tr[x];
    return cnt;
}
struct node{
    ll l,r,id,op;
};
vector<node>Q[N];
struct sgt{
	ll sum[N<<2],tag[N<<2];
	void push_up(int p){
		sum[p]=sum[ls]+sum[rs];
	}
	void push_down(int p,int l,int r,int m){
		if(!tag[p])return;
		tag[ls]+=tag[p],sum[ls]+=(m-l+1)*tag[p];
		tag[rs]+=tag[p],sum[rs]+=(r-m)*tag[p];
		tag[p]=0;return;
	}
	void build(int p,int l,int r){
		if(l==r)return;int mid=(l+r)>>1;
		build(ls,l,mid),build(rs,mid+1,r);
	}
	void add(int p,int l,int r,int L,int R,int v){
		if(L<=l&&r<=R){
			tag[p]+=v,sum[p]+=(r-l+1)*v;
		}else{
			int mid=(l+r)>>1;push_down(p,l,r,mid);
			if(L<=mid)add(ls,l,mid,L,R,v);
			if(R>mid)add(rs,mid+1,r,L,R,v);
			push_up(p);
		}
		return;
	}
	ll ask(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R)return sum[p];
		int mid=(l+r)>>1;ll cnt=0;push_down(p,l,r,mid);
		if(L<=mid)cnt+=ask(ls,l,mid,L,R);
		if(R>mid)cnt+=ask(rs,mid+1,r,L,R);
		return cnt;
	}
}tree;
int main(){
    scanf("%lld %lld %lld",&n,&c,&d);
    for(int i=1;i<=n;i++)scanf("%lld",a+i),mx=max(mx,a[i]);
    ll res=0;
    for(int i=1,j=0;i<=n;i++){
        while(j<n&&res<c)j++,add(a[j],1),res+=j-i+1-ask(a[j]);
        if(j==n){
            if(res<c)L[i]=inf;
            else L[i]=n;
        }else L[i]=j;
        add(a[i],-1);
        res-=ask(a[i]-1);
    }
	for(int i=1,j=0;i<=n;i++){
        while(j<n&&res<=d)j++,add(a[j],1),res+=j-i+1-ask(a[j]);
        if(j==n){
            if(res<=d)R[i]=n;
            else R[i]=n-1;
        }else R[i]=j-1;
        add(a[i],-1);
        res-=ask(a[i]-1);
    }
    scanf("%lld\n",&q);
    for(int i=1;i<=q;i++){
    	int l,r;
    	scanf("%d %d",&l,&r);
    	Q[r].push_back(node{l,r,i,1});
    	Q[l-1].push_back(node{l,r,i,-1});
	}
	tree.build(1,1,n);
	for(int i=1;i<=n;i++){
	    if(L[i]!=inf)tree.add(1,1,n,L[i],R[i],1);
	    for(auto u:Q[i])ans[u.id]+=u.op*tree.ask(1,1,n,u.l,u.r);
	}
	for(int i=1;i<=q;i++)printf("%lld\n",ans[i]);
	return 0;
}
```

如有错误，请指出。
