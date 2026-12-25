贡献了 $40$ 次提交记录终于过了，感谢很多人对我的指导。

首先有一个直接维护的做法，直接维护区间前缀最大值之和。

但是这样的话 `pushup` 和 `pushdown` 是 $O(\log n)$ 的。

故总复杂度是 $O(n \log^2 n)$，在随机数据下可以通过，但是本题只能得到 $20$ 的高分。

注意到题目中还有许多隐藏条件，比如没有强制在线，加前缀最大值是全局操作。

令 $\displaystyle d_i=\max _{j=1}^{i} a_j$，$t$ 为当前时刻，样例是这样的：

| $t$ | $d_1$ | $d_2$ | $d_3$ | $d_4$ | $d_5$ |
| :-: | :---: | :---: | :---: | :---: | :---: |
| $1$ |  $0$  |  $0$  |  $4$  |  $4$  |  $4$  |
| $2$ |  $2$  |  $2$  |  $4$  |  $4$  |  $4$  |
| $3$ |  $2$  |  $4$  |  $4$  |  $4$  |  $4$  |
| $4$ |  $4$  |  $4$  |  $4$  |  $4$  |  $4$  |
| $5$ |  $4$  |  $4$  |  $5$  |  $5$  |  $5$  |
| $6$ |  $2$  |  $4$  |  $5$  |  $5$  |  $5$  |

看不出来有啥特点？我们把它转过来：

|  $t$  | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: |
| $d_1$ | $0$ | $2$ | $2$ | $4$ | $4$ | $2$ |
| $d_2$ | $0$ | $2$ | $4$ | $4$ | $4$ | $4$ |
| $d_3$ | $4$ | $4$ | $4$ | $4$ | $5$ | $5$ |
| $d_4$ | $4$ | $4$ | $4$ | $4$ | $5$ | $5$ |
| $d_5$ | $4$ | $4$ | $4$ | $4$ | $5$ | $5$ |

加上这个表：

|  $t$  | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: |
| $a_1$ | $0$ | $2$ | $2$ | $4$ | $4$ | $2$ |
| $a_2$ | $0$ | $0$ | $4$ | $4$ | $4$ | $4$ |
| $a_3$ | $4$ | $4$ | $4$ | $4$ | $5$ | $5$ |
| $a_4$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $a_5$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |

