# 思路：
先考虑如何处理同种颜色的最小值。容易想到维护每一个位置能产生贡献的区间，可以用单调栈对于每一种颜色维护出单调区间，对于每个点 $i$ 求出 $L_i$ 和 $R_i$ 表示 $i$ 左边和右边同种颜色中比它小的第一个位置。那么对于一个查询区间 $l,r$ 能对它产生贡献的区间显然满足 $L_i+1\leq l\leq i$ 且 $i\leq r\leq R_i-1$。把这个限制在二维平面上表示出来就是一个矩阵取 $\max$ 和单点查。直接扫描线即可，用线段树维护。由于要撤销所以要在线段树上每个点开一个堆，再标记永久化一下。时间复杂度 $O(n\log^2 n+q\log n)$。
# Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){x="";char ch=getch();while(!(ch>='a'&&ch<='z')&&!(ch>='A'&&ch<='Z'))ch=getch();while((ch>='a'&&ch<='z')||(ch>='A'&&ch<='Z')){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);putch(' ');write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
int n,m;
int c[200005],a[200005];
namespace Shiki
{
	multiset<int>t[200005<<2];
	#define ls (root<<1)
	#define rs (root<<1|1)
	#define mid (l+r>>1)
	void insert(int x,int y,int v,int root=1,int l=1,int r=n)
	{
		if(l>=x&&r<=y)
		{
			if(v>0) t[root].insert(v);
			else t[root].erase(t[root].find(-v));
			return;
		}
		if(x<=mid) insert(x,y,v,ls,l,mid);
		if(y>mid) insert(x,y,v,rs,mid+1,r);
	}
	int query(int x,int root=1,int l=1,int r=n,int tag=0)
	{
		if(t[root].size()) tag=max(tag,*(--t[root].end()));
		if(l==r) return tag;
		if(x<=mid) return query(x,ls,l,mid,tag);
		return query(x,rs,mid+1,r,tag);
	}
}using namespace Shiki;
struct node{int l,r,v;};
vector<node>v[200005];
vector<int>p[200005];
vector<pair<int,int> >q[200005];
int stk[200005],top;
int L[200005],R[200005];
int ans[1000005];
int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m);
	for(int i=1;i<=n;i++) read(c[i]),p[c[i]].push_back(i);
	for(int i=1;i<=n;i++) read(a[i]);
	for(int i=1;i<=n;i++)
	{
		stk[top=0]=0;
		for(int j:p[i])
		{
			while(top&&a[stk[top]]>=a[j]) --top;
			L[j]=stk[top]+1;
			stk[++top]=j;
		}
		stk[top=0]=n+1;
		reverse(p[i].begin(),p[i].end());
		for(int j:p[i])
		{
			while(top&&a[stk[top]]>=a[j]) --top;
			R[j]=stk[top]-1;
			stk[++top]=j;
		}
	}
	for(int i=1;i<=n;i++)
	{
//		cout<<L[i]<<" "<<R[i]<<endl;
		v[i].push_back((node){L[i],i,a[i]});
		v[R[i]+1].push_back((node){L[i],i,-a[i]});
	}
	for(int i=1;i<=m;i++)
	{
		int l,r;read(l,r);
		q[r].push_back({l,i});
	}
	for(int i=1;i<=n;i++)
	{
		for(node j:v[i]) insert(j.l,j.r,j.v);
		for(pair<int,int>j:q[i]) ans[j.second]=query(j.first);
	}
	for(int i=1;i<=m;i++) write(ans[i]),putch('\n');
	flush();
	return 0;
}
```
