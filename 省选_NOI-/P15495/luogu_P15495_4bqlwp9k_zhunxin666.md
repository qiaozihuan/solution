非常不错的题目，本篇题解会讲的非常详细。

我们知道汉诺塔的公式 $F_n= 2 \times F_{n-1}+1=2^n-1$。

考虑如何推广。

对于任何状态，设目标柱子是 $p$，当前最大的盘子在 $a$ 号柱子，剩下的柱子为 $b$，如果最大的盘子已经在目标柱子上，就只需要把其他的挪到 $p$ 上就可以了。否则需要先把小盘子都移到 $b$ 上，把大盘子放在 $p$ 上，再把小盘子都拿回来，最后两步需要 $2^{n-1}$ 步。

有个问题是为什么不先让最大的盘子去 $b$，是因为移动两次大盘子，其他的盘子都需要移动，至少是 $2^n$ 步，明显不优秀。

现在我们可以对一个区间的汉诺塔进行递归运算出代价。

我们有区间 $X$，设 $F_X(p)$ 表示将 $X$ 区间内的盘子都最终移动到 $p$ 号柱子的最小代价，$P_{X}(p)$ 表示将 $X$ 区间全部挪到 $p$ 号柱子后剩下比区间内盘子应该在哪个柱子。

对于只有一个盘子的区间处理是容易得到的，具体地，对于每个柱子 $p$，若 $p=a_i$，那么不需要动，得到 $F_A(p)=0$ 而且由于已经在目标柱子上，所以 $P_A(p)=p$。

否则我们需要挪一下 $a$，得到 $F_A(p)=1$，而且我们已经占据一个柱子，小盘子明显不能放在目标柱子上，所以只能在另外的柱子上放，具体的是 $6-a_i-p$（编号总和是 $6$）。

因此每个区间只需要代价和编号就可以。

接下来讲述如何合并区间，我们已知区间 $A$ 和 $B$，合并出的区间是 $C$（区间 $A$ 的编号比 $B$ 的小）。

首先，我们知道 $A$ 比 $B$ 小，所以 $B$ 处理完时，$A$ 的位置应该在 $P_B(p)$ 上，又因为我们要放完 $A$ 了，所以说 $P_C(p)=P_A(P_B(p))$。

然后说我们的代价。

首先，我们应将 $A$ 挪到 $P_B(p)$ 上，代价是 $F_A(P_B(p))$。

其次，现在已经归位，我们要让 $B$ 挪动到 $p$ 上，每次挪动 $B$ 的一个盘子，整体的 $A$ 要也要挪动，所以都会挪动 $2^{|A|}-1$ 的步数，再加上每次挪动 $B$ 的一块，是 $2^{|A|}$ 的，而我们要让 $B$ 都挪动，所以说整体的代价是 $2^{|A|} \times F_B(p)$。

明显可以用线段树维护，单点修改和区间查询。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+10,mod=998244353;
int n,q,a[N],pow2[N],x,y,l,r;
char op;
struct node{
	int l,r,F[4],P[4];
}t[N<<2];
node merge(node a,node b){
	node c;
	c.l=a.l,c.r=b.r;
	for(int i=1;i<=3;i++){
		c.P[i]=a.P[b.P[i]];
		c.F[i]=(a.F[b.P[i]]+pow2[a.r-a.l+1]*b.F[i]%mod)%mod;
	}
	return c;
}
void pushup(int rt){
	t[rt]=merge(t[rt<<1],t[rt<<1|1]);
	return;
}
void init(int l,int r,int rt=1){
	t[rt].l=l,t[rt].r=r;
	if(l==r){
		for(int i=1;i<=3;i++){
			if(a[l]==i) t[rt].F[i]=0,t[rt].P[i]=i;
			else t[rt].F[i]=1,t[rt].P[i]=6-i-a[l];
		}
		return;
	}
	int mid=(l+r)>>1;
	init(l,mid,rt<<1);
	init(mid+1,r,rt<<1|1);
	pushup(rt);
	return;
}
void modify(int pos,int k,int rt=1){
	if(t[rt].l==t[rt].r){
		for(int i=1;i<=3;i++){
			if(i==k) t[rt].F[i]=0,t[rt].P[i]=i;
			else t[rt].F[i]=1,t[rt].P[i]=6-i-k;
		}
		return;
	}
	int mid=(t[rt].l+t[rt].r)>>1;
	if(pos<=mid) modify(pos,k,rt<<1);
	else modify(pos,k,rt<<1|1);
	pushup(rt);
	return;
}
node query(int l,int r,int rt=1){
	if(t[rt].l>=l&&t[rt].r<=r) return t[rt];
	int mid=(t[rt].l+t[rt].r)>>1;
	if(r<=mid) return query(l,r,rt<<1);
	if(l>mid) return query(l,r,rt<<1|1);
	node L=query(l,r,rt<<1),R=query(l,r,rt<<1|1);
	return merge(L,R);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	pow2[0]=1;
	for(int i=1;i<=1e5;i++) pow2[i]=pow2[i-1]*2%mod;
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	init(1,n);
	for(int i=1;i<=q;i++){
		cin>>op;
		if(op=='c'){
			cin>>x>>y;
			modify(x,y);
		}else{
			cin>>l>>r;
			cout<<query(l,r).F[1]<<"\n";
		}
	}
	return 0;
}
```
