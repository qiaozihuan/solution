## 写在前面

发现题解基本都是 cdq，来写一发吉司机的题解。

## 题目大意

题面写得十分清楚，懒得写了。

## 思路

显然，我们可以先按 $x$ 给这些点升序排列，方便处理。

我们拿一根扫描线扫过去，对于当前点 $i$ 和已经扫过的一点 $j$，由 $i,j$ 组成的正方形合法的条件是：

$$
y_j<y_i \land min\{\,y_k\,:\,x_j<x_k<x_i\,,\,y_k>y_j\,\} \ge y_i
$$

用文字描述就是 $j$ 在 $i$ 的左下方，且把所有下标在 $i$ 与 $j$ 之间的 $y$ 拿出来，最小的那个比 $y_j$ 大的元素比 $y_i$ 还大。

我们就可以拿一个序列 $a$，把 $y$ 离散化完给每个点作下标，每扫到一个点，执行以下操作：

1. 统计 $\# \{y_j \mid y_j<y_i\,,\,a_j>y_i\}$ 累加进答案；
2. $\forall y_j<y_i :\; a_j \leftarrow \min(a_j,y_i)$；
3. $a_i \leftarrow \infty$。

其中 $y$ 经过离散化。

通过我们惊人的注意力可以发现（其实挺好发现的），操作 1 中所求的值其实就是操作 2 中被改动的值。

### 证明

我们假设当前点为 $i$，前面有一个点是 $j$，且 $y_j<y_i$。

我们可以分类讨论一下（以下情况均在 $y_i<y_j$ 下讨论）：

如果 $a_j$ 为 $\infty$，说明这个点刚加进来，没有任何一个点和它配对，此时显然可以将 $i,j$ 配对。

如果之前有一个点 $k$ 和 $j$ 配过对，那么显然此时 $a_j,y_k$ 是相等的且 $k>j$。

当 $y_i>a_j$ 时，说明 $y_j<y_k=a_j<y_i$，即 $k$ 落在长方形 $[x_j,x_i]\times[y_j,y_i]$ 的内部，显然不能算答案。

当 $y_i<a_j$ 时，说明区间 $(y_j,y_i)$ 内没有任何已扫过的点，合法。

当 $y_i=a_j$ 时，题目：

> - $X_i$（$1 \le i \le N$）两两互不相同
> - $Y_i$（$1 \le i \le N$）两两互不相同

所以不可能。

综上，只有在 $y_i<a_j$ 时，才能统计答案，即在操作 2 中需要被改变的值。

## 时间复杂度

每个点做一次区间取 $\min$，$n$ 个点，共 $O(n \log n)$。

## 代码

**十年 OI 一场空，不开 long long 见祖宗！！！**

```cpp
#include<bits/stdc++.h>
#ifndef __WIN32
	#define cerr stringstream{}
#endif
#define int long long
#define F for
#define W while
#define lch (i<<1)
#define rch (i<<1|1)
using namespace std;
char buf[1<<23],*p1=buf,*p2=buf;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<23,stdin),p1==p2)?EOF:*p1++)
static inline int read()
{
	int x=0,f=1;char ch=gc();
	W(!isdigit(ch)){if(ch=='-')f=-1;ch=gc();}
	W(isdigit(ch)) x=x*10+(ch^48),ch=gc();
	return x*f;
}
const int MAXN=2e5+5,INF=0x3f3f3f3f;
int n,ans;
int a[MAXN];
pair<int,int> p[MAXN];
struct klein
{
	int l,r;
	int maxx,sec_max;
	int max_cnt;
	int add3;
}tree[4*MAXN];
inline void push_up(int i)
{
	tree[i].maxx=max(tree[lch].maxx,tree[rch].maxx);
	
	if(tree[lch].maxx>tree[rch].maxx)
	{
		tree[i].max_cnt=tree[lch].max_cnt;
		tree[i].sec_max=max(tree[lch].sec_max,tree[rch].maxx);
	}
	else if(tree[lch].maxx==tree[rch].maxx)
	{
		tree[i].max_cnt=tree[lch].max_cnt+tree[rch].max_cnt;
		tree[i].sec_max=max(tree[lch].sec_max,tree[rch].sec_max);
	}
	else
	{
		tree[i].max_cnt=tree[rch].max_cnt;
		tree[i].sec_max=max(tree[lch].maxx,tree[rch].sec_max);
	}
}
inline void change_min(int i,int k)
{
	if(tree[i].maxx<=k) return ;
	tree[i].maxx=k;
	tree[i].add3=min(tree[i].add3,k);
}
inline void push_down(int i)
{
	change_min(lch,tree[i].add3);
	change_min(rch,tree[i].add3);
	tree[i].add3=INF;
}
inline void build(int i,int l,int r)
{
	tree[i].l=l,tree[i].r=r;
	tree[i].add3=INF;
	if(l==r)
	{
		tree[i].maxx=0;
		tree[i].max_cnt=1;
		tree[i].sec_max=-INF;
		return ;
	}
	int mid=(tree[i].l+tree[i].r)/2;
	build(lch,l,mid);
	build(rch,mid+1,r);
	push_up(i);
}
inline void update_min(int i,int l,int r,int k)
{
	if(tree[i].maxx<=k) return ;
	if(l<=tree[i].l&&tree[i].r<=r&&tree[i].sec_max<k)
	{
		ans+=tree[i].max_cnt;
		change_min(i,k);
		return ;
	}
	push_down(i);
	int mid=(tree[i].l+tree[i].r)/2;
	if(l<=mid) update_min(lch,l,r,k);
	if(r>mid) update_min(rch,l,r,k);
	push_up(i);
}
inline void update_point(int i,int goal)
{
	if(tree[i].l==tree[i].r)
	{
		tree[i].maxx=INF;
		return ;
	}
	push_down(i);
	int mid=(tree[i].l+tree[i].r)/2;
	if(goal<=mid) update_point(lch,goal);
	else update_point(rch,goal);
	push_up(i);
}
signed main()
{
	vector<int> temp;
	n=read();
	F(int i=1,x,y;i<=n;i++)
	{
		p[i]={x=read(),y=read()};
		temp.push_back(y);
	}
	sort(p+1,p+n+1);
	sort(temp.begin(),temp.end());
	temp.erase(unique(temp.begin(),temp.end()),temp.end());
	build(1,1,n);
	F(int i=1;i<=n;i++)
	{
		a[i]=lower_bound(temp.begin(),temp.end(),p[i].second)-temp.begin()+1;
		update_min(1,1,a[i]-1,a[i]);
		update_point(1,a[i]);
	}
	cout<<ans<<'\n';
	return 0;//完结撒花！
}
```
