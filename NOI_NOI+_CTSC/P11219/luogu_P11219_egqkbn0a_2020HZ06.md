首先如果 $\max a_i>w_1$ 则 yy 必胜。

否则 yy 要将尽可能大的一段区间染为蓝色。

那么每次操作 yy 一定是选长为 $\min(c_2,len)$ 的一段，因为区间长度越大数的总和越可能 $> w_2$。这也能尽量阻止 youyou 获胜。把序列中所有长为 $\min(c_2,len)$，总和 $>w_2$ 的区间称为 **“合法区间”**。

现在考虑 youyou 的策略，序列中不属于任何一个合法区间的元素 youyou 都可以随时染色，对答案**无影响**。考虑合法区间中的元素，若 youyou 能一次把所有这些元素全部染色，那么 youyou **必胜**。否则 youyou 在染色后**属于合法区间**的最左边的元素和最右边的元素**最多被染了一个**。yy 可以把这一个再**染回去**，因此 youyou **必败**。

当 $c_2\le len$ 时我们需要维护所有长度为 $c_2$ 且 $sum>w_2$ 的合法区间。把序列中长度为 $c_2$ 的所有子区间都**对应**缩成一个点。每次 $a_x+=y$ 时左端点在 $[x-c_2+1,x]$ 的合法区间值都加上 $y$。

要求出最左边合法区间和最右边合法区间的位置（判断 $r-l\le c_1$)，**线段树上二分**即可。另外还需要动态维护区间和（判断 $sum_{l,r} \le w_1$），求区间最大值（判断 $\max a_i\le w_1$）。 再开一棵线段树。

时间复杂度 $O((n+q)\log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ls rt*2
#define rs rt*2+1
#define mid (l+r)/2
const int N=300005;
int n,q,c1,c2,w1,w2;
ll a[N];
struct node{
	ll s,mx;
	node operator +(const node &a)const{
		return {s+a.s,max(mx,a.mx)};
	}
};int tot;
struct tree{
	ll tr[4*N],mx[4*N],lz[4*N];
	void pd(int l,int r,int rt){
		if(lz[rt]){
			tr[ls]+=lz[rt]*(mid-l+1),tr[rs]+=lz[rt]*(r-mid);
			mx[ls]+=lz[rt],mx[rs]+=lz[rt],lz[ls]+=lz[rt],lz[rs]+=lz[rt];
			lz[rt]=0;
		}
	}
	void build(int l,int r,int rt){
		lz[rt]=0;
		if(l==r){
			mx[rt]=tr[rt]=a[l];return;
		}
		build(l,mid,ls),build(mid+1,r,rs);
		mx[rt]=max(mx[ls],mx[rs]);
		tr[rt]=tr[ls]+tr[rs];
	}
	void add(int l,int r,int rt,int L,int R,ll k){
		if(l>=L&&r<=R){
			tr[rt]+=k*(r-l+1),mx[rt]+=k,lz[rt]+=k;
			return;
		}
		pd(l,r,rt);
		if(L<=mid) add(l,mid,ls,L,R,k);
		if(R>mid) add(mid+1,r,rs,L,R,k);
		mx[rt]=max(mx[ls],mx[rs]);
		tr[rt]=tr[ls]+tr[rs];
	}
	node query(int l,int r,int rt,int L,int R){
		if(l>=L&&r<=R) return {tr[rt],mx[rt]};
		pd(l,r,rt);
		node res={0,0};
		if(L<=mid) res=res+query(l,mid,ls,L,R);
		if(R>mid) res=res+query(mid+1,r,rs,L,R);
		return res;
	}
	int find(int l,int r,int rt,int L,int R,int k,bool tp){
		if(l>=L&&r<=R){
			if(mx[rt]<=k) return -1;
			if(l==r) return l;
			pd(l,r,rt);
			if(tp==0){
				if(mx[ls]>k) return find(l,mid,ls,L,R,k,tp);
				return find(mid+1,r,rs,L,R,k,tp);
			}
			else{
				if(mx[rs]>k) return find(mid+1,r,rs,L,R,k,tp);
				return find(l,mid,ls,L,R,k,tp);
			}
		}
		pd(l,r,rt);//if(tot==432) cerr<<l<<" "<<r<<" "<<mx[rt]<<endl;
		int res=-1;
		if(tp==0){
			if(L<=mid&&mx[ls]>k) res=find(l,mid,ls,L,R,k,tp);
			if(R>mid&&res==-1&&mx[rs]>k) res=find(mid+1,r,rs,L,R,k,tp);
		}
		else{
			if(R>mid&&mx[rs]>k) res=find(mid+1,r,rs,L,R,k,tp);
			if(L<=mid&&res==-1&&mx[ls]>k) res=find(l,mid,ls,L,R,k,tp);
		}
		return res;
	}
}T[2];
int main(){
	int op,x,y;
	scanf("%d%d%d%d%d%d",&n,&q,&c1,&c2,&w1,&w2);
	for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
	T[0].build(1,n,1);
	for(int i=1;i+c2-1<=n;i++) a[i]=T[0].query(1,n,1,i,i+c2-1).s;
	int m=n-c2+1;
	if(c2<=n) T[1].build(1,m,1);
	while(q--){
		scanf("%d%d%d",&op,&x,&y);
		if(op==1) T[0].add(1,n,1,x,x,y),T[1].add(1,m,1,max(1,x-c2+1),min(x,m),y);
		else{
			int len=y-x+1;
			node u=T[0].query(1,n,1,x,y);
			if(u.mx>w1) printf("tetris\n");
			else{
				if(c2>len){
					if(u.s>w2&&(u.s>w1||len>c1)) printf("tetris\n");
					else printf("cont\n");
				}
				else{
					int p1=T[1].find(1,m,1,x,y-c2+1,w2,0),p2=T[1].find(1,m,1,x,y-c2+1,w2,1);
					if(p1==-1){
						printf("cont\n");
						continue;
					}
					int l=p1,r=p2+c2-1;
					u=T[0].query(1,n,1,l,r);
					if(u.s>w1||r-l+1>c1) printf("tetris\n");
					else printf("cont\n");
				}
			}
		}
	}
	return 0;
}
```
