- [原题链接](https://www.luogu.com.cn/problem/P9747)

------------

解法什么的不重要，主要想展现一下我的时空双最劣解。

事实上，这题我卡了四发空间、三发时间才通过，最后以 `1.06min 879MB` 喜提最劣解。（

我们不妨思考一个区间合法的一些充分/必要条件，并借此组合得到充要条件。

首先不难发现，当我们进行一次操作后，整个区间的或不变，这意味着最终局面每个数都会变成最初局面所有数的或。且由于操作不会产生新的数，故**区间合法的一个必要条件是区间中存在所有数的或**。

令所有数的或为 $x$。考虑 $x$ 出现两次及以上的情况。若其中两个 $x$ 的位置是 $i,j(i<j)$，若 $i+1=j$，不妨进行操作 $(i-1,i,i,j)/(i,j,j,j+1)$ 依次扩展至区间全为 $x$；否则进行操作 $(i,j-1,i+1,j)$ 使 $i+1=j$，之后重复上述操作。故**区间合法的一个充分条件是区间中存在两个及以上所有数的或**。

此时考虑只有一个所有数的或的情况，不难发现若存在区间 $[l,r]$ 使得其中所有数的或为 $x$，且区间不包含原来 $x$ 的位置，则可以转化至上述情况。否则，考虑到操作若包含原来 $x$ 的位置不会使 $x$ 个数增加，不包含不会产生新的有用区间，故区间不合法。


所有，我们得出**区间合法的充要条件为区间存在所有数的或且存在一个不包含该位置的子区间或为区间所有数的或。**

得出结论后我们考虑如何求这样一个东西。考虑经典结论，某端点固定的区间的或值为 $\log v$ 级别个。把相同的合在一起，把这 $n \log v$ 个形如 $(l,r,i,v)$ 表示左端点在 $[l,r]$ 右端点在 $i$ 的区间或值为 $v$ 拎出来。

对于某个 $(l,r,i,v)$，分情况讨论：

- $a_r = v$：此时找到最大的 $x$，满足 $[x,r-1]$ 存在子区间或值为 $v$,，接着便是对询问的一个区间赋值。

- $a_r \ne v$：此时找到最大的 $x$，满足 $a_x=v$，由于区间 $[r,i]$ 或为 $v$，同理一个区间赋值操作即可。

上述所需要的 $x$ 均可以在求四元组时，指针加桶求得。 

由于我不想写线段树，于是将对询问的赋值拆成两部分，从左往右扫时用 `set` 赋值一次，再倒过来 `BIT` 赋值一次即可。时间复杂度 $O(n \log n \log v)$。

接下来便是喜提最裂解的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=2e6+10;
int T,id,n,m,len,top,v[N],w[N],stk[N];
int C[N],lg[N],fi[N],pre[N],ans[N],st[N][22];
struct Qr
{
	int l,id;
	bool operator<(const Qr o)const{return l==o.l?id<o.id:l<o.l;}
};
struct node{int r,fi;};
set<Qr> s;
vector<Qr> q[N];
vector<int> pos[N];
vector<node> vec[N];
inline int read()
{
	int x=0;char ch=getchar();
	while(ch<'0'||ch>'9') x=getchar();
	while(ch>='0'&&ch<='9') x=(x<<3)+(x<<1)+ch-'0',ch=getchar();
	return x;
}
inline void out(int x)
{
	top=0;
	while(x) stk[++top]=x%10,x/=10;
	for(int i=top;i>=1;i--) putchar(stk[i]+'0');putchar('\n');	
} 
inline int find(int x){return lower_bound(v+1,v+len+1,x)-v;}
inline void add(int x,int y){for(;x;x-=x&-x) C[x]=max(C[x],y);}
inline int query(int x){int res=0;for(;x<=n;x+=x&-x) res=max(res,C[x]);return res;} 
inline int query(int l,int r){return st[l][lg[r-l+1]]|st[r-(1<<lg[r-l+1])+1][lg[r-l+1]];}
inline int Get(int i,int lim)
{
	if(pos[i].empty()||pos[i][0]>lim) return 0;
	int l=0,r=pos[i].size()-1;
	while(l<r)
	{
		int mid=(l+r+1)>>1;
		if(pos[i][mid]<=lim) l=mid;else r=mid-1;
	}
	return pos[i][l];
}
inline void update(int l,int r,int val)
{
	Qr h={l,0},t={r+1,0};
	auto it=s.lower_bound(h),lim=it;
	for(;it!=s.end()&&*it<t;++it) ans[it->id]=max(ans[it->id],val-it->l+1);
	if(it!=lim)
	{
		--it;
		while(it!=lim) s.erase(it--);
		s.erase(it);
	}
}
inline void solve()
{
	n=read(),m=read();
	for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<=n;i++) v[i]=st[i][0]=read();
	for(int j=1;j<=lg[n];j++)
		for(int i=1;i+(1<<j)-1<=n;i++)
			st[i][j]=st[i][j-1]|st[i+(1<<(j-1))][j-1];
	sort(v+1,v+n+1);
	len=unique(v+1,v+n+1)-v-1;
	for(int i=1;i<=n;i++) fi[i]=0,pos[i].clear(),vec[i].clear(),w[i]=find(st[i][0]);
	for(int i=1;i<=n;i++)
	{
		int ar=i,now=st[i][0];
		while(ar)
		{
			int l=1,r=ar;
			while(l<r)
			{
				int mid=(l+r)>>1;
				if(query(mid,i)==now) r=mid;
				else l=mid+1;
			}
			vec[i].emplace_back((node){ar,0});
			ar=l-1;if(l!=1) now=query(ar,i);
		}		
		pos[w[i]].emplace_back(i);
	}
	for(int i=1;i<=n;i++)
	{
		pre[i]=fi[w[i]];
		for(int j=0;j<(int)vec[i].size();j++)
		{
			int val=query(vec[i][j].r,i),z=(val==st[vec[i][j].r][0]?w[vec[i][j].r]:find(val));
			if(v[z]==val) 
			{
				fi[z]=max(fi[z],vec[i][j].r);
				vec[i][j].fi=Get(z,vec[i][j].r);
			}
		}
	}
	for(int i=1;i<=n+1;i++) C[i]=0,q[i].clear();
	for(int i=1;i<=m;i++) 
	{
		int l,r;		
		l=read(),r=read();
		ans[i]=1;q[r].emplace_back((Qr){l,i});
	}	
	s.clear();
	for(int i=n;i>=1;i--)
	{
		for(auto x:q[i]) s.insert(x);
		for(int j=0;j<(int)vec[i].size();j++)
		{	
			int l=(j==(int)vec[i].size()-1?1:vec[i][j+1].r+1);
			if(l==i) continue;
			int val=query(vec[i][j].r,i);
			if(st[vec[i][j].r][0]==val&&pre[vec[i][j].r]>=l) update(l,pre[vec[i][j].r],i); 
			else if(st[vec[i][j].r][0]!=val&&vec[i][j].fi>=l) update(l,vec[i][j].fi,i);
		}		
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<(int)vec[i].size();j++)
		{	
			int l=(j==(int)vec[i].size()-1?1:vec[i][j+1].r+1);
			if(l==1||l==i) continue;
			int val=query(vec[i][j].r,i);
			if(st[vec[i][j].r][0]==val&&pre[vec[i][j].r]>=l) add(l-1,i-l+1);
			else if(st[vec[i][j].r][0]!=val&&vec[i][j].fi>=l) add(l-1,i-l+1);
		}
		for(auto x:q[i]) ans[x.id]=max(ans[x.id],query(x.l)); 
	}
	for(int i=1;i<=m;i++) out(ans[i]);
}
int main()
{
	T=read();id=read();
	while(T--) solve();
	return 0;
}
```
