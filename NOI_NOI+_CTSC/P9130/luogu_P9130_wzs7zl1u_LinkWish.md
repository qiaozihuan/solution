提供一种代码难度稍微大一点，但是思路极其简单的解法。

不难想到线段树分治，使用可持久化平衡树来维护空白的区间。

一次操作可以看做删除位置大于等于给定位置的最开始的若干个白块。注意一下边界情况，即长度不能直接分成若干个区间的和时，需要再次拆分成小区间再继续操作。

时间复杂度 $O(n\log^2n)$，虽然空间复杂度也是 $O(n\log n)$，由于空间常数较大，记得把数组开大一点。

```cpp
//Linkwish's code
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define fi first
#define se second
#define si static inline
using namespace std;
typedef const int ci;
typedef const long long cl;
typedef long long ll;
typedef long double ld;
typedef __int128 li;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
const int iinf=INT_MAX;
const ll linf=LLONG_MAX;
const ld pi=acos(-1);
template<typename T>
si bool gmax(T &x,T y)
{if(y>x){x=y;return 1;}return 0;}
template<typename T>
si bool gmin(T &x,T y)
{if(y<x){x=y;return 1;}return 0;}
ci N=100005,mod=1e9+7,lim=2e14;
int n,all;

struct node{
	int l,r,sum,len;
	int ls,rs,key;
}t[N*100];
int cnt;
int rt[N*10],bb;
mt19937 R(time(0));
si int np(int l,int r){
	cnt++;
	t[cnt].l=l,t[cnt].r=r,t[cnt].sum=li(l+r)*(r-l+1)/2%mod;
	t[cnt].ls=t[cnt].rs=0,t[cnt].key=R(),t[cnt].len=r-l+1;
	return cnt;
}
si void push_up(int x){
	t[x].sum=(t[t[x].ls].sum+t[t[x].rs].sum+li(t[x].l+t[x].r)*(t[x].r-t[x].l+1)/2%mod)%mod;
	t[x].len=t[t[x].ls].len+t[t[x].rs].len+t[x].r-t[x].l+1;
}
void split(int pre,int &x,int &y,int k){
	if(!pre)return x=y=0,void();
	int cur=++cnt;
	t[cur]=t[pre];
	if(t[cur].r>=k){
		y=cur;
		split(t[pre].ls,x,t[cur].ls,k);
	}
	else{
		x=cur;
		split(t[pre].rs,t[cur].rs,y,k);
	}
	push_up(cur);
}
void splitl(int pre,int &x,int &y,int k){
	if(!pre)return x=y=0,void();
	int cur=++cnt;
	t[cur]=t[pre];
	if(k<=t[t[pre].ls].len){
		y=cur;
		splitl(t[pre].ls,x,t[cur].ls,k);
	}
	else{
		x=cur;
		splitl(t[pre].rs,t[cur].rs,y,k-t[t[x].ls].len-t[x].r+t[x].l-1);
	}
	push_up(cur);
}
int merge(int x,int y){
	if(!x||!y)return x+y;
	int cur=++cnt;
	if(t[x].key<t[y].key){
		t[cur]=t[x];
		t[cur].rs=merge(t[cur].rs,y);
	}
	else{
		t[cur]=t[y];
		t[cur].ls=merge(x,t[cur].ls);
	}
	push_up(cur);
	return cur;
}
si void insert(int &nrt,int l,int r){
	int a,b;
	split(nrt,a,b,l);
	nrt=merge(a,merge(np(l,r),b));
}
si void adjust(int pos,int len){
	int a,b,c;
	split(rt[bb],a,b,pos);
	int now=b,v,nxt;
	while(t[now].ls)now=t[now].ls;
	if(t[now].l<pos)insert(a,t[now].l,pos-1),v=len+pos-t[now].l;
	else v=len;
	split(b,b,c,v);
	if(t[b].len!=v){
		nxt=b;
		while(t[nxt].rs)nxt=t[nxt].rs;
		if(t[now].l==t[nxt].l&&t[now].r==t[nxt].r)insert(c,max(pos,t[nxt].l)+len,t[nxt].r);
		else insert(c,t[nxt].l+v-(t[b].len-t[nxt].r+t[nxt].l-1),t[nxt].r);
	}
	rt[++bb]=merge(a,c);
}

struct opr{int pos,len;};
vector<opr> g[N<<2];
si int ls(int x){return x<<1;}
si int rs(int x){return x<<1|1;}
void add(int x,int l,int r,int L,int R,opr k){
	if(l>=L&&r<=R)return g[x].push_back(k),void();
	int mid=(l+r)>>1;
	if(L<=mid)add(ls(x),l,mid,L,R,k);
	if(R>mid)add(rs(x),mid+1,r,L,R,k);
}
void solve(int x,int l,int r){
	int tmp=bb,tc=cnt;
	for(opr i:g[x]){
		if(i.len)adjust(i.pos,i.len);
	}
	if(l==r){
		cout<<(all-t[rt[bb]].sum+mod)%mod<<endl;
		bb=tmp,cnt=tc;
		return ;
	}
	int mid=(l+r)>>1;
	solve(ls(x),l,mid);
	solve(rs(x),mid+1,r);
	bb=tmp,cnt=tc;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	map<int,pii> lst;
	for(int i=1,pos,len;i<=n;i++){
		cin>>pos>>len;
		if(lst.count(pos))add(1,1,n,lst[pos].fi,i-1,opr{pos,lst[pos].se});
		lst[pos]=pii(i,len);
	}
	for(auto i:lst)add(1,1,n,i.se.fi,n,opr{i.fi,i.se.se});
	rt[++bb]=np(1,lim),all=li(1+lim)*lim/2%mod;
	solve(1,1,n);
	return 0;
}
```

