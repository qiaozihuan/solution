基础吉司机线段树练习题。

考虑设 $f_i$ 表示以 $i$ 作为右端点历史能够延申到的最小的左端点。那么答案是 $\sum_{i=1}^n (i-f_i+1)=n+\dfrac{n\times (n+1)}{2}-\sum_{i=1}^n f_i$。那么我们只需要每次询问求出 $\sum_{i=1}^n f_i$ 即可。

考虑这个事情怎么做。容易知道 $op=0$ 时对这个值是无影响的，只有 $op=1$ 时改变。$op=1$ 操作 $l,r$ 时，我们找到当前包含 $[l,r]$ 的极大全 $\texttt{1}$ 区段 $[l',r']$，即操作完 $l,r$ 之后会形成 $[l',r']$ 这一个大的全是 $\texttt{1}$ 的段，那么会有 $i\in[l',r'],f_i\leftarrow \min(f_i,l')$。这个区间取 $\min$ 显然是吉司机线段树的板子。

现在只需要解决找到 $l',r'$ 的问题。这个是基础的线段树问题。新开一棵普通的线段树维护一段区间内左边和右边的最长连续 $\texttt{1}$ 段的长度，维护是简单的。询问 $[l,r]$ 能延申出的极大 $[l',r']$ 时只需要找到区间 $[1,l-1]$ 的右边最长连续 $\texttt{1}$ 的长度 $x$ 和区间 $[r+1,n]$ 的左边最长连续 $\texttt{1}$ 的长度 $y$，则会有 $l'=l-x,r'=r+y$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls (cur<<1)
#define rs (cur<<1|1)
#define mid (l+r>>1)
using namespace std;
const int N=3e5+5,inf=1e18;
int n,m,b[N],add_a[N<<2],add_a1[N<<2],tg[N<<2];
char a[N];
struct node{int sum,maxa,sec,cnt;}tr[N<<2];
struct node2{int ld,rd,c0,c1;}tr2[N<<2];
void ps(int cur){
	tr[cur].maxa=max(tr[ls].maxa,tr[rs].maxa);
	tr[cur].sum=tr[ls].sum+tr[rs].sum;
	if(tr[ls].maxa==tr[rs].maxa)tr[cur].cnt=tr[ls].cnt+tr[rs].cnt,tr[cur].sec=max(tr[ls].sec,tr[rs].sec);
	else if(tr[ls].maxa>tr[rs].maxa)tr[cur].cnt=tr[ls].cnt,tr[cur].sec=max(tr[ls].sec,tr[rs].maxa);
	else tr[cur].cnt=tr[rs].cnt,tr[cur].sec=max(tr[ls].maxa,tr[rs].sec);
	return; 
}
void bd(int cur,int l,int r){
	if(l==r)return tr[cur]={b[l],b[l],-inf,1},void();
	return bd(ls,l,mid),bd(rs,mid+1,r),ps(cur),void();
}
void ad(int cur,int l,int r,int k1,int k3){
	tr[cur].sum+=tr[cur].cnt*k1+(r-l+1-tr[cur].cnt)*k3;
	tr[cur].maxa+=k1,add_a[cur]+=k1,add_a1[cur]+=k3;
	if(tr[cur].sec!=-inf)tr[cur].sec+=k3;
	return;
}
void pd(int cur,int l,int r){
	int mx=max(tr[ls].maxa,tr[rs].maxa);
	if(tr[ls].maxa==mx)ad(ls,l,mid,add_a[cur],add_a1[cur]);
	else ad(ls,l,mid,add_a1[cur],add_a1[cur]);
	if(tr[rs].maxa==mx)ad(rs,mid+1,r,add_a[cur],add_a1[cur]);
	else ad(rs,mid+1,r,add_a1[cur],add_a1[cur]);
	add_a[cur]=add_a1[cur]=0;
	return;
}
void upd(int cur,int l,int r,int x,int y,int val){
	if(l>y||r<x||tr[cur].maxa<=val)return;
	if(x<=l&&r<=y&&tr[cur].sec<val)return ad(cur,l,r,val-tr[cur].maxa,0);
	return pd(cur,l,r),upd(ls,l,mid,x,y,val),upd(rs,mid+1,r,x,y,val),ps(cur),void();
}
int qy(int cur,int l,int r,int x,int y){
	if(l>y||r<x)return 0;
	if(x<=l&&r<=y)return tr[cur].sum;
	return pd(cur,l,r),qy(ls,l,mid,x,y)+qy(rs,mid+1,r,x,y);
}
node2 mg(node2 x,node2 y){
	node2 tmp;
	if(!x.c0)tmp.ld=x.ld+y.ld;
	else tmp.ld=x.ld;
	if(!y.c0)tmp.rd=x.rd+y.rd;
	else tmp.rd=y.rd;
	tmp.c0=x.c0+y.c0,tmp.c1=x.c1+y.c1;
	return tmp;
}
void ps2(int cur){tr2[cur]=mg(tr2[ls],tr2[rs]);}
void bd2(int cur,int l,int r){
	tg[cur]=-1;
	if(l==r){
		if(a[l]=='1')tr2[cur]={1,1,0,1};
		else tr2[cur]={0,0,1,0};
		return;
	}
	return bd2(ls,l,mid),bd2(rs,mid+1,r),ps2(cur),void();
}
void ad2(int cur,int l,int r,int op){
	tg[cur]=op;
	if(op==1)tr2[cur]={r-l+1,r-l+1,0,r-l+1};
	else tr2[cur]={0,0,r-l+1,0};
	return;
}
void pd2(int cur,int l,int r){
	if(tg[cur]==-1)return;
	ad2(ls,l,mid,tg[cur]),ad2(rs,mid+1,r,tg[cur]);
	return tg[cur]=-1,void();
}
void upd2(int cur,int l,int r,int x,int y,int op){
	if(l>y||r<x)return;
	if(x<=l&&r<=y)return ad2(cur,l,r,op),void();
	return pd2(cur,l,r),upd2(ls,l,mid,x,y,op),upd2(rs,mid+1,r,x,y,op),ps2(cur),void();
}
node2 qy2(int cur,int l,int r,int x,int y){
	if(x<=l&&r<=y)return tr2[cur];
	pd2(cur,l,r);
	if(x<=mid&&y>mid)return mg(qy2(ls,l,mid,x,y),qy2(rs,mid+1,r,x,y));
	else if(x<=mid)return qy2(ls,l,mid,x,y);
	else return qy2(rs,mid+1,r,x,y);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	int lst=0;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(a[i]=='0')lst=i,b[i]=i+1;
		else b[i]=lst+1;
	}
	int bas=n*(n+1)/2+n;
	bd(1,1,n),bd2(1,1,n),cout<<bas-qy(1,1,n,1,n)<<"\n";
	while(m--){
		int op,l,r;
		cin>>l>>r>>op,upd2(1,1,n,l,r,op);
		if(op==1){
			int x=0,y=0;
			if(l!=1)x=qy2(1,1,n,1,l-1).rd;
			if(r!=n)y=qy2(1,1,n,r+1,n).ld;
			upd(1,1,n,l-x,r+y,l-x);
		}
		cout<<bas-qy(1,1,n,1,n)<<"\n";
	}
	return 0;
}
```
