Fhq Treap 合并做法。
# 思路：
看到是复合函数，想到用插入-标记-合并做法。但这道题强制在线，且给的值域很小，所以想到用分块去做。具体的，设 $f_{i,x}$ 表示 $x$ 从第 $i$ 个块开头开始跳，跳到结尾会变成什么。可以用平衡树合并去做，开始先把所有数全部插进去，扫描线时，每次把平衡树按 $a_i$ 分开，大的部分直接减去，小的部分减去之后还要取负，这样单调性变了，要打个翻转标记返回来，即区间平移，区间翻转。注意到合并时区间有交，要写平衡树合并。总的复杂度 $n\log^2n+n\sqrt n$。这里有一些细节，每一个块预处理时如果重新建树，会多一个 $\log$，一个想法是想线段树这样区间树：
```cpp
int bld(int l,int r)
	{
		if(l>r) return 0;
		int mid=l+r>>1;
		int now=++cnt;
		t[now].l=t[now].r=0;
		t[now].rnd=rand();
		t[now].key=t[now].mn=t[now].mx=mid;
		t[now].tagk=t[now].tagr=0;
		pos[mid]=cnt;
		t[now].l=bld(l,mid-1);t[now].r=bld(mid+1,r);
		update(now);return now;
	}
```
但是这样是错的，因为随机赋的优先级可能不满足堆性质。所以要预处理出来，每次赋值。常数很大，块长开到 $3000$ 左右最快。
# Code：

```cpp
#include<bits/stdc++.h>
#pragma GCC target("avx")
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
int w[100005];
#define fi first
#define sc second
#define pii pair<int,int>
namespace Nene
{
	struct fhqt
	{
		int l,r,rnd;
		pii key;
		int tagk,tagr;
	}t[100005],T[100005];
	int cnt,rt;
	int tmp;
	int pos[100005];
	inline void pushr(int p)
	{
		if(!p)return;
		if(t[p].tagk)t[p].tagk=-t[p].tagk;t[p].key.fi=-t[p].key.fi;
		t[p].tagr^=1;swap(t[p].l,t[p].r);
	}
	inline void pushk(int p,int v){if(!p)return;t[p].tagk+=v;t[p].key.fi+=v;}
	inline void down(int p)
	{
		if(t[p].tagr) pushr(t[p].l),pushr(t[p].r),t[p].tagr=0;
		if(t[p].tagk) pushk(t[p].l,t[p].tagk),pushk(t[p].r,t[p].tagk),t[p].tagk=0;
	}
	int bld(int l,int r)
	{
		if(l>r) return 0;
		int mid=l+r>>1;
		int now=++cnt;
		t[now].l=t[now].r=0;
		if(!t[now].rnd) t[now].rnd=rand();
		t[now].key={mid,cnt};
		t[now].tagk=t[now].tagr=0;
		pos[mid]=cnt;
		t[now].l=bld(l,mid-1);t[now].r=bld(mid+1,r);
		return now;
	}
	void split(int p,pii v,int &x,int &y)
	{
		if(!p) return x=y=0,void();
		down(p);
		if(t[p].key<=v) x=p,split(t[p].r,v,t[p].r,y);
		else y=p,split(t[p].l,v,x,t[p].l);
	}
	int merge(int x,int y)
	{
		if(!x||!y) return x|y;
		down(x);down(y);
		if(t[x].rnd>t[y].rnd) swap(x,y);
		int a,b;split(y,t[x].key,a,b);
		t[x].l=merge(t[x].l,a);t[x].r=merge(t[x].r,b);
		return x;
	}
	void dfs(int p)
	{
		if(!p) return;
		down(p);
		dfs(t[p].l);dfs(t[p].r);
	}
}using namespace Nene;
int f[35][100005];
int bl[405],br[405],belong[100005],siz,bcnt;
int main()
{
	read(n,m);
	for(int i=1;i<=n;i++) read(w[i]);
//	siz=sqrt(n);
	tmp=0;
	int tmp=0;
	for(int i=0;i<=1e5;i++)
	{
		++cnt;
		t[cnt].rnd=rand();
		t[cnt].key.fi=i;t[cnt].key.sc=cnt; 
		pos[i]=cnt;
		tmp=merge(tmp,cnt);
	}
	for(int i=1;i<=cnt;i++) T[i]=t[i];
	siz=3300;
	bcnt=ceil(1.0*n/siz);
	for(int i=1;i<=bcnt;i++)
	{
		bl[i]=(i-1)*siz+1,br[i]=min(i*siz,n);
		for(int j=bl[i];j<=br[i];j++) belong[j]=i;
		rt=tmp;
		for(int j=1;j<=cnt;j++) t[j]=T[j];
		for(int j=bl[i];j<=br[i];j++)
		{
			int a,b;
			split(rt,{w[j],n+1},a,b);
			pushr(a);pushk(a,w[j]);
			pushk(b,-w[j]);
			rt=merge(a,b);
		}
		dfs(rt);
		for(int j=0;j<=1e5;j++) f[i][j]=t[pos[j]].key.fi;
	}
	int ans=0;
	while(m--)
	{
		int l,r,v;read(l,r,v);
		l^=ans,r^=ans,v^=ans;
		if(belong[l]==belong[r])
		{
			for(int i=l;i<=r;i++) v=abs(v-w[i]);
			write(ans=v),putch('\n');
			continue;
		}
		for(int i=l;i<=br[belong[l]];i++) v=abs(v-w[i]);
		for(int i=belong[l]+1;i<belong[r];i++) v=f[i][v];
		for(int i=bl[belong[r]];i<=r;i++) v=abs(v-w[i]);
		write(ans=v),putch('\n');
	}
	flush();
	return 0;
}
```
