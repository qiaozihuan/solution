> 给定长度为 $n$ 的序列 $a_1\sim a_n$，保证 $a_i\in [0,p-1]$，
>
> 有 $m$ 次操作，每次操作是以下两种之一：
>
> - `1 l r c`：$\forall i\in [l,r],a_i\to (a_i+c)\bmod p$。
> - `2 l r`：求 $\sum_{i=l}^{r-1}[a_i>a_{i+1}]$。
>
> $n\le 10^5,m\le 2\times 10^5,0\le c\le 10^8,p\le 10^6$。

首先如果不取模的话就是线段树板子，对于每个区间维护 $v_L,v_R$ 表示左右端点的当前值，然后打区间加的 tag，每次合并比较左区间的 $v_R$ 和右区间的 $v_L$ 合并，记录 $cnt=\sum_{i=l}^{r-1}[a_i>a_{i+1}]$，当区间整体加 $c$ 时 $cnt$ 不变。

然后考虑加上取模操作，关注其对 $cnt$ 的影响。

考虑一个相邻对 $(x,y)$ 的大小变化，令 $x'=(x+k)\bmod p,y'=(y+k)\bmod p$，令 $W(x)=[x+k\ge p]$。

那么 $x'=x+k-W(x)\cdot p,y'=y+k-W(y)\cdot p$，考虑 $[x'>y']-[x>y]$。

分类讨论：

- 若 $W(x)=W(y)$，大小关系不变。
- 否则若 $W(x)=1$，那么 $x'=x+k-p=(x-p)+k<y+k=y'$，然后显然一开始有 $x>y$，于是变化量为 $-1$。
- 若 $W(y)=1$，那么 $y'=y+k-p=(y-p)+k<x+k=x'$，然后显然一开始有 $y>x$，于是变化量为 $1$。

于是我们可以认为 $[x'>y']-[x>y]=W(y)-W(x)$，则 $\Delta cnt=\sum_{i=l}^{r-1}(W(a_{i+1})-W(a_i))=W(a_r)-W(a_l)$。

于是 $cnt\to cnt+[v_R+k\ge p]-[v_r+k\ge p]$，可以在打 tag 的时候维护。

时间复杂度 $\mathcal{O}((n+m)\log n)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 2e5 + 10;

int n,m,mod;
int a[MAXN];

struct Segment_Tree{
	#define ls (x<<1)
	#define rs (x<<1|1)
	struct node{
		int l,r;
		ll vl,vr,tg;
		int cnt;
		void tag(ll k){
			k%=mod;
			cnt+=(vr+k>=mod)-(vl+k>=mod);
			vl=(vl+k)%mod,vr=(vr+k)%mod,tg=(tg+k)%mod;
		}
		friend node operator+(const node &A,const node &B){
			node res;
			res.l=A.l,res.r=B.r,res.tg=0;
			res.vl=A.vl,res.vr=B.vr;
			res.cnt=A.cnt+B.cnt+(A.vr>B.vl);
			return res;
		}
	}t[MAXN<<2];
	void pushup(int x){
		t[x]=t[ls]+t[rs];
	}
	void pushdown(int x){
		if(!t[x].tg) return ;
		t[ls].tag(t[x].tg);
		t[rs].tag(t[x].tg);
		t[x].tg=0;
	}
	void build(int x,int l,int r){
		t[x].l=l,t[x].r=r,t[x].tg=0;
		if(l==r){
			t[x].vl=t[x].vr=a[l];
			return ;
		}
		int mid=(l+r)>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
	}
	void update(int x,int l,int r,ll k){
		if(l<=t[x].l&&t[x].r<=r){
			t[x].tag(k);
			return ;
		}
		pushdown(x);
		int mid=(t[x].l+t[x].r)>>1;
		if(l<=mid) update(ls,l,r,k);
		if(r>mid) update(rs,l,r,k);
		pushup(x);
	}
	node query(int x,int l,int r){
		if(l<=t[x].l&&t[x].r<=r) return t[x];
		pushdown(x);
		int mid=(t[x].l+t[x].r)>>1;
		if(r<=mid) return query(ls,l,r);
		else if(l>mid) return query(rs,l,r);
		else return query(ls,l,r)+query(rs,l,r);
	}
}T;

int main(){
	freopen("improve.in","r",stdin);
	freopen("improve.out","w",stdout);
	scanf("%d%d%d",&n,&m,&mod);
	FL(i,1,n) scanf("%d",&a[i]);
	T.build(1,1,n);
	while(m--){
		int op,l,r;
		ll k;
		scanf("%d%d%d",&op,&l,&r);
		if(op==1) scanf("%lld",&k),T.update(1,l,r,k);
		else printf("%d\n",T.query(1,l,r).cnt);
	}
}
```
