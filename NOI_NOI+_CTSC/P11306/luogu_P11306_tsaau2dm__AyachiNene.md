# 思路：
首先众所周知的一件事是，bst 的中序遍历是单调不降的。画个图观察一下，还可已发现一件事，一个点的子树的中序遍历是一个连续的区间。观察到这两个性质就很好做了，维护一下 $a_i>a_{i+1}$ 的位置就可以快速判断一个子树是不是 bst。对于修改，考虑维护增量。一次修改显然只和它的祖先有关，并且发现是有单调性的，直接用倍增去找分界点就行了。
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
using IO::read;using IO::write;using IO::putch;
int n,m;
int ch[200005][2];
int a[200005],b[200005];
namespace Nene
{
	int t[200005];
	inline int lowbit(int x){return x&-x;}
	inline void add(int x,int v){for(;x<=n;x+=lowbit(x))t[x]+=v;}
	inline int Query(int x){int res=0;for(;x;x-=lowbit(x))res+=t[x];return res;}
	inline int query(int x,int y){return Query(y)-Query(x);}
}using namespace Nene;
int f[200005][20];
int L[200005],R[200005],dfn[200005],cnt;
void dfs(int u,int fa)
{
	f[u][0]=fa;
	for(int i=1;i<20;i++) f[u][i]=f[f[u][i-1]][i-1];
	L[u]=cnt+1;
	if(ch[u][0]) dfs(ch[u][0],u);
	dfn[u]=++cnt;
	if(ch[u][1]) dfs(ch[u][1],u);
	R[u]=cnt;
}
inline int solve(int u)
{
	if(query(L[u],R[u])) return 0;
	int res=0;
	for(int i=19;~i;i--) if(f[u][i]&&query(L[f[u][i]],R[f[u][i]])==0) res+=(1<<i),u=f[u][i];
	return res+1;
}
int ans;
int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m);
	for(int i=1;i<=n;i++) read(ch[i][0],ch[i][1]);
	for(int i=1;i<=n;i++) read(b[i]);
	dfs(1,0);
	for(int i=1;i<=n;i++) a[dfn[i]]=b[i];
	for(int i=2;i<=n;i++) if(a[i]<a[i-1]) add(i,1);
	for(int i=1;i<=n;i++) if(query(L[i],R[i])==0) ++ans;
	a[n+1]=1e9;
	while(m--)
	{
		int u,x;read(u,x);
		ans-=solve(u);
		if(a[dfn[u]-1]>a[dfn[u]]) add(dfn[u],-1);
		if(a[dfn[u]+1]<a[dfn[u]]) add(dfn[u]+1,-1);
		a[dfn[u]]=x;
		if(a[dfn[u]-1]>a[dfn[u]]) add(dfn[u],1);
		if(a[dfn[u]+1]<a[dfn[u]]) add(dfn[u]+1,1);
		ans+=solve(u);
		write(ans),putch('\n');
	}
	IO::flush();
	return 0;
}
```
