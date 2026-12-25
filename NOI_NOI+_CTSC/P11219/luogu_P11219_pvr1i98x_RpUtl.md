youyou $\to$ Alice，yy $\to$ Bob。

# 思路分析

首先思考 Bob 胜利的局面可能有哪些。

如果 Alice 不可能把整个序列染标记，那么 Bob 躺着就可以赢，出现这种局面则必须满足整个序列的最大值大于 $w_1$，此时无论如何 Alice 都无法胜利。

如果 Alice 可以把整个序列染标记，那么 Bob 就必须做出一定行动阻止 Alice 达成胜利。因此此时必须有 Bob 有可操作的区间，即区间和大于 $w_2$ 长度小于 $c_2$ 的区间，因为数非负，所以 Bob 操作的区间越长越好，即只要满足区间 $[l,l+c_2-1]$ 满足 $S_{l+c_2-1}-S_{l-1}>w_2$，其中 $S$ 是前缀和数组。

如果存在一个 Alice 不能操作，但 Bob 可操作的区间，则 Alice 必输，因为无论如何它都不能使 Bob 可操作的区间都打上标记。

那么如果 Bob 可操作的所有区间，Alice 都可以操作呢？

**结论**：假设 Bob 有 $k$ 个可操作的区间 $[l_1,r_1],[l_2,r_2],\dots,[l_k,r_k]$，如果 Alice 无法通过一次操作将 $[l_1,r_k]$ 内全部标记，那么 Alice 必输。

证明：非常好证，如果 Alice 将 $l_1$ 打上标记，下一步 Bob 就可以清除 $r_k$ 上的标记；反之，若 Alice 将 $r_k$ 打上标记，下一步 Bob 就可以清除 $l_1$ 上的标记。如此循环，Alice 注定无法在有限的回合内取胜。

综上可得：

1. 若区间最大值大于 $w_1$，则 Bob 必胜。

2. 若 Bob 无可操作的区间，则 Alice 必胜。

3. 假设 Bob 有 $k$ 个可操作的区间 $[l_1,r_1],[l_2,r_2],\dots,[l_k,r_k]$，若 Alice 无法操作 $[l_1,r_k]$ 这个区间，则 Bob 必胜。

4. Alice 必胜。

只需按照顺序模拟，就可以得到 50 pts。


```
#include <iostream>
#include <cstdio>
using namespace std;
const int N=3e5+10;
typedef long long ll;
ll n,q,c1,c2,w1,w2,a[N],op,l,r,s[N],len,lef,righ,flag;
int main(){
	scanf("%lld %lld %lld %lld %lld %lld",&n,&q,&c1,&c2,&w1,&w2);
	for(int i=1;i<=n;i++){
		scanf("%lld",a+i);
	}
	while(q--){
		scanf("%lld %lld %lld",&op,&l,&r);
		if(op==1)a[l]+=r;
		else{
			for(int i=1;i<=n;i++)s[i]=s[i-1]+a[i];
			len=min(r-l+1,c2),lef=righ=flag=0;
            for(int i=l;i<=r;i++)if(a[i]>w1)flag=1;
            if(flag){
                printf("tetris\n");
                continue;
            }
			for(int i=l+len-1;i<=r;i++){
				if(s[i]-s[i-len]>w2){
					if(!lef)lef=i-len;
					righ=i;
				}
			}
			if(!lef&&!righ)printf("cont\n");
			else if(righ-lef<=c1&&s[righ]-s[lef]<=w1)printf("cont\n");
            else printf("tetris\n");
		}
	}
	return 0;
}

```

思考如何快速维护。

首先可以用线段树维护区间最大值。

然后用另一颗线段树维护数组 $v$，其中 $v_i=S_i-S_{i-c_2}$。单点查询就可以转化为区间加，同时维护区间最大值。然后线段树二分即可找到 $l_1,r_k$。时间复杂度 $O(n\log n)$。

