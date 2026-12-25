> 给定长度为 $n$ 的序列 $H$。
>
> 对于区间 $[l,r]$，$\forall j\in [l,r]$，令 $f(j)=\max\{x|\exist l\le i\le j,H_i-H_j\ge x\land \exist j\le k\le r,H_k-H_j\ge x\}$。
>
> 有 $Q$ 次操作，每次操作是以下两种之一：
>
> - `0 l r x`：$\forall i\in [l,r],H_i\to H_i+x$。
> - `1 l r`：求对于区间 $[l,r]$，$\sum_{j=l}^rf(j)$ 的值。
>
> $1\le n\le 5\times 10^6,1\le Q\le 5\times 10^4,|H_i|,|x|\le 10^7$。

对于一次询问 $[l,r]$，定义 $L_i=\max_{j=l}^i H_j,R_i=\max_{j=i}^r H_j$，那么 $f_i=\min(L_i,R_i)-a_i$。

设 $M=\max_{j=l}^ra_i$ 为 $[l,r]$ 中的最大值，

对于 $i$，如果有全局最大值在 $i$ 左边，那么 $L_i=M$，如果有全局最大值在 $i$ 右边，那么 $R_i=M$，至少会满足一个，因此 $\max(L_i,R_i)=M$，得到 $\min(L_i,R_i)=L_i+R_i-\max(L_i,R_i)=L_i+R_i-M$。

所以总降雨量为 $Ans=\sum_{i=l}^r(\min(L_i,R_i)-a_i)=\sum_{i=l}^rL_i+\sum_{i=l}^rR_i-M(r-l+1)-\sum_{i=l}^ra_i$。

于是我们只用维护区间**前缀最大值**之和、区间**后缀最大值**之和、区间最大值和区间元素和，考虑线段树维护。

后面两个是容易维护的（维护 $mx$ 和 $sum$），然后前面的我们维护 $s_L/s_R$ 表示只考虑当前线段树区间 $[L,R]$ 时区间**前缀最大值**/**后缀最大值**之和，然后区间加就维护懒标记，因为不会影响区间相对大小关系。

考虑如何合并 $[L,mid],[mid+1,R]$，发现 $s_L/s_R$ 不能直接相加，需要**单侧递归线段树**。设 $find_L(x,k)$ 表示在进入线段树节点 $x$ 前，前缀最大值已经为 $k$，求此时 $x$ 节点的前缀最大值之和。

- 若 $k\ge mx_x$，那么直接返回 $k\cdot len_x$。
- 若 $x$ 为叶子那么此时 $k<mx_x$，返回 $mx_x$。
- 若 $k\ge mx_{ls}$，返回 $k\cdot len_{ls}+find_L(rs,k)$。
- 否则 $k<mx_{ls}$，于是返回 $find_L(ls,k)+find_L(rs,mx_{ls})$，但是因为合并 $ls,rs$ 的时候，$rs$ 初始最大值取的也是 $mx_{ls}$，即 $s_{L,x}=s_{L,ls}+find_L(rs,mx_{ls})$，所以等于 $find_L(ls,k)+(s_{L,x}-s_{L,ls})$，只需递归一边。

所以 $find_L$ 的复杂度为 $\mathcal{O}(\log n)$，同理定义 $find_R$。

最后把询问区间包含的线段树节点从左到右全拉出来，按公式求出答案即可。

时间复杂度 $\mathcal{O}(n+Q\log^2 n)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 5e6 + 10;
const int MAXQ = 5e4 + 10;
const ll inf = 0x3f3f3f3f3f3f3f3f;

int n,q;
ll a[MAXN];
vector<array<int,3> >E;

struct Segment_Tree{
	#define ls (x<<1)
	#define rs (x<<1|1)
	struct node{
		int l,r,len;
		ll mx,sl,sr,sum,tg;
		void tag(ll k){
			mx+=k;
			sl+=k*len,sr+=k*len,sum+=k*len;
			tg+=k;
		}
	}t[MAXN<<2];
	ll findl(int x,ll k){
		if(k>=t[x].mx) return k*t[x].len;
		if(t[x].l==t[x].r) return t[x].mx;
		pushdown(x);
		if(k>=t[ls].mx) return k*t[ls].len+findl(rs,k);
		else return findl(ls,k)+(t[x].sl-t[ls].sl);
	}
	ll findr(int x,ll k){
		if(k>=t[x].mx) return k*t[x].len;
		if(t[x].l==t[x].r) return t[x].mx;
		pushdown(x);
		if(k>=t[rs].mx) return findr(ls,k)+k*t[rs].len;
		else return (t[x].sr-t[rs].sr)+findr(rs,k);
	}
	void pushup(int x){
		t[x].mx=max(t[ls].mx,t[rs].mx);
		t[x].sum=t[ls].sum+t[rs].sum;
		t[x].sl=t[ls].sl+findl(rs,t[ls].mx);
		t[x].sr=findr(ls,t[rs].mx)+t[rs].sr;
	}
	void pushdown(int x){
		if(!t[x].tg) return ;
		t[ls].tag(t[x].tg);
		t[rs].tag(t[x].tg);
		t[x].tg=0;
	}
	void build(int x,int l,int r){
		t[x].l=l,t[x].r=r,t[x].len=r-l+1;
		if(l==r){
			t[x].mx=t[x].sl=t[x].sr=t[x].sum=a[l];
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
	void Get(int x,int l,int r){
		if(l<=t[x].l&&t[x].r<=r){
			E.push_back({x,l,r});
			return ;
		}
		pushdown(x);
		int mid=(t[x].l+t[x].r)>>1;
		if(l<=mid) Get(ls,l,r);
		if(r>mid) Get(rs,l,r);
	}
}T;

int main(){
	freopen("water.in","r",stdin);
	freopen("water.out","w",stdout);
	scanf("%d%d",&n,&q);
	FL(i,1,n) scanf("%lld",&a[i]);
	T.build(1,1,n);
	while(q--){
		int op,l,r;
		ll k;
		scanf("%d%d%d",&op,&l,&r),l++,r++;
		if(!op) scanf("%lld",&k),T.update(1,l,r,k);
		else{
			E.clear();
			T.Get(1,l,r);
			ll mx=-inf,sl=0,sr=0,sum=0;
			for(int i=0;i<(int)E.size();i++){
				int x=E[i][0];
				sl+=T.findl(x,mx);
				mx=max(mx,T.t[x].mx);
				sum+=T.t[x].sum;
			}
			mx=-inf;
			for(int i=(int)E.size()-1;i>=0;i--){
				int x=E[i][0];
				sr+=T.findr(x,mx);
				mx=max(mx,T.t[x].mx);
			}
			printf("%lld\n",sl+sr-mx*(r-l+1)-sum);
		}
	}
}
```