update：可持久化线段树也可以维护线段树分治上的操作，并且代码简单一些，只不过要注意复杂度的保证，不要写成了伪的带撤销势能分析，要严格 $O(\log n)$ 完成单次操作。维护的东西不太一样，线段树维护的是值域。

```cpp
//Linkwish's code
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define fi first
#define se second
#define si static inline
using namespace std;
typedef const int ci;
typedef const long long cl;
typedef long long ll;
typedef long double ld;
typedef __int128 li;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
const int iinf=INT_MAX;
const ll linf=LLONG_MAX;
const ld pi=acos(-1);
template<typename T>
si bool gmax(T &x,T y)
{if(y>x){x=y;return 1;}return 0;}
template<typename T>
si bool gmin(T &x,T y)
{if(y<x){x=y;return 1;}return 0;}
ci N=100005,mod=1e9+7,lim=2e14;
int n;
struct node{
	int ls,rs,sum,len;
	bool full;
}t[N*120];
int rt[N],cnt,cur;
si void push_up(int x){
	t[x].sum=(t[t[x].ls].sum+t[t[x].rs].sum)%mod;
	t[x].full=t[t[x].ls].full&t[t[x].rs].full;
	t[x].len=t[t[x].ls].len+t[t[x].rs].len;
}
void adjust(int pre,int &x,int l,int r,int goal,int &k){
	t[x=++cnt]=t[pre];
	if(!k)return ;
	if(l==r){
		if(!t[x].full&&k)t[x].sum=l%mod,t[x].full=1,k--,t[x].len=1;
		return ;
	}
	if(goal<=l&&k>=r-l+1-t[x].len){
		k-=r-l+1-t[x].len,t[x].full=1;
		t[x].sum=li(l+r)*(r-l+1)/2%mod,t[x].len=r-l+1;
		return ;
	}
	int mid=(l+r)>>1;
	if(goal<=mid){
		if(!t[t[x].ls].full)adjust(t[pre].ls,t[x].ls,l,mid,goal,k);
		if(k&&!t[t[x].rs].full)adjust(t[pre].rs,t[x].rs,mid+1,r,goal,k);
	}
	else if(!t[t[x].rs].full)adjust(t[pre].rs,t[x].rs,mid+1,r,goal,k);
	push_up(x);
}

struct opr{int pos,len;};
vector<opr> g[N<<2];
si int ls(int x){return x<<1;}
si int rs(int x){return x<<1|1;}
void add(int x,int l,int r,int L,int R,opr k){
	if(l>=L&&r<=R)return g[x].push_back(k),void();
	int mid=(l+r)>>1;
	if(L<=mid)add(ls(x),l,mid,L,R,k);
	if(R>mid)add(rs(x),mid+1,r,L,R,k);
}
void solve(int x,int l,int r){
	int tmp=cur,p,tc=cnt;
	for(opr i:g[x]){
		cur++,p=i.len;
		adjust(rt[cur-1],rt[cur],1,lim,i.pos,p);
	}
	if(l==r){
		cout<<t[rt[cur]].sum<<endl;
		cur=tmp,cnt=tc;
		return ;
	}
	int mid=(l+r)>>1;
	solve(ls(x),l,mid);
	solve(rs(x),mid+1,r);
	cur=tmp,cnt=tc;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	map<int,pii> lst;
	for(int i=1,pos,len;i<=n;i++){
		cin>>pos>>len;
		if(lst.count(pos))add(1,1,n,lst[pos].fi,i-1,opr{pos,lst[pos].se});
		lst[pos]=pii(i,len);
	}
	for(auto i:lst)add(1,1,n,i.se.fi,n,opr{i.fi,i.se.se});
	solve(1,1,n);
	return 0;
}
```
