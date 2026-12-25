LCT 做法。
# 思路：
首先可以把序列复制一遍转化为选一个区间的边能否有奇环。发现答案显然有单调性，可以用双指针维护每一个 $l$ 的最小的一个 $r$，且用这个区间的边有一个奇环。接下来考虑怎么动态加删边并判断奇环。直接判断奇环可以用扩展域并查集或带权并查集，但是发现删边顺序不是按栈删的，所以不能用并查集。可以用 LCT 来实现动态加删边，发现后加入的边一定更优，直接用 LCT 维护最大生成树，再维护联通性就行了。这里有一些小细节，发现用扩展域并查集点数为 $2n$ 且边也要开虚点，常数太大，所以用带权并查集的方法维护，记一个子树大小直接算就能得出路径长度。
# Code：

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
int n,m,q;
int u[1000005],v[1000005];
int p[1000005];
int vis[1000005];
namespace Nene
{
	int stk[1000005],top;
	struct spt
	{
		int ch[2],tag,f,siz;
		int val,mn;
		spt(){val=mn=1e9;}
	}t[1000005];
	inline int isroot(int p){return t[t[p].f].ch[0]!=p&&t[t[p].f].ch[1]!=p;}
	inline void update(int p)
	{
		t[p].mn=t[p].val;
		if(t[p].ch[0]) t[p].mn=min(t[p].mn,t[t[p].ch[0]].mn);
		if(t[p].ch[1]) t[p].mn=min(t[p].mn,t[t[p].ch[1]].mn);
		t[p].siz=t[t[p].ch[0]].siz+t[t[p].ch[1]].siz+1;
	}	
	inline void down(int p)
	{
		if(t[p].tag)
		{
			if(t[p].ch[0]) t[t[p].ch[0]].tag^=1;
			if(t[p].ch[1]) t[t[p].ch[1]].tag^=1;
			swap(t[p].ch[0],t[p].ch[1]);
			t[p].tag=0;
		}
	}
	inline void rotate(int p)
	{
		int f=t[p].f,ff=t[f].f;
		int k=t[f].ch[1]==p;
		if(!isroot(f)) t[ff].ch[t[ff].ch[1]==f]=p;t[p].f=ff;
		t[f].ch[k]=t[p].ch[k^1];t[t[p].ch[k^1]].f=f;
		t[p].ch[k^1]=f;t[f].f=p;
		update(f);update(p);
	}
	inline void splay(int p)
	{
		top=0;
		stk[++top]=p;
		for(int i=p;!isroot(i);i=t[i].f) stk[++top]=t[i].f;
		while(top) down(stk[top--]);
		while(!isroot(p))
		{
			int f=t[p].f,ff=t[f].f;
			if(!isroot(f)) (t[f].ch[1]==p)^(t[ff].ch[1]==f)?rotate(p):rotate(f);
			rotate(p);
		}
	}
	inline void access(int p){for(int last=0;p;last=p,p=t[p].f) splay(p),t[p].ch[1]=last,update(p);}
	inline int findroot(int p){access(p);splay(p);while(t[p].ch[0]) p=t[p].ch[0];return p;}
	inline void makeroot(int p){access(p);splay(p);t[p].tag^=1;}
	inline void split(int x,int y){makeroot(x);access(y);splay(y);}
	inline void link(int x,int y)
	{
		makeroot(x);
		t[x].f=y;
	}
	inline void cut(int x,int y)
	{
		split(x,y);
		if(t[y].ch[0]==x) t[y].ch[0]=t[x].f=0;	
	}
	inline int query(int x,int y)
	{
		split(x,y);
		return t[y].mn;
	}
	inline int dis(int x,int y)
	{
		split(x,y);
		return t[y].siz/2;
	}
	inline int check(int x,int y){return findroot(x)==findroot(y);}
	inline void merge(int e)
	{
		if(!check(u[e],v[e])) link(u[e],e+n),link(v[e],e+n);
		else
		{
			int p=query(u[e],v[e]);
			if(p<e)
			{
				cut(u[p],p+n);cut(p+n,v[p]);
				link(u[e],e+n);link(e+n,v[e]);
				vis[p]=1;
			}
		}
	}
}
using namespace Nene;
int main()
{
//	freopen("run2.in","r",stdin);
//	freopen("run.out","w",stdout);
	read(n,m,q);
	for(int i=1;i<=m;i++) t[i+n].mn=t[i+n].val=i;
	for(int i=1;i<=m;i++) read(u[i],v[i]),u[m+i]=u[i],v[m+i]=v[i];
	m<<=1;
	int cur=1;
	memset(p,0x3f,sizeof p);
	for(int i=1;i<=m/2+1;i++)
	{
		while(cur<=m)
		{
			if(check(u[cur],v[cur])&&(dis(u[cur],v[cur])&1)==0)
			{
				p[i]=cur;
				break;
			}
			merge(cur);
			++cur;
		}
		if(!vis[cur+n]) cut(u[i],i+n),cut(i+n,v[i]);
	}
	while(q--)
	{
		int tl,tr;
		read(tl,tr);
		int l=tr+1,r=m/2+tl-1;
		if(p[l]<=r) put("YES\n");
		else put("NO\n");
	}
	flush();
}
```
