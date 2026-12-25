题意应该已经比较简洁了不再赘述。

如果没有删除操作，这道题无疑是简单的。我们要求的就是每个队列第 $K$ 个加入的数字是什么。如何求解？考虑可以对队列编号扫描线，维护当前队列每个时间点有多少人。我们要找的就是当前询问时间点前最早的有 $\ge B$ 个人的时间点，显然的这个时间点也一定是 $1$ 操作，答案就是这次操作的 $C$。

那我们再回来考虑有删除操作怎么办。我们现在要求的第 $B$ 个人，相当于所有来过的人中第 $B+x$ 个人，其中 $x$ 为离开的人。我们就要找当前询问时间前最早的累计有 $\ge B+x$ 个人来过的时间点。

因此，我们可以先预处理出每个询问的 $x$，直接求删除的数量并不简单，考虑删除数量等于总数量减剩余数量，维护总数量与剩余数量并不困难。我们需要用两个数据结构，一个维护区间加单点查询，另一个维护区间加区间 chkmax 单点查询。可以用树状数组和线段树维护。

然后后面查询部分再用一个数据结构维护区间加和某点前第一个比某值大的位置。所以可以用线段树维护，查询在线段树上二分即可。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=250005;
#define ll long long
const ll Inf=0x3f3f3f3f3f3f3f3f;
int n,m,Q,res[N];
struct node{
	int opt,l,r,c,k,A;
	ll B;
}q[N];
vector<int>ADD[N],DEL[N];
vector<pair<int,ll> >QUE[N];
inline int ls(int x){return x<<1;}
inline int rs(int x){return x<<1|1;}
namespace BIT1{
	ll val[N];
	inline int lowbit(int x){return x&(-x);}
	inline void add(int l,int r,ll k){
		int x=l;while(x<=n)val[x]+=k,x+=lowbit(x);
		x=r+1;while(x<=n)val[x]-=k,x+=lowbit(x);
		return;
	}
	inline ll query(int x){
		ll cnt=0;while(x)cnt+=val[x],x-=lowbit(x);
		return cnt;
	}
};
namespace seg2{
	ll mx[N<<2],tag[N<<2],chk[N<<2];
	inline void push_down_tag(int x,ll k){
		mx[x]+=k;tag[x]+=k;
		if(chk[x]!=-Inf)chk[x]+=k;
		return;
	}
	inline void push_down_chk(int x,ll k){
		mx[x]=max(mx[x],k);chk[x]=max(chk[x],k);
		return;
	}
	inline void push_down(int x){
		if(tag[x]){
			push_down_tag(ls(x),tag[x]);
			push_down_tag(rs(x),tag[x]);
			tag[x]=0;
		}
		if(chk[x]!=-Inf){
			push_down_chk(ls(x),chk[x]);
			push_down_chk(rs(x),chk[x]);
			chk[x]=-Inf;
		}
		return;
	}
	void build(int x,int l,int r){
		chk[x]=-Inf;
		if(l==r)return;
		int mid=l+r>>1;
		build(ls(x),l,mid);
		build(rs(x),mid+1,r);
		return;
	}
	void add(int x,int nowl,int nowr,int l,int r,ll k){
		if(l<=nowl&&nowr<=r)return void(push_down_tag(x,k));
		int mid=nowl+nowr>>1;
		push_down(x);
		if(l<=mid)add(ls(x),nowl,mid,l,r,k);
		if(mid<r)add(rs(x),mid+1,nowr,l,r,k);
		return;
	}
	void chkmax(int x,int nowl,int nowr,int l,int r){
		if(l<=nowl&&nowr<=r)return void(push_down_chk(x,0));
		int mid=nowl+nowr>>1;
		push_down(x);
		if(l<=mid)chkmax(ls(x),nowl,mid,l,r);
		if(mid<r)chkmax(rs(x),mid+1,nowr,l,r);
		return;
	}
	ll query(int x,int l,int r,int p){
		if(l==r)return mx[x];
		int mid=l+r>>1;
		push_down(x);
		return p<=mid?query(ls(x),l,mid,p):query(rs(x),mid+1,r,p);
	}
};
namespace seg3{
	ll mx[N<<2],tag[N<<2];
	inline void push_up(int x){
		mx[x]=max(mx[ls(x)],mx[rs(x)]);
		return;
	}
	inline void push_down_tag(int x,ll k){
		mx[x]+=k;tag[x]+=k;
		return;
	}
	inline void push_down(int x){
		if(!tag[x])return;
		push_down_tag(ls(x),tag[x]);
		push_down_tag(rs(x),tag[x]);
		tag[x]=0;
		return;
	}
	void add(int x,int nowl,int nowr,int l,int r,ll k){
		if(l<=nowl&&nowr<=r)return void(push_down_tag(x,k));
		int mid=nowl+nowr>>1;
		push_down(x);
		if(l<=mid)add(ls(x),nowl,mid,l,r,k);
		if(mid<r)add(rs(x),mid+1,nowr,l,r,k);
		push_up(x);
		return;
	}
	int query(int x,int l,int r,int p,ll k){
		if(mx[x]<k)return 0;
		if(p<l)return 0;
		if(l==r)return q[l].c;
		int mid=l+r>>1;
		push_down(x);
		return mx[ls(x)]>=k?query(ls(x),l,mid,p,k):query(rs(x),mid+1,r,p,k);
	}
};
inline void solve(){
	cin>>n>>m>>Q;
	seg2::build(1,1,n);
	for(int i=1;i<=Q;++i){
		cin>>q[i].opt;
		if(q[i].opt==1)
			cin>>q[i].l>>q[i].r>>q[i].c>>q[i].k,
			ADD[q[i].l].push_back(i),DEL[q[i].r+1].push_back(i),
			BIT1::add(q[i].l,q[i].r,q[i].k),
			seg2::add(1,1,n,q[i].l,q[i].r,q[i].k);
		else if(q[i].opt&1)
			cin>>q[i].A>>q[i].B,
			QUE[q[i].A].push_back({i,q[i].B+BIT1::query(q[i].A)-seg2::query(1,1,n,q[i].A)});
		else 
			cin>>q[i].l>>q[i].r>>q[i].k,
			seg2::add(1,1,n,q[i].l,q[i].r,-q[i].k),
			seg2::chkmax(1,1,n,q[i].l,q[i].r);
	}
	for(int i=1;i<=n;++i){
		for(vector<int>::iterator it=ADD[i].begin();it!=ADD[i].end();++it)seg3::add(1,1,Q,*it,Q,q[*it].k);
		for(vector<int>::iterator it=DEL[i].begin();it!=DEL[i].end();++it)seg3::add(1,1,Q,*it,Q,-q[*it].k);
		for(vector<pair<int,ll> >::iterator it=QUE[i].begin();it!=QUE[i].end();++it)res[it->first]=seg3::query(1,1,Q,it->first,it->second);
	}
	for(int i=1;i<=Q;++i)if(q[i].opt==3)cout<<res[i]<<endl;
	return;
}
int main(){
	IOS;
	int _=1;
	while(_--)solve();
	return 0;
}
/*
华风夏韵，洛水天依！ 
*/
```
[记录](https://www.luogu.com.cn/record/297247112)。
