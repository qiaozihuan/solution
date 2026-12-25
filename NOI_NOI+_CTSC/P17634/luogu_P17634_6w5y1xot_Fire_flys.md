看到这种至少 $k$ 个为一段的，我们首先考虑 DP。

设 $dp_i$ 表示以第 $i$ 个为最后一段结尾的最优答案，有转移：

$$
dp_i=\min(\max(dp_j,cal(j+1,i)))
$$

这个 $cal(l,r)$ 表示区间 $[l,r]$ 的极差。

那么我们考虑一个经典扫描线思想，对一个固定的右端点 $r$，去维护所有在它之前的 $l$ 到 $r$ 的答案。在本题中，假设我们当前扫到了 $r$，那么我们需要动态维护所有 $[l,r]$ 的极差。

那么这也是一个比较套路的做法，用一个单调栈或者单调队列去维护这个最大值区间。比如你当前有一个 $a_j$ 满足它在 $l\in[j,r]$ 是最大值，那么若你当前扫到的 $a_r>a_j$，那么你就可以把 $l\in[j,r]$ 的最大值都替换成 $a_r$。最小值也同理。

发现这是一个区间覆盖和区间取 $\min$ 的操作，用线段树可以复杂实现。

那么居然都说是复杂实现了，作者肯定是尝试过硬核维护的，显然不太合理，因为有一个 $\min$ 和一个 $\max$，要同时维护那内部的那个更新逻辑实在是太复杂了，我们还是考虑一下如何让它变得更简单一些。

于是你分析得到 $cal(l,r)$ 对一个固定的 $r$，它是单调不增的，所以我们考虑让 $dp_j$ 也具有单调性，考虑让它变成单调的。

然后你又画个图可以发现这个 $\max(dp_j,cal(j+1,i))$ 它是一个单谷函数，所以把线段树维护的东西改一改，改成 $\max-\min-dp$，然后就在线段树上二分找第一个 $0$ 的位置即可。

