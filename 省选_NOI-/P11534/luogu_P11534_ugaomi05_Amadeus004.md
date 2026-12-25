制造一个部件时，启动的机器编号是连续的，其开始启动的时间也是连续的。所以启动等价于将一个区间内的数赋值为公差为 $1$ 的等差数列。要维护这段区间的信息，我们只需要区间左端点 $L$，等差数列的首项 $T$ 即可。

不难发现，我们要做的事等价于区间推平，求每次操作后区间内每个位置当前值与先前值的差值之和，可以用 ODT 维护。每次修改最多增加两个区间，最少减少一个区间，复杂度正确。

考虑统计答案，对于 $s_i$，只有 $\Delta T\ge s_i$ 的情况才会造成贡献。用二元组 $(\Delta T,l)$ 存下每次修改时等差数列首项的差值与区间长度，丢到 vector 内排序，从大到小累计相加即可得到答案。

第一次启动的情况可以通过将初始区间赋为极大值避免讨论，这种情况下 $\Delta T<0,s_i>0$，必定不会产生贡献。

## Code
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
inline ll read(){
	ll x=0,t=1;
	char a;
	while(!isdigit(a=getchar()))t=a=='-'?-1:t;
	do{x=(x<<3)+(x<<1)+(a^48);}while(isdigit(a=getchar()));
	return x*t;
}
inline void write(ll x){
	if(x<0)putchar('-'),x=-x;
	if(x>9)write(x/10);
	putchar(x%10^48);
}
const int N=2e5+5;
ll n,m,k,tim;
struct question{ll x,id,ans;}q[N];
inline bool cmp1(question x,question y){return x.x>y.x;}
inline bool cmp2(question x,question y){return x.id<y.id;}
struct node{
	ll l,r;mutable ll v;
	node(ll l,ll r=0,ll v=0):l(l),r(r),v(v){}
	inline bool operator<(const node &x)const{return l<x.l;}
};
set<node>s;
vector<pair<ll,ll>>G;
#define iter set<node>::iterator
inline iter split(ll pos){
	iter it=s.lower_bound(node(pos));
	if(it!=s.end() and it->l==pos)return it;
	it--;
	if(it->r<pos)return s.end();
	ll l=it->l,r=it->r,v=it->v;
	s.erase(it),s.insert(node(l,pos-1,v));
	return s.insert(node(pos,r,v+pos-l)).first;
}
inline void assign(ll l,ll r,ll x){
	iter itr=split(r+1),itl=split(l);
	ll tmp=x;
	for(iter it=itl;it!=itr;it++)
		G.push_back({tmp-it->v,it->r-it->l+1}),tmp+=it->r-it->l+1;
	s.erase(itl,itr),s.insert(node(l,r,x));
}
int main(){
	n=read(),m=read(),k=read(),s.insert(node(1,n,1e12));
	while(m--){
		ll l=read(),r=read();
		assign(l,r,tim),tim+=r-l+1;
	}
	for(int i=1;i<=k;i++)q[i].x=read(),q[i].id=i;
	sort(q+1,q+k+1,cmp1),sort(G.begin(),G.end()),reverse(G.begin(),G.end());
	for(int i=1,j=0;i<=k;i++){
		while(j<G.size() and G[j].first>q[i].x)
			q[i].ans+=G[j++].second;
		q[i].ans+=q[i-1].ans;
	}
	sort(q+1,q+k+1,cmp2);
	for(int i=1;i<=k;i++)write(q[i].ans),putchar(' ');
	return 0;
}
```
