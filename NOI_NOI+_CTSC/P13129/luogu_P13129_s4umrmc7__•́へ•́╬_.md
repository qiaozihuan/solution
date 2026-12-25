## 思路

给定时间，要求一个点，最早什么时候变成这个颜色的，然后一直不变到给定的时间的。

考虑线段树合并，线段树下标为时间轴。

线段树要维护最右的有值的时间及颜色，还要维护整个区间是否只有一种颜色。

查询在线段树上二分即可。

## implementation

```cpp
#include<stdio.h>
#include<vector>
#define N 1000009
#define pr pair<int,int> 
using namespace std;
inline char nc()
{
	static char*l,*r,buf[99999];
	return l==r&&(r=(l=buf)+fread(buf,1,99999,stdin),l==r)?EOF:*l++;
}
inline void read(int&x)
{
	char c=nc();for(;c<'0'||'9'<c;c=nc());
	for(x=0;'0'<=c&&c<='9';x=(x<<3)+(x<<1)+(c^48),c=nc());
}
int n,m,q,f[N],ans1[N],ans2[N];vector<int>tim[N],col[N];
struct data
{
	int p,c;bool f;
	inline data operator+(const data&x)const
	{
		if(!c)return x;
		if(!x.c)return*this;
		return(data){x.f&&c==x.c?p:x.p,x.c,f&&x.f&&c==x.c};
	}
};
struct node
{
	node*l,*r;data x;
}*rt[N];
inline void onion(node*&i,node*j)
{
	if(!i){i=j;return;}
	if(!j)return;
	onion(i->l,j->l);onion(i->r,j->r);
	if(i->l)
		if(i->r)i->x=i->l->x+i->r->x;
		else i->x=i->l->x;
	else if(i->r)i->x=i->r->x;
}
inline void add(node*&i,int l,int r,int p,int c)
{
	if(!i)i=new node{0,0};
	if(l==r){i->x=(data){p,c,1};return;}
	int mid=l+r>>1;
	if(p<=mid)add(i->l,l,mid,p,c);
	else add(i->r,mid+1,r,p,c);
	if(i->l)
		if(i->r)i->x=i->l->x+i->r->x;
		else i->x=i->l->x;
	else if(i->r)i->x=i->r->x;
}
inline data qry(node*i,int l,int r,int p)
{
	if(!i||p<l)return(data){0,0,0};
	if(r<=p)return i->x;
	int mid=l+r>>1;
	data ll=qry(i->l,l,mid,p),rr=qry(i->r,mid+1,r,p);
	if(!rr.c)return ll;
	if(!ll.c||!rr.f)return rr;
	return ll+rr;
}
main()
{
	read(n);read(m);for(int i=1;i<n;read(f[i]),--f[i++]);
	for(int i=0,o,x;i<m;++i)if(read(o),read(x),--x,o^2)
		read(o),tim[x].emplace_back(i+1),col[x].emplace_back(o);
	else tim[x].emplace_back(i+1),col[x].emplace_back(~q++);
	for(int i=n-1;i>=0;--i)
	{
		for(int j=0;j<tim[i].size();++j)if(col[i][j]>>31)
		{
			data ans=qry(rt[i],1,m,tim[i][j]);
			ans1[~col[i][j]]=ans.c;ans2[~col[i][j]]=ans.p;
		}
		else add(rt[i],0,m-1,tim[i][j],col[i][j]);
		if(i)onion(rt[f[i]],rt[i]);
	}
	for(int i=0;i<q;printf("%d %d\n",ans1[i],ans2[i]),++i);
}
```