把所有询问记为三元组 $(x,y,t)$，其中 $x,y$ 为题目所给，$t$ 为询问时刻。
发现操作 $(x,y,t)$ 结果只会被 $x' \le x$ 并且 $t' \le t$ 的操作 $(x',y',t')$ 所影响。所以离线处理，把询问按 $x$ 为第一关键字，$t$ 为第二关键字的顺序处理。也就是说对于某次询问，只用考虑之前处理的操作是否有 $t' \le t$。
因为当 $a_x \gets y$ 时，直到下次对 $a_x$ 赋值之前都有 $a_x=y$。

所以单点赋值在时间维上构成了区间赋值，对于序列 $\{ d_m \}$ 则在时间维上构成区间取 $\max$。

如果转换时间维与序列维，对序列维上进行扫描线，用吉司机线段树 $O(m \log m)$ 维护 $d_i$ 在所有时刻下的值。我们的第 $t$ 次询问本质上是时刻 $1$ 到时刻 $x$ 的所有的 $\displaystyle \sum_{i=1}^{t}d_i$ 之和。即时刻 $x$ 时的 $\{ d_m \}$ 历史版本的前缀和。

关于线段树如何维护历史和，我也是现学，所以可能讲不清，大家看看 [SMQY\_2 在 10637 写的题解](https://www.luogu.com.cn/article/u6ipnawv)，讲的非常好。即将历史和转换为矩阵去做。

然后本题有点卡常。手写 `min` 和 `max`、快读不考虑负数、简单函数加上 `inline` 会快一点。

时间复杂度是 $O(m \log m)$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
#define rd read() 
#define gc pa == pb && (pb = (pa = buf) + fread(buf, 1, 100000, stdin), pa == pb) ? EOF : *pa++
#define max(x,y) (x>y?x:y)
#define min(x,y) (x<y?x:y)
static char buf[100000], * pa(buf), * pb(buf);
using namespace std;
inline int read()
{
	unsigned register int x=0,s=gc;
	while(s<48||s>57)s=gc;
	while(s>=48&&s<=57)x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
int m,n;
int minn[N<<2],cmin[N<<2],ans[N];
struct rag{int tag1,tag2,tag3;}tak[N<<2],tar[N<<2];
struct lxl{int mint,sumv,sump;}tr[N<<2];
struct node{int x,y,id;}q[N];
bool operator <(const node &p1,const node &p2){return p1.x<p2.x||(p1.x==p2.x&&p1.id<p2.id);}
inline lxl mul(const lxl &a,const rag &b){return {a.mint,a.mint*b.tag1+a.sumv,a.mint*b.tag3+a.sumv*b.tag2+a.sump};}
inline rag mul(const rag &a,const rag &b){return {b.tag1+a.tag1,b.tag2+a.tag2,b.tag3+a.tag1*b.tag2+a.tag3};}
bool cektag(int id){return tak[id].tag1||tak[id].tag2||tak[id].tag3||tar[id].tag1||tar[id].tag2||tar[id].tag3;}
const rag tag={0,1};
inline void pushdown(int id)
{
	if(cektag(id))
	{
		int l=id<<1,r=id<<1|1;
		if(minn[l]<minn[id])
		{
			tr[l]=mul(tr[l],tak[id]);
			tak[l]=mul(tak[l],tak[id]);
			tar[l]=mul(tar[l],tar[id]);
			minn[l]=minn[id];
		}
		else
		{ 
			tr[l]=mul(tr[l],tar[id]);
			tak[l]=mul(tak[l],tar[id]);
			tar[l]=mul(tar[l],tar[id]);
		}
		if(minn[r]<minn[id])
		{
			tr[r]=mul(tr[r],tak[id]);
			tak[r]=mul(tak[r],tak[id]);
			tar[r]=mul(tar[r],tar[id]);
			minn[r]=minn[id];
		}
		else 
		{
			tr[r]=mul(tr[r],tar[id]);
			tak[r]=mul(tak[r],tar[id]);
			tar[r]=mul(tar[r],tar[id]);
		}
		tak[id]={0,0,0};tar[id]={0,0,0};
	}
}
inline void pushup(int id)
{
	int l=id<<1,r=id<<1|1;
	tr[id].sumv=tr[l].sumv+tr[r].sumv;
	tr[id].sump=tr[l].sump+tr[r].sump;
	if(minn[l]<minn[r])
	{
		minn[id]=minn[l];
		cmin[id]=min(cmin[l],minn[r]);
		tr[id].mint=tr[l].mint;
		return;
	}  
	if(minn[l]>minn[r])
	{
		minn[id]=minn[r];
		cmin[id]=min(cmin[r],minn[l]);
		tr[id].mint=tr[r].mint;
		return;
	} 
	minn[id]=minn[l];
	cmin[id]=min(cmin[l],cmin[r]);
	tr[id].mint=tr[l].mint+tr[r].mint;
}
void build(int id,int l,int r)
{
	cmin[id]=INT_MAX;
	tr[id].mint=r-l+1;
	if(l==r)return;
	int mid=l+r>>1;
	build(id<<1,l,mid);
	build(id<<1|1,mid+1,r);
}
void add(int id,int l,int r,int x,int y,int v)
{
	if(v<=minn[id])return;
	if(x<=l&&r<=y&&v<cmin[id])
	{
		tr[id]=mul(tr[id],{v-minn[id],0,0});
		tak[id]=mul(tak[id],{v-minn[id],0,0});
		minn[id]=v;
		return;
	}
	int mid=l+r>>1;
	pushdown(id);
	if(x<=mid)add(id<<1,l,mid,x,y,v);
	if(y>mid)add(id<<1|1,mid+1,r,x,y,v);
	pushup(id);
}
inline int ask(int id,int l,int r,int y)
{
	if(r<=y)return tr[id].sump;
	pushdown(id);
	int mid=l+r>>1,sum=ask(id<<1,l,mid,y);
	if(y>mid)sum+=ask(id<<1|1,mid+1,r,y);
	return sum;
}
void copy()
{
	tr[1]=mul(tr[1],tag);
	tak[1]=mul(tak[1],tag);
	tar[1]=mul(tar[1],tag);
}
/*int ask2(int id,int l,int r,int x,int y)
{
	if(x<=l&&r<=y)return tr[id].sumv;
	pushdown(id);
	int mid=l+r>>1,sum=0;
	if(x<=mid)sum+=ask(id<<1,l,mid,x,y);
	if(y>mid)sum+=ask(id<<1|1,mid+1,r,x,y);
	return sum;
}
void copy2(int id,int l,int r)
{
	if(l==r)
	{
		tr[id].sump+=tr[id].sumv;
		return;
	}
	int mid=l+r>>1;
	pushdown(id);
	copy2(id<<1,l,mid);
	copy2(id<<1|1,mid+1,r);
	pushup(id);
}*/
signed main()
{
	n=rd,m=rd,build(1,1,m);
	for(register int i=1;i<=m;i++)q[i]={rd,rd,i};
	sort(q+1,q+m+1);int p=1;
	for(register int i=1;i<=n;i++)
	{
		int p2=p;
		while(q[p].x==i)
		{
			if(q[p+1].x==i)add(1,1,m,q[p].id,q[p+1].id-1,q[p].y);
			else add(1,1,m,q[p].id,m,q[p].y);
			p++;
		}
		//copy2(1,1,m)
		copy();
		while(p2<p)
		{
			ans[q[p2].id]=ask(1,1,m,q[p2].id);
			p2++;
		}
		/*for(int j=1;j<=m;j++)
		{
			cout<<ask(1,1,m,j,j)<<' ';
		}*/
		//cout<<'\n';
		/*for(int j=1;j<=m;j++)
		{
			cout<<ask2(1,1,m,j,j)<<' ';
		}*/
		//cout<<'\n';
	}
	for(int i=1;i<=m;i++)cout<<ans[i]<<'\n';
	return 0;
}

```

话说这题做法是不是与[这个](https://qoj.ac/download.php?type=solution\&id=9634)算法 $4$ 一样啊。
