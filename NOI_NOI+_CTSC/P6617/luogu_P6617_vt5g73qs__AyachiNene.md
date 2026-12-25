# 思路：
比较好想的一道题。考虑什么样的点对能尽可能让多的区间得到贡献，显然，对于每一个右端点，去找离他最近的左端点是最优的。两个数相加为 $w$ 这个条件就有很强的性质了，不难发现，每个数有且只有一种能与它搭配后和为 $w$ 的数，考虑维护这个关系。不妨先把这些数分类，把所有数分成 $\frac{w}{2}$ 类，每一类 $x$ 只维护 $x$ 和 $w-x$。如果把这些点都提出来，以一个点为右端点就相当于在提出来的区间上查前驱，且要支持插入删除，用个平衡树就好了。对于修改，只会改到这个数的后继直接改就行。查询用一个线段树，维护每个数为右端点时，最大的左端点，维护个最大值，和给的区间判下就行。
# Code:
不是很会用 set，手写的平衡树还可以跑最优解第一页，看个乐就行。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){char ch=getch();while(ch<'A'||ch>'Z')ch=getch();while(ch>='A'&&ch<='Z'){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
int n,m,w;
int a[114514<<3],b[114514<<3];
namespace Elaina
{
	int t[114514<<5];
	#define ls (root<<1)
	#define rs (root<<1|1)
	#define mid (l+r>>1)
	void insert(int x,int v,int l=1,int r=n,int root=1)
	{
		if(l==r)
		{
			t[root]=v;
			return;
		}
		if(x<=mid) insert(x,v,l,mid,ls);
		else insert(x,v,mid+1,r,rs);
		t[root]=max(t[ls],t[rs]);
	}
	int query(int x,int y,int l=1,int r=n,int root=1)
	{
		if(l>=x&&r<=y) return t[root];
		int res=0;
		if(x<=mid) res=max(res,query(x,y,l,mid,ls));
		if(y>mid) res=max(res,query(x,y,mid+1,r,rs));
		return res;
	}
	#undef ls 
	#undef rs
	#undef mid
}
namespace Chtholly
{
	struct node
	{
		int l,r,val,id,rnd;
	}t[114514<<3];
	int fw[114514<<3],top;
	inline void init(int p){for(int i=1;i<=p;i++) fw[++top]=i;}
	struct fhqt
	{
		int root;
		inline int New(int id,int x)
		{
			int cnt=fw[top--];
			t[cnt].val=x;
			t[cnt].id=id;
			t[cnt].rnd=rand();
			t[cnt].l=t[cnt].r=0;
			return cnt;
		}
		void split(int p,int v,int &x,int &y)
		{
			if(!p) x=y=0;
			else
			{
				if(t[p].id<=v) x=p,split(t[p].r,v,t[p].r,y);
				else y=p,split(t[p].l,v,x,t[p].l);
			}
		}
		int merge(int x,int y)
		{
			if(!x||!y) return x|y;
			if(t[x].rnd<t[y].rnd) 
			{
				t[x].r=merge(t[x].r,y);
				return x;
			}
			else
			{
				t[y].l=merge(x,t[y].l);
				return y;
			}
		}
		inline void insert(int id,int x)
		{
			int a,b;
			split(root,id,a,b);
			root=merge(a,merge(New(id,x),b));
		}
		inline void del(int id)
		{
			int a,b,c;
			split(root,id,b,c);
			split(b,id-1,a,b);
			fw[++top]=b;
			root=merge(a,c);
		}
		inline node pre(int id)
		{
			int a,b;
			split(root,id-1,a,b);
			int p=a;
			while(t[p].r) p=t[p].r;
			node res=t[p];
			if(!a) res.val=1919810;
			root=merge(a,b);
			return res;
		}
		inline node nxt(int id)
		{
			int a,b;
			split(root,id,a,b);
			int p=b;
			while(t[p].l) p=t[p].l;
			node res=t[p];
			if(!b) res.val=1919810;
			root=merge(a,b);
			return res;
		}
	}ft[114514<<3];
}
#define seg Elaina
#define fhq Chtholly
inline void update(int x)
{
	if(!x) return;
	fhq::node p=fhq::ft[b[x]].pre(x);
	if(p.val+a[x]==w) seg::insert(x,p.id);
	else seg::insert(x,0);
}
int main()
{
	read(n,m,w);
	fhq::init(n);
	for(int i=1;i<=n;i++)
	{
		read(a[i]);
		if(a[i]<=w/2) fhq::ft[a[i]].insert(i,a[i]),b[i]=a[i];
		else fhq::ft[w-a[i]].insert(i,a[i]),b[i]=w-a[i];
		update(i);
	}
	int lastans=0;
	while(m--)
	{
		int op,x,y;
		read(op,x,y);
		if(op==1)
		{
			fhq::node nx=fhq::ft[b[x]].nxt(x);
			fhq::ft[b[x]].del(x);
			update(nx.id);
			a[x]=y,b[x]=(a[x]<=w/2?a[x]:w-a[x]);
			fhq::ft[b[x]].insert(x,a[x]);
			nx=fhq::ft[b[x]].nxt(x);
			update(x);update(nx.id);
		}
		else
		{
			x^=lastans,y^=lastans;
			if(seg::query(x,y)>=x) ++lastans,put("Yes\n");
			else put("No\n");
		}
	}
	flush();
}
```
