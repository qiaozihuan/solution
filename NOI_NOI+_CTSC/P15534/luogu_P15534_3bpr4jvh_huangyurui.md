[更好的阅读体验](https://www.cnblogs.com/my-blog-Natsume/p/23182990)
### 操作转化
---
注意到每次操作是可逆的（在同一个集市再交换一次就会还原），因此可以把 $u\to v$ 的变换拆成若干段「$1\to x$」或「$x\to 1$」的链上变换。

设 $c=\operatorname{lca}(u,v)$，有：

- 先 $u\to 1$，再 $1\to c$：由于可逆性，$c\to 1$ 的部分被抵消，整体等价于 $u\to c$（$c$ 不交换）；
- 先 $fa _ {c}\to 1$，再 $1\to v$：同理，整体等价于 $c\to v$。

因此一次询问 $u\to v$ 等价于依次执行四段：$u\to 1$、$1\to c$、$fa _ {c}\to 1$、$1\to v$。

### 状态设计
---
用递推预处理。设 $f _ {u,0/1}$ 表示从 $u$ 出发、手中货物为 $a _ {u}/b _ {u}$ 时，一路走到 $1$ 后手中的货物种类。

由可逆性，若从 $1$ 出发时货物为 $f _ {u,0/1}$，则到达 $u$ 时货物恰好为 $a _ {u}/b _ {u}$。

### 状态转移
---
DFS 时用栈 $s$ 记录 $1\to u$ 链上每种货物最近一次出现的位置：进入节点时入栈，离开时出栈，即可维护当前链上的所有货物。

转移时找到链上离开 $u$ 之后第一个能与手中货物交换的节点，直接继承它的状态。记 $t$ 为 $s[a _ {u}]$ 的栈顶元素，则：

$$f _ {u,1}=\begin{cases}f _ {t,0},&a _ {t}=a _ {u}\\ f _ {t,1},&b _ {t}=a _ {u}\end{cases}$$

$$f _ {u,0}=\begin{cases}f _ {t,1},&b _ {t}=b _ {u}\\ f _ {t,0},&a _ {t}=b _ {u}\end{cases}$$

时间复杂度 $O(n)$。

:::warning[一些细节]{open}
`stack` 不能使用 C++ 自带的，会超空间，要使用 `vector` 或者手写栈。

如果某种货物是第一次出现（栈为空），说明链上没有能与它交换的节点，换完之后就保持不变，即 $f _ {u,0}=b _ {u}$，$f _ {u,1}=a _ {u}$。
:::

### 计算询问
---
#### 处理 $x\to 1$ 的询问
对所有询问，按对应节点插入到该节点的队列中。同样 DFS，用栈记录 $1\to u$ 链上每种货物最近一次出现的位置。记 $t$ 为 $s[l _ {i}]$ 的栈顶元素，则：

$$l _ {i}=\begin{cases}f _ {t,1},&b _ {t}=l _ {i}\\ f _ {t,0},&b _ {t}\ne l _ {i}\end{cases}$$

意思为找到离开当前节点后第一个可以交换该货物的节点并转移。时间复杂度 $O(n)$。

#### 处理 $1\to x$ 的询问
与上一部分对称，同样 DFS 维护栈。记 $t$ 为 $s[l _ {i}]$ 的栈顶元素，则：

$$l _ {i}=\begin{cases}a _ {t},&f _ {t,0}=l _ {i}\\ b _ {t},&f _ {t,1}=l _ {i}\end{cases}$$

意思为找到链上最近的一个节点 $x$，使得从 $1$ 出发、初始货物为 $l _ {i}$ 时，到达 $x$ 后手中货物恰好是 $a _ {x}/b _ {x}$。

### 复杂度
---
预处理 $f$ 为 $O(n)$；LCA 使用欧拉序 + ST 表，预处理 $O(n\log n)$，查询 $O(1)$；四段询问各做一遍 DFS，共 $O(n+q)$。

总时间复杂度 $O(n\log n+q)$，空间复杂度 $O(n\log n)$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define pb push_back
#define db pop_back
#define top back
#define pii pair<int,int>
#define F first
#define S second 
#define endl "\n"
using namespace std;
const int N=1e6+5;
const int logN=21;
inline int read()
{
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
inline void out(int x)
{
	if(x<0) {putchar('-');x=-x;}
	int top=0;
	char s[30];
	do{s[++top]=x%10+'0',x/=10;}while(x);
	while(top) putchar(s[top--]);
}
vector<int>s[N];
vector<int>w[N];
vector<int>G[N];
int n,q,a[N],b[N],r[N][4],l[N],f[N][2];
namespace LCA{
	vector<int>d;
	int logn[N<<1],dep[N],pos[N],st[N<<1][logN],fa[N];
	inline int mi(int a,int b)
	{
		return dep[a]<dep[b]?a:b; 	
	} 
	inline void dfs(int u)
	{
		d.pb(u);
		for(auto v:G[u])
		{
			if(!(v^fa[u])) continue;
			dep[v]=dep[u]+1,fa[v]=u;
			dfs(v);d.pb(u);
		}
	}
	inline int lca(int x,int y)
	{
		if(pos[y]<pos[x]) swap(x,y);
		int s=logn[pos[y]-pos[x]+1];
		return mi(st[pos[x]][s],st[pos[y]-(1<<s)+1][s]); 
	}
	inline void pre()
	{
		logn[2]=1;
		for(int i=3;i<2*N;++i)
		logn[i]=logn[i>>1]+1;
		dfs(0);
		for(int i=0;i<d.size();++i)
		pos[d[i]]=i; 
		for(int i=0;i<d.size();++i)
		st[i][0]=d[i];
		for(int j=1;j<logN;++j)
		for(int i=0;i+(1<<j)-1<d.size();++i)
		st[i][j]=mi(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	}
}
inline void pre(int u)
{
	f[u][0]=b[u],f[u][1]=a[u];
    if(!s[a[u]].empty()) f[u][1]=a[s[a[u]].top()]==a[u]?f[s[a[u]].top()][0]:f[s[a[u]].top()][1];
    if(!s[b[u]].empty()) f[u][0]=b[s[b[u]].top()]==b[u]?f[s[b[u]].top()][1]:f[s[b[u]].top()][0];
    s[a[u]].pb(u),s[b[u]].pb(u);
    for(auto v:G[u]) 
    if(v!=LCA::fa[u]) pre(v); 
    s[a[u]].db(),s[b[u]].db(); 
}
inline void up(int u)
{
	s[a[u]].pb(u);
	s[b[u]].pb(u);
	for(auto i:w[u]) 
	if(!s[l[i]].empty())
	l[i]=f[s[l[i]].top()][b[s[l[i]].top()]==l[i]];
	w[u].clear();
	for(auto v:G[u]) 
	if(v!=LCA::fa[u]) up(v);
	s[a[u]].db(),s[b[u]].db();
}
inline void down(int u)
{
	s[f[u][0]].pb(u);
	s[f[u][1]].pb(u); 
	for(auto i:w[u])
	if(!s[l[i]].empty())
	l[i]=(f[s[l[i]].top()][0]==l[i]?a[s[l[i]].top()]:b[s[l[i]].top()]);
	w[u].clear();
	for(auto v:G[u]) 
	if(v!=LCA::fa[u]) down(v);
	s[f[u][0]].db(),s[f[u][1]].db();
}
signed main(){
	n=read(),q=read();
	for(int i=1;i<=n;++i)
	a[i]=read();
	for(int i=1;i<=n;++i)
	b[i]=read();
	for(int i=1;i<n;++i)
	{
		int u,v;
		u=read(),v=read();
		G[u].pb(v),G[v].pb(u);	
	}
	G[0].pb(1);
	LCA::pre(); 
	for(int i=1;i<=q;++i)
	{
		int u,v;
		u=read(),v=read();
		l[i]=read();
		r[i][0]=u,r[i][3]=v;
		r[i][1]=LCA::fa[LCA::lca(u,v)];
		r[i][2]=LCA::lca(u,v);  
	}
	pre(0);
	for(int j=0;j<4;++j)
	{
		for(int i=1;i<=q;++i)
		w[r[i][j]].pb(i); 
		j&1?down(0):up(0);
	}
	for(int i=1;i<=q;++i)
	cout<<l[i]<<endl;
	return 0;
}  
```
:::
