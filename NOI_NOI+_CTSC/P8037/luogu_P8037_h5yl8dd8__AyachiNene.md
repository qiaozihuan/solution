# 思路：
首先钦定左端点为最小值，右端点为最大值，另一种情况反转再跑一遍就行了。看到没有修改，感觉就很像扫描线，考虑右端点向右移的变化。首先右端点要合法，一定是最大值，容易想到用单调栈维护，设上一个严格大于它的位置为 $l$，加入的点为 $r$，$(l,r]$ 都是可以更新的。再考虑以 $(l,r]$ 的点作为左端点，如果一个点后面加入了比它权值小的点，这个点就不能被更新了，也可以用一个单调栈维护，设上一个小于等于 $a_r$ 的点为 $x$，那么 $(x,r]$ 中的所有点以后都不能再更新。考虑维护答案，容易想到用线段树，一个区间记录最小且可以更新的左端点和最大长度，每次加入一个点就去做一个区间覆盖，更新每一个小区间能取到的最大长度。过程中有的点会变成不能更新，如果这个东西也打标记做区间覆盖，那么标记下传难以实现，发现每个点只会被改一次，打一个类似势能的东西，单点改就好了。实现部分有点抽象，建议看下代码。
# Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){char ch=getch();while(ch<'a'||ch>'z')ch=getch();while(ch>='a'&&ch<='z'){x+=ch;ch=getch();}}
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
struct node
{
	int l,r,id;
	bool operator<(const node &a)const{return r<a.r;}
}q[1000005];
int n,m;
int a[1000005];
namespace Nene
{
	struct segt
	{
		int l,r,val;
		int tag;
		int flag;
	}t[1000005<<2];
	#define ls (root<<1)
	#define rs (root<<1|1)
	#define mid (l+r>>1)
	inline void pushr(int x,int y)
	{
		t[x].r=max(t[x].r,y);
		t[x].tag=max(t[x].tag,y);
		t[x].val=max(t[x].val,t[x].r-t[x].l+1);
	}
	inline void down(int root){if(t[root].tag) pushr(ls,t[root].tag),pushr(rs,t[root].tag),t[root].tag=0;}
	inline void update(int root)
	{
		t[root].l=min(t[ls].l,t[rs].l);
		t[root].val=max({t[root].val,t[ls].val,t[rs].val});
		t[root].flag=t[ls].flag&t[rs].flag;
	}
	void init(int root=1,int l=1,int r=n)
	{
		t[root].l=l;
		t[root].r=t[root].tag=t[root].val=t[root].flag=0;
		if(l==r) return;
		init(ls,l,mid);init(rs,mid+1,r);
		update(root);
	}
	void cov(int x,int y,int v,int root=1,int l=1,int r=n)
	{
		if(l>=x&&r<=y)
		{
			pushr(root,v);
			return;
		}
		down(root);
		if(x<=mid) cov(x,y,v,ls,l,mid);
		if(y>mid) cov(x,y,v,rs,mid+1,r);
		update(root);
	}
	void del(int x,int y,int root=1,int l=1,int r=n)
	{
		if(t[root].flag==1) return;
		if(l==r)
		{
			t[root].l=1e9,t[root].flag=1;
			return;
		}
		down(root);
		if(x<=mid) del(x,y,ls,l,mid);
		if(y>mid) del(x,y,rs,mid+1,r);
		update(root);
	}
	int query(int x,int y,int root=1,int l=1,int r=n)
	{
		if(l>=x&&r<=y) return t[root].val;
		down(root);
		int res=0;
		if(x<=mid) res=max(res,query(x,y,ls,l,mid));
		if(y>mid) res=max(res,query(x,y,rs,mid+1,r));
		return res;
	}
}
using namespace Nene;
int ans[1000005];
int stkl[1000005],topl,stkh[1000005],toph;
inline void work()
{
	memset(stkl,0,sizeof stkl);memset(stkh,0,sizeof stkh);topl=toph=0;
	init();
	sort(q+1,q+m+1);
	int cur=1;
	for(int i=1;i<=n;i++)
	{
		while(topl&&a[stkl[topl]]<=a[i]) --topl;
		while(toph&&a[stkh[toph]]>a[i]) --toph;
		if(stkh[toph]+1<=i-1) del(stkh[toph]+1,i-1);
		cov(stkl[topl]+1,i,i);
		stkl[++topl]=i;stkh[++toph]=i;
		while(cur<=m&&q[cur].r==i)
		{
			ans[q[cur].id]=max(ans[q[cur].id],query(q[cur].l,q[cur].r));
			++cur;
		}
	}
}
int main()
{
//	freopen("eat5.in","r",stdin);
//	freopen("eat.out","w",stdout);
	read(n);
	for(int i=1;i<=n;i++) read(a[i]);
	read(m);
	for(int i=1;i<=m;i++) read(q[i].l,q[i].r),q[i].id=i;
	work();
	reverse(a+1,a+n+1);
	for(int i=1;i<=m;i++)
	{
		int l=n-q[i].r+1,r=n-q[i].l+1;
		q[i].l=l,q[i].r=r;
	}
	work();
	for(int i=1;i<=m;i++) write(ans[i]),putch('\n');
	flush();
}
```
