~~赛时唐完了写线段树分治。~~
# 思路：
首先容易发现一个性质，选的区间个数不超过二。考虑一下证明：

- 只选一个。

- 选两个没有交的区间。

- 如果所有区间的交集非空，交集一定是 $l$ 最大的和 $r$ 最小的两个区间的交。

如果维护增量直接做难以撤销，用线段树分治做到 $n\log^2n$ 难以通过，根据上面的证明过程，考虑分开维护几种情况。

那么先考虑维护全都有交的。首先判断是否有交，可以判 $r$ 最小的和 $l$ 最大的两个区间。在一个区间的 $l$ 和 $r$ 分别插入一个 $r$ 和 $l$ 可以方便的表示一个区间，用堆维护，找到包含交的最小长度即可，还发现这样顺便把选一个的情况做了。

然后考虑如何维护没有交的。根据上面提到的记区间的方法，想到用线段树，维护最小的 $r$ 和最大的 $l$，合并的时候用右边的最小的 $r$ 减去左边最大的 $l$ 更新答案即可。加区间就是单点修改，很好支持删除。复杂度 $O(n\log n)$。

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
int n;
struct Nene
{
	priority_queue<int>q,p;
	inline void insert(int x){q.push(x);}
	inline void del(int x){p.push(x);}
	inline int query()
	{
		while(p.size()&&q.top()==p.top()) q.pop(),p.pop();
		return q.top();
	}
}mx[1000005],mn[1000005];
namespace Elaina
{
	
	struct segt
	{
		int mx,mn,val;
		segt(){mx=-1e9,mn=1e9,val=1e9;}
	}t[1000005<<2];
	#define ls (root<<1)
	#define rs (root<<1|1)
	#define mid (l+r>>1)
	void update(int x,int op,int root=1,int l=1,int r=1e6)
	{
		if(l==r)
		{
			if(!op) t[root].mn=-mn[l].query();
			else t[root].mx=mx[l].query();
			//cout<<t[root].val<<" "<<t[root].mn<<" "<<t[root].mx<<endl;
			return;
		}
		if(x<=mid) update(x,op,ls,l,mid);
		else update(x,op,rs,mid+1,r);
		t[root].mx=max(t[ls].mx,t[rs].mx);t[root].mn=min(t[ls].mn,t[rs].mn);
		t[root].val=min({t[ls].val,t[rs].val,t[rs].mn-t[ls].mx+1});
	}
}using namespace Elaina;
int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n);
	for(int i=0;i<=1e6;i++) mx[i].insert(-1e9),mn[i].insert(-1e9);
	while(n--)
	{
		char op=getch();
		while(op!='A'&&op!='R') op=getch();
		int l,r;read(l,r);--r;
		if(op=='A')
		{
			mx[0].insert(l);mn[0].insert(-r);
			mx[r].insert(l);mn[l].insert(-r);
			update(l,0);update(r,1);
			if(-mn[0].query()>=mx[0].query()) write(-mn[mx[0].query()].query()-mx[-mn[0].query()].query()+1); 
			else write(t[1].val);
		}
		else
		{
			mx[0].del(l);mn[0].del(-r);
			mx[r].del(l);mn[l].del(-r);
			update(l,0);update(r,1);
			if(-mn[0].query()>=mx[0].query()) write(-mn[mx[0].query()].query()-mx[-mn[0].query()].query()+1); 
			else write(t[1].val);
		}
		putch('\n');
	}
	flush();
	return 0;
}
/*
3
A 1 5
A 2 7
A 6 8
*/
```
