# 题解：P12758 [POI 2017 R3] 奇偶路口 Crossroads of parity
说句闲话：好题。

本文会讲的细一些，篇幅可能较长，废话可能较多，请多多包涵。
## 题意简述
题意有些复杂，有一些关键点在下文中加粗标出。

给定 $n$ 个点 $m$ 条边的无向连通图。**无重边自环**。

每一条边连接 $u_i,v_i$ **代价为 $2^i$**。

每个点有对度数奇偶的要求，使用 $0/1$ 表示，**$0$ 为偶数，$1$ 为奇数**。

求代价为第 $k$ 小的方案，**图可以不连通**。

随后有 $q$ 次操作，这部分不再赘述。

首先，
**保证初始时有合法方案**，使得可以构造出一组解满足题意，求**代价最小的具体构造**。

随后再完成 $q$ 次操作。
## 思路
刚开始拿到这个题显然不该有什么思路，于是考虑从数据范围的**特殊性质**入手。
### subtask1
$k=1,q=0$。

这里其实非常重要，和正解有直接关系。

看到 $q=0$ 肯定就不需要考虑后续的操作了，$k$ 说明要求最小的解，**题目又保证初始有解**，那么思考如何构造出最小的解。
#### step1
看到二进制这类题目，首先要对 $2^i$ 敏感。

有一个很显然的性质就是：
$$
2^i>\sum_{j=0}^{i-1}2^j
$$

如果你愣神了，那就想想二进制。不过相信敢开这个题的人都会。

那自然可以想到，如果能使得最靠后的边最靠前（$\max i$ 最小）那问题也就迎刃而解了。
#### step2
思考怎样才能使得解 $\max i$ 最小。

如果有 $(a,b),(b,c)$ 那 $(a,c)$ 也自然能被组合，后面也就不再需要这一条边了。

扩展一下：$(a,b),(b,c),(c,d)$ 那也就不需要 $(a,d)$ 了。

那这就可以变成一个树形结构。

因此，对边的序列直接做生成树。

由于有解，那最后的解就一定能被这个生成树组合出来。下一步就该考虑怎样得到边序列了。
#### step3
此处使用 $p_i$ 表示某个点度数的要求，定义与题目相同。

从叶子节点开始考虑，如果当前是奇数，那没有别的边，也就只能向父节点要一个边来满足自己的要求。

于是便能得到以下式子：
$$
sump_u=\bigoplus_{v}p_v
$$
若 $sump_u\oplus p_u$ 为 $1$ 则还需向上传递，否则无需向上传递。

于是 subtask1 就解决了。

做了一次生成树和一次深搜。
### subtask2
这里收紧了限制，只剩 $q=0$ 了。

那就思考 $k$ 大的时候怎么从上面扩展。

可以知道的是，由于一定有解，那么选择一条非树边，就可以转化为选择了一条路径的树边将他们选与不选的标记翻转。也可以理解为翻转了题目要求的 $p_u,p_v$。

不难注意到：选择任意非树边一定有唯一对应的生成树内的系数。

因此，将非树边假设为 $b$ 数组。

最终答案从小到大依次是：

1. 一个都不选。
2. 选 $b_1$。
3. 选 $b_2$。
4. 选 $b_1,b_2$。
5. 选 $b_3$。

这就是一个二进制拆分的过程。

所以只要在 subtask1 基础下翻转要选择的边对应的那些点再 dfs 就好。

具体实现翻转时需要先将 $k$ 减去 $1$，因为最小值对应的是不选非树边。
### subtask3
发现每次动一条边，一定异或值会变化两个点，所以当出现 `M` 操作时，**只要操作次数是奇数，就必定无解**。

随后看如何解决 `D` 操作。

此处进行一点小的分类讨论：

非树边是简单的，直接在分解 $k-1$ 的时候进行标记就行了。

树边可就复杂一些了，需要使用 dfn 序快速查询，查询两个端点中深一点的端点的子树中有多少个要被翻转（$1$ 的个数）再 $\pmod 2$。也就是总和 $\pmod 2$，为了防止爆常数，使用树状数组（BIT）解决单点修改区间查询。

至于为什么呢？

稍微思考一下就能知道，显然两两是可以配对抵消的，就是上面那个式子推导一下，也非常简单。
### subtask4
最后来想想 `K` 怎么做。

非常方便的做法是，直接分解原来的 `k-1` 从树状数组中去除，再将新的 `k-1` 扔进去就行了。
## TLE on #40
此时，如果你的实现是对的的话，会得到一个 $q\log n\log k$ 的算法，**瓶颈在于每次的 $k$ 需要分解和出入树状数组**。

那又因为 $\log k$ 本来就没多少，所以考虑拿一个桶装一下现在用了哪些非树边，每次查询的时候多跑个 $\log k$ 次判断在不在区间就好，反正是 $+\log k$ 又不会乘到复杂度里面。
## WA on #40
此时会发现有 `-1` 的情况没有考虑到。

因为 $k$ 的二进制长度是有可能大于非树边个数的，另加判断即可。

