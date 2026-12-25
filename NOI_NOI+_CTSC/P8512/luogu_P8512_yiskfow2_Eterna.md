可以看到操作只有赋值和全局和，容易想到 ODT。

但每次操作都是一个赋值序列，哪怕我们 $O(1)$ 一次操作也不行。

但是这样做的话不同时间的操作可能会互相影响，我们把询问离线下来，然后扫一遍。处理出每个赋值操作对答案的贡献。

操作时用树状数组计算答案。

维护时间戳的这种套路有时还是想不到，做的时候十分艰难。

放个代码：


```cpp
//#include<bits/stdc++.h>
#include<iostream>
#include<set>
#include<vector>
#define IT std::set<node>::iterator
#define rd read()
#define int long long
#define min(a,b) (a<b?a:b)
#define max(a,b) (a>b?a:b)
#define gc getchar()
#define N 500005
using namespace std;
inline int read()
{
	register int x=0,s=gc;
	while(!isdigit(s))s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
int c[N],n,m,q;
int sum(int x)
{
	int s=0;
	for(int i=x;i;i^=(i&(-i)))s+=c[i];
	return s;
}
void add(int x,int y)
{
	if(!x)return;
	for(int i=x;i<=n;i+=(i&(-i)))c[i]+=y;
}
struct node
{
	int l,r,t;
	mutable int x;
	node(int L=-1,int R=-1,int T=0,int X=0): l(L),r(R),t(T),x(X){}
	bool operator<(const node &o)const{return l < o.l;}
};std::set<node> s;
IT split(register int pos)
{
	IT it=s.lower_bound(node(pos));
	if(it!=s.end()&&it->l==pos)return it;
	it--;
	int L=it->l,R=it->r,T=it->t,V=it->x;
	s.erase(it);s.insert(node(L,pos-1,T,V));
	return s.insert(node(pos,R,T,V)).first;
}
inline void assign_val(register int l,register int r,int t,register int val)
{
	IT itr=split(r+1),itl=split(l),it=itl;
	for(;it!=itr;it++)add(it->t,-(it->r-it->l+1)*it->x);
	s.erase(itl,itr);
	s.insert(node(l,r,t,val));
	add(t,(r-l+1)*val);
}
struct qr1
{
	int l,id;
};
vector<qr1> qq[N];
struct qr2
{
	int l,r,x;
}qr[N];
int ans[N];
signed main()
{
	n=rd,m=rd,q=rd;
	s.insert(node(1,m,0,0));
	for(int i=1;i<=n;i++)
	{
		qr[i].l=rd;qr[i].r=rd;qr[i].x=rd;
	} 
	for(int i=1;i<=q;i++)
	{
		int l=rd,r=rd;
		qq[r].push_back({l,i});
	}
	for(int i=1;i<=n;i++)
	{
		assign_val(qr[i].l,qr[i].r,i,qr[i].x);
		for(auto j:qq[i])ans[j.id]=sum(i)-sum(j.l-1);
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<endl;
	return 0;
}
```
