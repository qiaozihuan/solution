一看到这个题感觉非常不可做，但是一看数据范围 $m\le n+20$，这说明至多有二十个点有**多于一条**出边。这启发我们进行暴搜。

我们对于每一个出度为一的点记一个后继 $nxt$，随后暴力枚举每一个出度大于一的点的后继并判断是否合法，实现细节不多。不过需注意若是存在出度为零的点需直接判无解，否则容易超时。


```cpp
#include<bits/stdc++.h>
#define R read()
using namespace std;
int read()
{
	int x=0,f=1;
	char c=getchar();
	while(c>'9'||c<'0'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+c-48,c=getchar();
	return x*f;
}
void write(int x,char xx)
{
	static int st[35],top=0;
	if(x<0){x=-x;putchar('-');}
	do
	{
		st[top++]=x%10,x/=10;
	}while(x);
	while(top) putchar(st[--top]+48);
	putchar(xx);
}
#define N 100010
int n,m,vis[N],in[N],vv[N],nxt[N],tot;
vector<int>g[N],v;
void check()
{
	int i;
	for(i=1;i<=n;i++) vis[i]=0;
	i=nxt[1];
	while(i!=1)
	{
		if(vis[i]) return;
		vis[i]=1,i=nxt[i];
	}
	vis[i]=1;
	for(i=1;i<=n;i++) if(!vis[i]) return;
	write(1,' ');
	i=nxt[1];
	while(i!=1)
	{
		write(i,' '),i=nxt[i];
	}
	write(1,' ');
	exit(0);
}
void fzs(int x)
{
	if(x==v.size()) check();
	else
	{
		for(int i:g[v[x]]) 
		{
			if(vv[i]) continue;
			nxt[v[x]]=i,vv[i]=1,fzs(x+1),vv[i]=0;;
		}
	}
}
signed main()
{
	n=R,m=R;
	for(int i=1,x,y;i<=m;i++) x=R,y=R,g[x].push_back(y),in[x]++,in[y]++;
	for(int i=1;i<=n;i++)
	{
		if(!in[i])
		{
			puts("There is no route, Karl!");
			return 0;
		}
		else if(in[i]==1) nxt[i]=g[i][0];
		else v.push_back(i);
	}
	fzs(0);
	puts("There is no route, Karl!");
 	return 0;
}

```