时间复杂度 $O(n\log n)$。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ls x<<1
#define rs x<<1|1
const int N=1e6+10,inf=2000000001;
struct SGT{
	int mx,mn,val;//mx:区间内mx最大值，mn:区间内mn最小值，val:区间内dp最小值
	int tagmx,tagmn;
	int ans;//max(mx-mn-val)
	int maxn,minn;//max(mx-val)，min(mn+val)
}t[N<<2];
void build(int l,int r,int x){
	t[x]={-inf,inf,inf,-inf,inf,-inf,-inf,inf};
	if(l==r)return;
	int mid=l+r>>1;
	build(l,mid,ls);
	build(mid+1,r,rs);
}
inline void update_ans(int x){
	t[x].ans=max(t[ls].ans,t[rs].ans);
}
inline void push_up(int x){
	t[x].mx=max(t[ls].mx,t[rs].mx);
	t[x].mn=min(t[ls].mn,t[rs].mn);
	t[x].val=min(t[ls].val,t[rs].val);
	t[x].maxn=max(t[ls].maxn,t[rs].maxn);
	t[x].minn=min(t[ls].minn,t[rs].minn);
	update_ans(x);
}
inline void push_down(int x){
	if(t[x].tagmx!=-inf){
		int k=t[x].tagmx;
		t[ls].mx=k;
		t[rs].mx=k;
		t[ls].tagmx=k;
		t[rs].tagmx=k;
		t[ls].maxn=k-t[ls].val;
		t[rs].maxn=k-t[rs].val;
		t[ls].ans=k-t[ls].minn;
		t[rs].ans=k-t[rs].minn;
		t[x].tagmx=-inf;
	}
	if(t[x].tagmn!=inf){
		int k=t[x].tagmn;
		t[ls].mn=k;
		t[rs].mn=k;
		t[ls].tagmn=k;
		t[rs].tagmn=k;
		t[ls].minn=k+t[ls].val;
		t[rs].minn=k+t[rs].val;
		t[ls].ans=t[ls].maxn-k;
		t[rs].ans=t[rs].maxn-k;
		t[x].tagmn=inf;
	}
}
void update_max(int L,int R,int l,int r,int x,int k){//单调栈保证被覆盖的mx都小于k
	if(L<=l&&r<=R){
		t[x].mx=k;
		t[x].tagmx=k;
		t[x].maxn=k-t[x].val;
		t[x].ans=k-t[x].minn;
		return;
	}
	push_down(x);
	int mid=l+r>>1;
	if(L<=mid)update_max(L,R,l,mid,ls,k);
	if(R>mid)update_max(L,R,mid+1,r,rs,k);
	push_up(x);
}
void update_min(int L,int R,int l,int r,int x,int k){//单调栈保证被覆盖的mn都大于k
	if(L<=l&&r<=R){
		t[x].mn=k;
		t[x].tagmn=k;
		t[x].minn=k+t[x].val;
		t[x].ans=t[x].maxn-k;
		return;
	}
	push_down(x);
	int mid=l+r>>1;
	if(L<=mid)update_min(L,R,l,mid,ls,k);
	if(R>mid)update_min(L,R,mid+1,r,rs,k);
	push_up(x);
}
void change(int pos,int l,int r,int x,int k,int a,int b){
	if(l==r){
		t[x].val=k;
		t[x].mx=a;
		t[x].mn=b;
		t[x].tagmx=-inf;
		t[x].tagmn=inf;
		if(k==inf){
			t[x].maxn=-inf;
			t[x].minn=inf;
			t[x].ans=-inf;
		}
		else{
			t[x].maxn=a-k;
			t[x].minn=b+k;
			t[x].ans=a-b-k;
		}
		return;
	}
	push_down(x);
	int mid=l+r>>1;
	if(pos<=mid)change(pos,l,mid,ls,k,a,b);
	else change(pos,mid+1,r,rs,k,a,b);
	push_up(x);
}
int ask(int L,int R,int l,int r,int x){
	if(L<=l&&r<=R)return t[x].ans;
	push_down(x);
	int mid=l+r>>1,res=-inf;
	if(L<=mid)res=max(res,ask(L,R,l,mid,ls));
	if(R>mid)res=max(res,ask(L,R,mid+1,r,rs));
	return res;
}
int ASK(int pos,int l,int r,int x,int op){
	if(l==r){
		if(op==1)return t[x].mn;
		if(op==2)return t[x].mx;
		if(op==3)return t[x].minn;
		if(op==4)return t[x].maxn;
		if(op==5)return t[x].val;
		if(op==6)return t[x].ans;
		if(op==7)return t[x].mx-t[x].mn;
	}
	push_down(x);
	int mid=l+r>>1;
	if(pos<=mid)return ASK(pos,l,mid,ls,op);
	else return ASK(pos,mid+1,r,rs,op);
}
int findans(int l,int r,int x){
	if(l==r)return l;
	push_down(x);
	int mid=l+r>>1;
	if(t[rs].ans>=0)return findans(mid+1,r,rs);
	return findans(l,mid,ls);
}
struct node{
	int l,r,id;
}smx[N],smn[N];
int topmx,topmn;
int dp[N],x[N],c[N];
int n,k,topc;
int getpos(int v){
	int l=1,r=topc+1;
	while(l<r){
		int mid=l+r>>1;
		if(c[mid]>=v)r=mid;
		else l=mid+1;
	}
	return l;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	build(1,n,1);
	for(int i=1;i<=n;i++)cin>>x[i];
	deque<int> qmx,qmn;
	int mn=inf,mx=-inf;
	for(int i=1;i<=k;i++){
		x[i]^=dp[i-1];
		mn=min(mn,(int)x[i]);
		mx=max(mx,(int)x[i]);
		while(!qmx.empty()&&x[qmx.back()]<=x[i])qmx.pop_back();
		qmx.push_back(i);
		while(!qmn.empty()&&x[qmn.back()]>=x[i])qmn.pop_back();
		qmn.push_back(i);
		int L=i;
		while(topmx&&x[smx[topmx].id]<x[i]){
			L=min(smx[topmx].l,L);
			topmx--;
		}
		smx[++topmx]={L,i,i};
		L=i;
		while(topmn&&x[smn[topmn].id]>x[i]){
			L=min(smn[topmn].l,L);
			topmn--;
		}
		smn[++topmn]={L,i,i};
		if(i<k)dp[i]=0;
	}
	dp[k]=mx-mn;
	topc=1;
	c[1]=0;
	change(1,1,n,1,dp[0],mx,mn);
	for(int i=k+1;i<=n;i++){
		x[i]^=dp[i-1];
		while(!qmx.empty()&&qmx.front()<=i-k)qmx.pop_front();
		while(!qmn.empty()&&qmn.front()<=i-k)qmn.pop_front();
		while(!qmx.empty()&&x[qmx.back()]<=x[i])qmx.pop_back();
		qmx.push_back(i);
		while(!qmn.empty()&&x[qmn.back()]>=x[i])qmn.pop_back();
		qmn.push_back(i);
		int L=i;
		while(topmx&&x[smx[topmx].id]<x[i]){
			L=min(smx[topmx].l,L);
			topmx--;
		}
		int p=getpos(L-1);
		if(p<=topc)update_max(p,topc,1,n,1,x[i]);
		smx[++topmx]={L,i,i};
		L=i;
		while(topmn&&x[smn[topmn].id]>x[i]){
			L=min(smn[topmn].l,L);
			topmn--;
		}
		p=getpos(L-1);
		if(p<=topc)update_min(p,topc,1,n,1,x[i]);
		smn[++topmn]={L,i,i};
		int j=i-k;
		if(j>=k){
			while(topc&&dp[j]<=dp[c[topc]]){
				change(topc,1,n,1,inf,-inf,inf);
				topc--;
			}
			c[++topc]=j;
			change(topc,1,n,1,dp[j],x[qmx.front()],x[qmn.front()]);
		}
		if(ask(1,n,1,n,1)<0)dp[i]=dp[c[1]];
		else{
			int q=findans(1,n,1);
			dp[i]=ASK(q,1,n,1,7);
			if(q<topc)dp[i]=min(dp[i],dp[c[q+1]]);
		}
	}
	for(int i=1;i<=n;i++)cout<<dp[i]<<"\n";
	return 0;
}
```

::::
