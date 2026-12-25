平衡树合并做法。[前置知识](https://www.luogu.com.cn/article/p4ejw9j6)。
# 思路：
关于差分部分其他题解已经讲得很清楚了，这里就主要讲一下维护部分。首先离散化一下，只有 $n$ 个初始的钱数是有意义的，容易想到用一个扫描线维护到每一个位置钱数为 $x$ 的愉悦值，发现就是两个操作：

1. $r_i=-1$，把当前钱数大于 $l_i$ 的位置钱数减去 $l_i$，并把愉悦值加上 $v_i$。
2. $r_i\ne-1$，把当前钱数在 $l_i$ 到 $r_i$ 的位置愉悦值加上 $v_i$。

总结一下就是把一段值域上的数平移，区间加，感觉是很可以用平衡树做的。按钱数建出平衡树，把愉悦值作为权值，区间加不必多说，打标记就行，考虑怎么做到值域平移。有一个明显的想法就是把一段区间提出来，把这一段区间每个点的键值减去 $l_i$。这个操作看着是无法实现的，但用上平衡树合并就可以实现。这个操作看着不行的主要原因是因为改了键值后平衡树的内部结构会变，但注意到是把提出区间的一整棵树的键值都减去一个相同数，所以内部结构不会变，可以直接打上标记，结合平衡树合并，在合并过程中就改完了。还有就是一些细节问题，因为是按当前的钱数维护的，查询时要查最初值，所以最开时插入时记下在哪个点，查询时直接插就行。还有一个关于平衡树合并的细节，**就是键值不能相同**，不然势能是假的，具体的，可以用个二元组把编号也记进去。

# Code：

```cpp
#include<bits/stdc++.h>
#define ll long long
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
namespace Nene
{
	struct fhqt
	{
		int l,r,f,rnd;
		ll key,tagk,val,tagv;
	}t[1000005];
	int root,cnt;
	inline int New(ll k){t[++cnt]=(fhqt){0,0,0,rand(),k,0,0,0};return cnt;}
	inline void pushk(int p,ll v){t[p].tagk+=v;t[p].key+=v;}
	inline void pushv(int p,ll v){t[p].tagv+=v;t[p].val+=v;}
	inline void update(int p)
	{
		if(t[p].l) t[t[p].l].f=p;
		if(t[p].r) t[t[p].r].f=p;
	}
	inline void down(int p)
	{
		if(t[p].tagk)
		{
			if(t[p].l) pushk(t[p].l,t[p].tagk);
			if(t[p].r) pushk(t[p].r,t[p].tagk);
			t[p].tagk=0;
		}
		if(t[p].tagv)
		{
			if(t[p].l) pushv(t[p].l,t[p].tagv);
			if(t[p].r) pushv(t[p].r,t[p].tagv);
			t[p].tagv=0;
		}
	}
	int merge(int x,int y)
	{
		if(!x||!y) return x|y;
		down(x),down(y);
		if(t[x].rnd<t[y].rnd) return t[x].r=merge(t[x].r,y),update(x),x;
		return t[y].l=merge(x,t[y].l),update(y),y;
	}
	void split(int p,pair<ll,ll>v,int &x,int &y)
	{
		if(!p) return x=y=0,void();
		down(p);
		if((pair<ll,ll>){t[p].key,p}<=v) x=p,split(t[p].r,v,t[p].r,y);
		else y=p,split(t[p].l,v,x,t[p].l);
		update(p);
	}
	int merget(int x,int y)
	{
		if(!x||!y) return x|y;
		down(x),down(y);
		if(t[x].rnd>t[y].rnd) swap(x,y);
		int a,b;
		split(y,{t[x].key,x},a,b);
		t[x].l=merget(t[x].l,a);t[x].r=merget(t[x].r,b);
		update(x);return x;
	}
	int pos[1000005],stk[1000005],top;
	inline ll query(int p)
	{
		p=pos[p];
		for(int i=p;i;i=t[i].f) stk[++top]=i;
		while(top) down(stk[top--]);
		return t[p].val;
	}
	inline void insert(ll k,ll i)
	{
		int a,b;split(root,{k,cnt+1},a,b);
		pos[i]=cnt+1;
		root=merge(a,merge(New(k),b));
	}
}using namespace Nene;
struct que{int op,id;};
vector<que>q[1000005];
ll sum[1000005];
int l[1000005],r[1000005],v[1000005];
ll ans[1000005];
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m);
	for(int i=1;i<=n;i++) read(l[i],r[i],v[i]),sum[i]=sum[i-1]+(r[i]==-1?1:0)*l[i];
	for(int i=1;i<=m;i++)
	{
		ll l,r,x;read(l,r,x);
		x+=sum[l-1];insert(x,i);
		q[l-1].push_back((que){-1,i});q[r].push_back((que){1,i});
	}
	for(int i=1;i<=n;i++)
	{
		if(r[i]==-1)
		{
			int a,b;split(root,{l[i],n+1},a,b);
			pushv(b,v[i]);pushk(b,-l[i]);
			root=merget(a,b);
		}
		else if(l[i]<=r[i])
		{
			int a,b,c;split(root,{r[i],n+1},b,c);split(b,{l[i]-1,n+1},a,b);
			pushv(b,v[i]);
			root=merge(a,merge(b,c));
		}
		for(int j=0;j<q[i].size();j++) ans[q[i][j].id]+=q[i][j].op*query(q[i][j].id);
	}
	for(int i=1;i<=m;i++) write(ans[i]),putch('\n');
	flush();
	return 0;
}
```
