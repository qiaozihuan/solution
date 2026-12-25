高维前缀和优化树上背包。
# 思路：
一看数据范围就能发现肯定是要状压的。不妨设状态 $f_{u,s}$ 表示以 $i$ 为根的子树中，选出的分部集合 $s$ 时，最大的收益。转移比较好想，容易发现就是一个树上背包，考虑合并两个点的过程，设两个点的状态为 $f_{u,s1}$ 和 $f_{u,s2}$，现在要把 $v$ 合并到 $u$ 上，首先有一个显然的条件，$s1\cap s2=\emptyset$，因为一个点管辖的点是从根到它路径上的点，如果一个点不在另一个点的子树内，是无法对这个点产生贡献的，所以合并时新增加的贡献就是 $sum_{s1\cup s2}$，因为这个集合一定会经过这个点，$sum_s$ 为 $s$ 的所有子集的权值和，一个集合的权值就是这个集合一起管辖某个点时的贡献，用高维前缀和即可。那么转移方程显然：
$$
f_{u,s1\cup s2=\max(f_{u,s1}+f_{u,s2})+sum_{s1\cup s2}}
$$
直接转移就有 $40pts$，要用一些小技巧优化。根据经验，这种树上背包一般都可以通过一些均摊来降低复杂度，由于两个集合交起来为空集，考虑直接枚举补集，复杂度就是 $O(n3^p)$。其他题解都没有讲复杂度是怎么来的，个人感觉没有这么显然，这里证明一下。先考虑枚举的一的个数，假设枚了 $i$ 个 $1$，那么这几个 $1$ 的所有情况就为 $C_p^i$，剩下还有 $p-i$ 个一，位置已经确定就有 $2^{p-i}$。那么总的复杂度为：
$$
\sum\limits_{i=0}^p C_p^i2^{p-i}
$$
加上一个系数：
$$
\sum\limits_{i=0}^p C_p^i 1^i  2^{p-i}
$$
二项式定理，最后复杂度就为 $O(3^p)$，转移 $n$ 次，$O(n3^p)$。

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
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
struct node
{
	int nxt,to;
}e[114514];
int head[114514],cnt_edge;
void add_edge(int u,int v)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
int n,p,t;
int sum[1<<15];
int a[114][114];
int f[114][1<<15];
int g[1<<15];
void dfs(int u,int fa)
{
	f[u][0]=0;
	for(int i=0;i<(1<<p);i++) 
		for(int j=0;j<p;j++) 
			if(i&(1<<j)) f[u][i]+=-a[u][j+1];
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		if(v==fa) continue;
		dfs(v,u);
		for(int s=0;s<(1<<p);s++) g[s]=f[u][s];
		for(int s=0;s<(1<<p);s++) //u
			for(int ss=(s^((1<<p)-1));;ss=(ss-1)&(s^((1<<p)-1)))//v
			{
				g[s^ss]=max(g[s^ss],f[u][s]+f[v][ss]);
				if(!ss) break;
			}
		for(int s=0;s<(1<<p);s++) f[u][s]=g[s];
	}
	for(int i=0;i<(1<<p);i++) f[u][i]+=sum[i];
}
int main()
{
	read(n,p);
	for(int i=1;i<n;i++)
	{
		int u,v;
		read(u,v);
		add_edge(u,v);add_edge(v,u);
	}
	for(int i=1;i<=n;i++)
		for(int j=1;j<=p;j++) read(a[i][j]);
	read(t);
	for(int i=1;i<=t;i++)
	{
		int w,c;
		read(w,c);
		int sub=0;
		for(int j=1;j<=c;j++)
		{
			int x;
			read(x);
			sub|=(1<<(x-1));
		}
		sum[sub]+=w;
	}
	for(int i=0;i<p;i++)
		for(int j=0;j<(1<<p);j++)
			if(j&(1<<i)) sum[j]+=sum[j^(1<<i)];
	dfs(1,0);
	write(f[1][(1<<p)-1]);
	flush();
}
```