## Code
发现代码有些地方写丑了，现在峰值 $454ms$。
```c++
#include<bits/stdc++.h>
using namespace std;
const int N=500050;
struct edge
{
	int v,id,net;
}e[N<<1];
int head[N],tot,dep[N];
void addedge(int u,int v,int id)
{
	tot++;
	e[tot].v=v;
	e[tot].id=id;
	e[tot].net=head[u];
	head[u]=tot;
}
int n,m,q;
long long k;
struct node
{
	int x,y,id;
}a[N],b[N];
int cnt=-1,num;
int fa[N];
int findfa(int u)
{
	return (fa[u]==u)?(fa[u]):(fa[u]=findfa(fa[u]));
}
int dfn[N],siz[N],dfnum;
int t[N];
int lowbit(int x)
{
	return x&(-x);
}
void add(int x,int v)
{
	for(int i=x;i<=n;i+=lowbit(i)) t[i]+=v;
}
int query(int x)
{
	int ret=0;
	for(int i=x;i>=1;i-=lowbit(i)) ret+=t[i];
	return ret;
}
int p[N];
int path[N];
int len;
void Q(int u,int pat,int f)//dfs 求 dfn，siz，dep
{
	path[u]=pat;
	siz[u]=1;
	dfn[u]=++dfnum;
	dep[u]=dep[f]+1;
	for(int i=head[u];i;i=e[i].net)
	{
		if(e[i].v==f) continue;
		Q(e[i].v,e[i].id,u);
		siz[u]+=siz[e[i].v];
	}
}
bool gt[N];
int chk(int x)//求树边 x 的答案
{
	int sum=(query(dfn[x]+siz[x]-1)-query(dfn[x]-1));
	int r=dfn[x]+siz[x]-1;
	int l=dfn[x];
	for(int i=0;i<=62;i++)//依次判断 tag 以及是否在区间内
	{
		if(gt[i])
		{
			if(dfn[b[i].x]>=l&&dfn[b[i].x]<=r) sum++;
			if(dfn[b[i].y]>=l&&dfn[b[i].y]<=r) sum++;
		}
	}
	return sum&1;//mod 2
}
int ans[N];
int is[N];
int rua(long long pp)//算二进制长度的rua rua rua
{
	int cc=0;
	while(pp)
	{
		pp>>=1;
		cc++;
	}
	return cc;
}
int main()
{
//	freopen("roz3ocen.in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=m;i++)
	{
		cin>>a[i].x>>a[i].y;
		a[i].id=i;
		int fx=findfa(a[i].x);
		int fy=findfa(a[i].y);
		if(fx==fy)//生成树
		{
			b[++cnt]=a[i];
			is[i]=-cnt;
			continue;
		}
		a[++num]=a[i];
		fa[fx]=fy;
		addedge(a[i].x,a[i].y,i);//建树
		addedge(a[i].y,a[i].x,i);
		is[i]=num;
	}
	Q(1,0,1);
	for(int i=1;i<=n;i++)
	{
		cin>>p[i];
		if(p[i])
		{
			add(dfn[i],1);
		}
	}
//	return 0;
	cin>>k>>q;
	k--;
	len=rua(k);//判断长度与非树边数量关系
	long long nw=k;
	for(int i=0;nw;i++)
	{
		gt[i]=(nw&1);//标记
		if(nw&1)
		{
			ans[b[i].id]=1;
			gt[i]=1;
		}
		nw>>=1;
	}
//	return 0;
	for(int i=1;i<=n;i++)
	{
		if(chk(i))
		{
			ans[path[i]]=1;//path_i 是连向父亲的边
		}
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<' ';
	cout<<'\n';
	int C=0;
	while(q--)
	{
		char opt;
		cin>>opt;
		if(opt=='M')
		{
			int x;
			cin>>x;
			add(dfn[x],1);
			C++;//操作次数
			continue;
		}
		if(opt=='K')
		{
			long long nw=k;
			for(int i=0;nw;i++)
			{
                gt[i]=0;
				nw>>=1;
			}//清空原来的标记
			cin>>k;
			k--;
			nw=k;
			for(int i=0;nw;i++)//加入新标记
			{
				gt[i]=(nw&1);
				nw>>=1;
			}
			len=rua(k);//更新 len
			continue;
		}
		if(opt=='D')
		{
			int x;
			cin>>x;
			if(C&1)
			{
				cout<<-1<<'\n';
				continue;
			}
			if(len>cnt+1)
			{
				cout<<-1<<'\n';
				continue;
			}
			if(is[x]>0)//树边
			{
				int u=a[is[x]].x;
				int v=a[is[x]].y;
				if(dep[u]<dep[v]) swap(u,v);
				cout<<chk(u)<<'\n';
			}
			else//非树边
			{
				cout<<gt[-is[x]]<<'\n';
			}
		}
	}
	return 0;
}

```
## 后话
感谢你能看到这里。

个人感觉是非常好的，图论转生成树，再 dfn 序用数据结构维护的题目。

由于写于晚上，如有不周请多多包涵。
