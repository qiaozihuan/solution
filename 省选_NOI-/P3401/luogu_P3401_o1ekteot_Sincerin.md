听说赛前写题解可以改运势？

[题目传送门！](https://www.luogu.com.cn/problem/P3401)

[更好的阅读体验？](https://www.luogu.com.cn/blog/sincerin520/solution-p3401)

> 前置知识：[树链剖分](https://www.luogu.com.cn/problem/solution/P3384)，[线段树](https://www.luogu.com.cn/problem/solution/P3372)。

## 题意


给定一棵由 $n$ 个结点构成的树，边带权。定义其中任意两个结点 $p_x,p_y$ 之间的路径即为他们之间的简单路径，也就是 $p_x,p_y$ 之间可以互相到达的，不重复经过任意节点的唯一路径。定义路径 $(p_x,p_y)$ 的子路径为这条路径上形如 $(p_i,p_j)$，其中 $x \leq i \leq j \leq y$ 的路径。

给定 $m$ 次操作，每次会修改某条边的边权，或查询某条路径上所有子路径边权异或值的和。

- $1 \leq n,m \leq 3 \times 10^4 \ , \ w\leq 2^{10}-1.$ 

## 解析

首先考虑一下查询的暴力，每次需要 $\Theta(n^2)$ 地去枚举每条子路径的左右端点，再 $\Theta(n)$ 地求出其异或值最后求和。

考虑优化这个过程，我们定义前缀异或和序列 $S$，其中 $S_i$ 表示 $i$ 到根结点边权的异或值。因为我们知道二进制下相同的位异或运算结果为 $0$，所以进行运算 $S_6 \oplus S_7$ 时，下图中标红部分的边权异或和会抵消，剩下的值即为路径 $(6,7)$ 上边权的异或和。即我们可以 $\Theta(1)$ 地求出树上两点间边权的异或和，此时原问题转化为两点间路径上所有点对应的 $S$ 值两两异或的和。

![](https://cdn.luogu.com.cn/upload/image_hosting/j8s3fwjh.png)

先进行树链剖分，把树剖成若干链。此时两点间的路径就可以表示为若干个小区间拼成的序列。注意这里给定的是边权，我们需要进行边权转点权的方式，把每对父子结点之间连边的边权下放为儿子结点的点权。

观察到边权 $w$ 很小，只有 $2^{10}-1$，考虑按位维护。开 $10$ 棵线段树，维护前缀异或和序列 $S$。第 $i$ 棵维护所有边权第 $i$ 位的情况。此时对每个小区间的区间和求和，即可得到路径 $(x,y)$ 上所有边权第 $i$ 位上是 $0$ 的边数和是 $1$ 的边数。

对于查询操作，很显然，两个数只有第 $i$ 位不同才会产生贡献。记第 $i$ 位是 $1$ 的边数为 $p_i$，第 $i$ 位是 $0$ 的边数为 $q_i$（且 $q_i=$ 路径 $(x,y)$ 上的总边数 $-p_i$）。则根据乘法原理，对最后的和的贡献为 $p_i \times q_i \times 2^i$。即最后的答案为 $\sum_{i=0}^9{p_i \times q_i \times 2^i}$。

考虑修改操作，对于一条边边权的修改对于前缀异或和序列 $S$ 的影响只会作用到以这条边连接的子节点为根的子树上的边上。若上图中 $4$ 号结点所对应点权（就是 $4$ 号和 $5$ 号结点之间边的边权）的第 $i$ 位由 $0$ 改为 $1$，则包括它在内的它子树上所有点的第 $i$ 位都要多异或上一个 $1$，也就是把第 $i$ 位取反。

我们知道，一棵子树上结点的时间戳 `dfn` 值是连续的，上述操作可以转化为将一个 $0/1$ 序列的某个区间进行取反操作。我们的线段树维护的是区间 $0/1$ 的个数，所以区间取反之后只需要交换区间 $0$ 和 $1$ 的个数即可。


## AC Code

```cpp
//C++20-O2 1.16s 41.95MB 4.14KB
#include<iostream>
#include<cstdio>
#include<algorithm>   
using namespace std;  
#define int long long
#define ri register int
#define rd(n) n=read()
inline int read(void)
{
	register int res=0,f=0;
	register char c=getchar();
	while(c<'0'||c>'9'){f^=(c=='-');c=getchar();}
	while(c>='0'&&c<='9'){res=(res<<3)+(res<<1)+(c^48);c=getchar();}
	return f?-res:res;
}
inline void fprint(int n)
{
	if(n<0){putchar('-');n=-n;}
	if(n>9) fprint(n/10);
	putchar(n%10+'0');
}
inline void print(int n)
{
	fprint(n);
	putchar('\n');
}  
const int k=10;//维护位数 
const int N=30001; 
int n,m,x,y,z,ans,tot,cnt,a[N],s[N];
int lca,root,op,dist,b[N],res[k];
struct Graph{
	int ver,edge,head,Next;
	#define ver(i) e[i].ver
	#define edge(i) e[i].edge
	#define head(i) e[i].head
	#define Next(i) e[i].Next
}e[N<<1];
inline void add(int x,int y,int z) 
{
	ver(++tot)=y;
	edge(tot)=z;
	Next(tot)=head(x);
	head(x)=tot;
}
struct CutTree{
	int fa,id,son,top,siz,dep,w;
	#define w(i) CT[i].w
	#define fa(i) CT[i].fa
	#define id(i) CT[i].id
	#define dep(i) CT[i].dep
	#define son(i) CT[i].son
	#define top(i) CT[i].top
	#define siz(i) CT[i].siz
}CT[N];
void dfs1(int x,int father)
{
	dep(x)=dep(father)+1;
	fa(x)=father;
	siz(x)=1;
	for(ri i=head(x);i;i=Next(i))
	{
		ri y=ver(i),z=edge(i);
		if(y!=father)
		{
			w(y)=z;//边权下放点权 
			s[y]=s[x]^z;//求S 
			dfs1(y,x);
			siz(x)+=siz(y);
			if(siz(y)>siz(son(x))) son(x)=y;
		} 
	} 
}
void dfs2(int x,int top)
{
	id(x)=++cnt;  
	a[cnt]=s[x];
	top(x)=top;
	if(!son(x)) return;
	dfs2(son(x),top);
	for(ri i=head(x);i;i=Next(i))
	{
		ri y=ver(i);
		if(y!=fa(x)&&y!=son(x))
			dfs2(y,y);
	} 
} 
inline int LCA(int x,int y)//最近公共祖先 
{
    while(top(x)!=top(y))
    {
        if(dep(top(x))<dep(top(y))) swap(x,y); 
        x=fa(top(x));
    }
    return dep(x)<dep(y)?x:y;
}
inline int dis(int x,int y)
{
	lca=LCA(x,y);
	return dep(x)+dep(y)-(dep(lca)<<1)+1;//包括自己，要+1 
}
#define lson(p) p<<1
#define rson(p) p<<1|1 
struct SegmentTree{
	struct Tree{
		int l,r,dat,tag;
		#define l(p) t[p].l
		#define r(p) t[p].r
		#define dat(p) t[p].dat
		#define tag(p) t[p].tag
	}t[N<<2];
	inline int len(int p){return r(p)-l(p)+1;}
	inline void pushup(int p){dat(p)=dat(lson(p))+dat(rson(p));}
	void build(int p,int l,int r)
	{
		l(p)=l; r(p)=r; tag(p)=0;
		if(l==r)
		{
			dat(p)=bool(a[l]);
			return;
		}
		ri mid=(l+r)>>1;
		build(lson(p),l,mid);
		build(rson(p),mid+1,r);
		pushup(p);
	}
	inline void spread(int p)
	{
		if(l(p)==r(p)) return;
		if(tag(p))
		{
			tag(lson(p))^=1; tag(rson(p))^=1;
			dat(lson(p))=len(lson(p))-dat(lson(p));
			dat(rson(p))=len(rson(p))-dat(rson(p));
			tag(p)=0;
		}
	}
	void change(int p,int l,int r)
	{
		spread(p);
		if(l<=l(p)&&r(p)<=r)
		{
			dat(p)=len(p)-dat(p);
			tag(p)^=1;
			return;
		}
		ri mid=(l(p)+r(p))>>1;
		if(l<=mid) change(lson(p),l,r);
		if(r>mid) change(rson(p),l,r);
		pushup(p);
	}
	int query(int p,int l,int r)
	{
		spread(p);
		if(l<=l(p)&&r(p)<=r) return dat(p);
		int ans=0;
		ri mid=(l(p)+r(p))>>1;
		if(l<=mid) ans+=query(lson(p),l,r);
		if(r>mid) ans+=query(rson(p),l,r);
		return ans;
	}
}T[k];
inline void Ask(int x,int y) 
{
    while(top(x)!=top(y)) 
	{
        if(dep(top(x))<dep(top(y))) swap(x,y); 
        for(ri i=0;i<k;++i) res[i]+=T[i].query(1,id(top(x)),id(x)); 
		x=fa(top(x));//跳链 
    } 
    if(dep(x)>dep(y)) swap(x,y); 
	for(ri i=0;i<k;++i) res[i]+=T[i].query(1,id(x),id(y));
}
signed main(void)
{ 
	rd(n); rd(m);
	for(ri i=1;i<n;++i)
	{
		rd(x); rd(y); rd(z);
		add(x,y,z);
		add(y,x,z);
	}
	root=1;
	dfs1(root,0);
	dfs2(root,root);
	for(ri i=1;i<=n;++i) b[i]=a[i];
	for(ri i=0;i<k;++i)
	{
		if(i) for(ri j=1;j<=n;++j) a[j]=b[j];
		for(ri j=1;j<=n;++j) a[j]&=(1<<i); 
		T[i].build(1,1,n);//建树 
	}
	while(m--)
	{
		rd(op); rd(x); rd(y);
		if(op==1)
		{
			for(ri i=0;i<k;++i) res[i]=0;
			Ask(x,y); ans=0;
			dist=dis(x,y);//两点之间的点数 
			for(ri i=0;i<k;++i) ans+=(res[i]*(1<<i)*(dist-res[i]));
			print(ans); 
		}
		else
		{
			rd(z);
			if(dep(x)>dep(y)) swap(x,y);//保证y是x的子结点 
			for(ri i=0;i<k;++i) 
				if((w(y)&(1<<i))^(z&(1<<i)))//和原来的点权第i位不同 
					T[i].change(1,id(y),id(y)+siz(y)-1); 
			w(y)=z;//别忘了改点权 
		}
	}
	return 0;
} 
```

[AC Record](https://www.luogu.com.cn/record/133798189)
