# 思路：
首先容易发现判断两个数是否互质，可以直接看两个数有没有相同的质因子。质因子有很好的性质，一个数的质因子个数显然是 $\log V$ 量级的，其中 $V$ 为值域。有了这个就很好做了，可以按质因子分类，如果同时选同一类的数就可以满足不互质。然后可以套路的维护，同一类数中，考虑怎么去选一些数对更有可能造成贡献，显然是一个数和它的前驱或者后继是最有的。然后就很好维护了，每一类数开一个 set 插入或删除时就改前驱和后继就行了，再用个线段树加 set 或者平衡树去维护每个数的最大前驱和最小的后继就做完了。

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
int n,q;
namespace Nene
{
	struct segt
	{
		int pre,nxt;
		segt(){pre=0,nxt=1e9;}
		inline segt operator+(const segt &a)const
		{
			segt res;
			res.nxt=min(nxt,a.nxt);res.pre=max(pre,a.pre);
			return res;
		}
	}t[1000005<<2];
	set<int>sp[1000005],sn[1000005];
	#define ls (root<<1)
	#define rs (root<<1|1)
	#define mid (l+r>>1)
	void insert(int x,int v,int op,int root=1,int l=1,int r=n)
	{
		if(l==r)
		{
			if(op==1) sp[x].insert(-v);
			else if(op==2) sn[x].insert(v);
			else if(op==3) sp[x].erase(-v);
			else if(op==4) sn[x].erase(v);
			else sn[x].clear(),sp[x].clear();
			if(sp[x].size()) t[root].pre=-*sp[x].begin();
			else t[root].pre=0;
			if(sn[x].size()) t[root].nxt=*sn[x].begin();
			else t[root].nxt=1e9;
			return; 
		}
		if(x<=mid) insert(x,v,op,ls,l,mid);
		else insert(x,v,op,rs,mid+1,r);
		t[root]=t[ls]+t[rs];
	}
	segt query(int x,int y,int root=1,int l=1,int r=n)
	{
		if(l>=x&&r<=y) return t[root];
		if(y<=mid) return query(x,y,ls,l,mid);
		if(x>mid) return query(x,y,rs,mid+1,r);
		return query(x,y,ls,l,mid)+query(x,y,rs,mid+1,r); 
	}
}
using namespace Nene;
int prim[1000005],vis[1000005],cnt;
void euler()
{
	for(int i=2;i<=n;i++)
	{
		if(!vis[i]) prim[++cnt]=i;
		for(int j=1;j<=cnt&&prim[j]*i<=n;j++)
		{
			vis[prim[j]*i]=1;
			if(i%prim[j]==0) break;
		}
	}
}
set<int>s[1000005];
int fac[1000005][21],cfac[1000005];
int main()
{
	read(n,q);
	euler();
	for(int i=1;i<=cnt;i++)
		for(int j=prim[i];j<=n;j+=prim[i])
			fac[j][++cfac[j]]=prim[i];
	memset(vis,0,sizeof vis);
	for(int i=1;i<=n;i++) s[i].insert(0),s[i].insert(1000000000);
	while(q--)
	{
		char op=getch();
		while(op!='S'&&op!='C') op=getch();
		if(op=='S')
		{
			int x;read(x);
			if(!vis[x])
			{
				for(int i=1;i<=cfac[x];i++)
				{
					int p=fac[x][i];
					set<int>::iterator nxt=s[p].lower_bound(x);
					set<int>::iterator pre=nxt;--pre;
					if(*nxt!=1e9&&*pre) insert(*nxt,*pre,3),insert(*pre,*nxt,4);
					if(*nxt!=1e9) insert(*nxt,x,1);
					if(*pre) insert(*pre,x,2);
					s[p].insert(x);
				}
				vis[x]=1;
			}
			else
			{
				for(int i=1;i<=cfac[x];i++)
				{
					int p=fac[x][i];s[p].erase(x);
					set<int>::iterator nxt=s[p].lower_bound(x);
					set<int>::iterator pre=nxt;--pre;
					if(*nxt!=1e9) insert(*nxt,x,3);
					if(*pre) insert(*pre,x,4);
					if(*nxt!=1e9&&*pre) insert(*nxt,*pre,1),insert(*pre,*nxt,2);
				}
				insert(x,0,5);
				vis[x]=0;
			}
		}
		else
		{
			int l,r;read(l,r);
			segt res=query(l,r);
			if(res.nxt<=r||res.pre>=l) puts("DA");
			else puts("NE");
		}
	}
	flush();
	return 0;
}
```
