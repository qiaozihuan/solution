插入-标记-删除做法。
# 思路：
这个做法是之前听 lxl 讲的，做这种题直接秒杀。算法流程很简单，类似扫描线，先离线，在每个询问的端点打上标记，扫到左端点时把这个询问插进数据结构，在右端点查询答案并删掉。在往后扫时对数据结构中的询问进行修改。在这道题中直接套就行了。其他部分很简单，直接讲下数据结构的维护。题目的要求就是把人的钱按值域分成三段，对前缀加 $1$，后缀减 $1$。容易想到用平衡树，直接按 $a_i$ 分裂出来打标记就行了。注意到有交集的值域只有 $1$，不用写平衡树合并。时间复杂度 $O(n\log n)$。
# Code：
从另一道题搞的代码，写了平衡树合并，实际上并不需要。


```cpp
#include<bits/stdc++.h>
#define int long long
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
int n,m;
int w[500005];
#define fi first
#define sc second
vector<pair<int,int> >q[500005];
namespace Nene
{
	struct fhqt
	{
		int l,r,f,rnd;
		pair<int,int> key;
		int tag;
	}t[500005];
	int rt,cnt;
	int pos[500005];
	inline int New(int v){++cnt;t[cnt]=(fhqt){0,0,0,rand(),{v,cnt},0};return cnt;}
	inline void update(int p)
	{
		if(t[p].l) t[t[p].l].f=p;
		if(t[p].r) t[t[p].r].f=p;
	}
	inline void pushr(int p,int v){if(!p)return;t[p].key.fi+=v;t[p].tag+=v;}
	inline void down(int p)
	{
		if(!t[p].tag) return;
		if(t[p].l) pushr(t[p].l,t[p].tag);
		if(t[p].r) pushr(t[p].r,t[p].tag);
		t[p].tag=0;
	}
	void split(int p,pair<int,int>k,int &x,int &y)
	{
		if(!p) return x=y=0,void();
		down(p);
		if(t[p].key<=k) x=p,split(t[p].r,k,t[p].r,y);
		else y=p,split(t[p].l,k,x,t[p].l);
		update(p);
	}
	int merget(int x,int y)
	{
		if(!x||!y) return x|y;
		down(x),down(y);
		if(t[x].rnd>t[y].rnd) swap(x,y);
		int a,b;
		split(y,t[x].key,a,b);
		t[x].l=merget(t[x].l,a);t[x].r=merget(t[x].r,b);
		update(x);return x;
	}
	int stk[500005],top;
	inline int query(int p)
	{
		top=0;
		stk[++top]=p;
		for(int i=p;t[i].f;i=t[i].f) stk[++top]=t[i].f;
		while(top) down(stk[top--]);
		return t[p].key.fi;
	}
}using namespace Nene;
int ans[500005];
signed main()
{
//	freopen("1.in","r",stdin);
//	freopen("1.out","w",stdout);
	read(n,m);
	for(int i=1;i<=n;i++) read(w[i]);
	for(int i=1;i<=m;i++)
	{
		int ql,qr,x;read(ql,qr,x);
		q[ql].push_back({i,x});q[qr].push_back({-i,x});
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<q[i].size();j++)
		{
			if(q[i][j].fi<0) continue;
			pos[q[i][j].fi]=New(q[i][j].sc);
			int a,b;split(rt,{q[i][j].sc,q[i][j].fi},a,b);
			rt=merget(a,merget(cnt,b));
			t[rt].f=0;
		}
		int a,b,c;split(rt,{w[i],1e9},b,c);
		split(b,{w[i]-1,1e9},a,b);
		pushr(a,1);pushr(c,-1);
		rt=merget(a,merget(b,c));
		t[rt].f=0;
		for(int j=0;j<q[i].size();j++)
		{
			if(q[i][j].fi>0) continue;
			ans[-q[i][j].fi]=query(pos[-q[i][j].fi]);
		}
	}
	for(int i=1;i<=m;i++) write(ans[i]),putch('\n');
	flush();
	return 0;
}
```