```cpp
#include <iostream>
#include <cstdio>
#define ls (p<<1)
#define rs (p<<1|1)
using namespace std;
const int N=3e5+10;
typedef long long ll;
int n,q,c1,c2,op,l,r,lef,righ;
ll w1,w2,s[N],val,tmp;
struct sgt1{
	ll mx[N<<2],sm[N<<2];
	void push_up(int p){
		mx[p]=max(mx[ls],mx[rs]);
		sm[p]=sm[ls]+sm[rs];
	}
	void add(int p,int l,int r,int x,ll v){
		if(l==r){
			mx[p]+=v,sm[p]+=v;
		}else{
			int mid=(l+r)>>1;
			if(x<=mid)add(ls,l,mid,x,v);
			if(x>mid)add(rs,mid+1,r,x,v);
			push_up(p); 
		}
		return;
	}
	ll ask(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R)return mx[p];
		int mid=(l+r)>>1;ll cnt=0;
		if(L<=mid)cnt=max(cnt,ask(ls,l,mid,L,R));
		if(R>mid)cnt=max(cnt,ask(rs,mid+1,r,L,R));
		return cnt;
	}
	ll sum(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R)return sm[p];
		int mid=(l+r)>>1;ll cnt=0;
		if(L<=mid)cnt+=sum(ls,l,mid,L,R);
		if(R>mid)cnt+=sum(rs,mid+1,r,L,R);
		return cnt;
	}
}a;
struct sgt2{
	ll mx[N<<2],tag[N<<2];
	void push_up(int p){
		mx[p]=max(mx[ls],mx[rs]);
	}
	void push_down(int p){
		if(!tag[p])return;
		tag[ls]+=tag[p],tag[rs]+=tag[p];
		mx[ls]+=tag[p],mx[rs]+=tag[p];
		tag[p]=0;return;
	}
	void add(int p,int l,int r,int L,int R,ll v){
		if(L<=l&&r<=R){
			mx[p]+=v,tag[p]+=v;
		}else{
			int mid=(l+r)>>1;
			push_down(p);
			if(L<=mid)add(ls,l,mid,L,R,v);
			if(R>mid)add(rs,mid+1,r,L,R,v);
			push_up(p); 
		}
	}
	int find_left(int p,int l,int r,int L,int R,ll v){
		if(L<=l&&r<=R){
			if(mx[p]<=v)return -1;
			if(l==r)return l;
			push_down(p);int mid=(l+r)>>1;
			if(mx[ls]>v)return find_left(ls,l,mid,L,R,v);
			else return find_left(rs,mid+1,r,L,R,v);
		}
		int mid=(l+r)>>1,res=-1;push_down(p);
		if(L<=mid)res=find_left(ls,l,mid,L,R,v);
		if(res!=-1)return res;
		if(R>mid)res=find_left(rs,mid+1,r,L,R,v);
		return res;
	}
	int find_right(int p,int l,int r,int L,int R,ll v){
		if(L<=l&&r<=R){
			if(mx[p]<=v)return -1;
			if(l==r)return l;
			push_down(p);int mid=(l+r)>>1;
			if(mx[rs]>v)return find_right(rs,mid+1,r,L,R,v);
			else return find_right(ls,l,mid,L,R,v);
		}
		int mid=(l+r)>>1,res=-1;push_down(p);
		if(R>mid)res=find_right(rs,mid+1,r,L,R,v);
		if(res!=-1)return res;
		if(L<=mid)res=find_right(ls,l,mid,L,R,v);
		return res;
	}
}b;
int main(){
	scanf("%d %d %d %d %lld %lld",&n,&q,&c1,&c2,&w1,&w2);
	for(int i=1;i<=n;i++){
		scanf("%lld",s+i);
		a.add(1,1,n,i,s[i]);
		s[i]+=s[i-1]; 
	}
	for(int i=c2;i<=n;i++)b.add(1,1,n,i,i,s[i]-s[i-c2]);
	c1=min(c1,n),c2=min(c2,n);
	while(q--){
		scanf("%d %d",&op,&l);
		if(op==1){
			scanf("%lld",&val);
			a.add(1,1,n,l,val);
			b.add(1,1,n,l,min(n,l+c2-1),val); 
		}else{
			scanf("%d",&r);
			if(a.ask(1,1,n,l,r)>w1){
				printf("tetris\n");
				continue;
			}
			if(r-l+1<=c2){
				tmp=a.sum(1,1,n,l,r);
				if(tmp>w2){
					if(r-l+1<=c1&&tmp<=w1)printf("cont\n");
					else printf("tetris\n");
				}else printf("cont\n");
			}else{
				lef=b.find_left(1,1,n,l+c2-1,r,w2);
				righ=b.find_right(1,1,n,l+c2-1,r,w2);
				if(lef==-1&&righ==-1)printf("cont\n");
				else{
					lef-=c2;
					if(righ-lef<=c1&&a.sum(1,1,n,lef+1,righ)<=w1)printf("cont\n");
            		else printf("tetris\n");
				}
			}
		}
	}
	return 0;
} 

```
