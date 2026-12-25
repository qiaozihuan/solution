~~我什么时候能口紫题了？~~

思路想出来的时候提交通过 $5:1$，写完代码两天后了 $47:20$，我真是太摆了。

## 题意

给定 $n$ 个数 $a_i$，$m$ 次询问，每次给定 $l,r,c$，令 $c$ 从 $a_l$ 操作到 $a_r$，对于每次操作，若 $c$ 大于 $a_i$，令 $c=c+1$；若 $c$ 小于 $a_i$，令 $c=c-1$ ，求 $c$ 的终值。

## 思路

观察到值域不大，我们考虑对于每次存下遍历到 $a_i$ 时每一个可能的初值会变成的值 $chg_i$ ，每一次操作我们**令所有小于 $a_i$ 的 $chg$ 的值加 $1$ ，所有大于 $a_i$ 的 $chg$ 值减 $1$**，每次对于询问，我们将其离线，然后从 $1$ 到 $n$ 遍历 $a_i$，遍历到询问的 $l$ 的时候找到 $l$ 对应 $chg$ 中的位置，当跑到 $r$ 的时候将对应位置的 $chg_i$ 作为答案取出，取出这一部分可以用优先队列来完成。

那我们现在需要满足快速地完成：

- 区间加/减 $1$；
- 查找某一个值在数组中的位置。

第一条不难想到用数据结构，线段树或者树状数组皆可；至于第二条，我们不难发现序列 $chg$ 无论如何操作，永远**单调不降**，所以考虑线段树或树状数组上二分，这里我采用的线段树上二分的操作。

然后这个题就做出来了。

~~要注意不要出现 UB，我因为某一行 UB 了调了好久。~~

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define hc putchar('\n')
#define kg putchar(' ')
template<typename T>
void read(T& x){x=0;char ch=getchar();long long f=1;while(!isdigit(ch)){if(ch=='-')f*=-1;ch=getchar();}while(isdigit(ch)){x=x*10+ch-48;ch=getchar();}x*=f;}
template<typename T,typename... Args>
void read(T& first,Args&... args){read(first);read(args...);}
template<typename T>
void write(T arg){T x=arg;if (x<0){putchar('-');x=-x;}if(x>9){write(x/10);}putchar(x%10+'0');}
template<typename T,typename... Args>
void write(T arg,Args... args){write(arg);if(sizeof...(args) !=0){putchar(' ');write(args...);}}
const int N=5e5+10,M=2e6+5;
struct segmentree{
	int l,r;
	ll val,lazy;
}tr[M<<2];
#define lc root<<1
#define rc (root<<1)|1
ll a[N],n,m;
void pushup(int root){
	tr[root].val=max(tr[lc].val,tr[rc].val);
}
void build(int root,int l,int r){
	tr[root].l=l,tr[root].r=r;
	if(l==r){
		tr[root].val=l-N;
		return;
	}
	int mid=l+(r-l>>1);
	build(lc,l,mid);
	build(rc,mid+1,r);
	pushup(root);
}
void pushdown(int root){
	if(tr[root].lazy){
		tr[lc].val+=tr[root].lazy,tr[rc].val+=tr[root].lazy;
		tr[lc].lazy+=tr[root].lazy,tr[rc].lazy+=tr[root].lazy;
		tr[root].lazy=0;
	}
}
void update(int root,int l,int r,int val){
	if(l<=tr[root].l&&r>=tr[root].r){
		tr[root].lazy+=val;
		tr[root].val+=val;
		return;
	}
	pushdown(root);
	int mid=tr[root].l+(tr[root].r-tr[root].l>>1);
	if(l<=mid)update(lc,l,r,val);
	if(r>mid)update(rc,l,r,val);
	pushup(root);
}
ll findval(int root,ll pos){
	if(tr[root].l==tr[root].r)return tr[root].val;
	pushdown(root);
	ll mid=tr[root].l+tr[root].r>>1;
	if(pos<=mid)return findval(lc,pos);
	return findval(rc,pos);
}
ll findpos(int root,ll val){
	if(tr[root].l==tr[root].r)return tr[root].l;
	pushdown(root);
	if(val<=tr[lc].val)return findpos(lc,val);
	return findpos(rc,val);
}
struct asks{
	ll l,r,c,id;
	ll pos;
	friend bool operator >(asks a,asks b){
		return a.r>b.r;
	}
}ask[N];
ll ans[N];
priority_queue<asks,vector<asks>,greater<asks> > q;
bool cmp(asks a,asks b){
	return a.l<b.l;
}
int main(){
	read(n,m);
	for(int i=1;i<=n;i++){
		read(a[i]);
	}
	for(int i=1;i<=m;i++){
		read(ask[i].l,ask[i].r,ask[i].c);
		ask[i].id=i;
	}
	sort(ask+1,ask+1+m,cmp);
	build(1,1,M);
	ll idx=0;
	for(int i=1;i<=n;i++){
		while(idx<m&&ask[idx+1].l==i){
			++idx;
			ask[idx].pos=findpos(1,ask[idx].c);
			q.push(ask[idx]);
		}
		ll beg=findpos(1,a[i]),fin=findpos(1,a[i]+1)-1;
		update(1,1,beg-1,1),update(1,fin+1,M,-1);
		while(!q.empty()&&q.top().r==i){
			ans[q.top().id]=findval(1,q.top().pos);
			q.pop();
		}
	}
	for(int i=1;i<=m;i++)write(ans[i]),putchar('\n');
	return 0;
}
```
管理员大大如果再有问题能帮忙改一下吗我是真找不到格式哪有问题了。
