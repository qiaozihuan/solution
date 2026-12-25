### 题意简述

给定一棵 $n$ 个节点的有根树，定义 $N(w,d)$（$w$ 为树的顶点，$d$ 为非负整数） 为以 $w$ 为根的子树中，到 $w$ 距离不超过 $d$ 的点构成的集合。

共 $m$ 次询问，每次给出 $w,d$，问有多少个 $(w',d')$ 满足 $N(w',d')\subseteq N(w,d)$。

### 题目分析

~~Ynoi 的 Easy Round 好像真的简单一点，但是线段树合并死活卡不过去……还是扫描线好用~~

对于询问，我们考虑对每个 $w'$ 计算合法的 $d$ 的个数并求和~~直接暴力显然会炸~~。注意到 $w'\in N(w',d')$，且有 $N(w',d')\subseteq N(w,d)$，因此有 $w'\in N(w,d)$。

为了方便，下文记 $d_x$ 为树中结点 $x$ 的深度，$mx_x$ 为 $x$ 子树结点中的最大深度，且二者都可以用一遍 $O(n)$ 的 DFS 简单求出。对于 $N(w,d)$ 中的 $w'$，我们可以得知满足条件的 $d'$ 实际上是 $0,1,\cdots,\min(d_w+d-d_{w'},mx_{w'}-d_{w'})$。原因很简单，如果 $w'$ 的子树整个包含在 $N(w,d)$ 中，最大的 $d'$ 是 $mx_{w'}-d_{w'}$；否则因为 $N(w,d)$ 最深只到深度为 $d_w+d$ 这一层，因此最大的 $d'$ 为 $d_w+d-d_{w'}$。综上所述，我们求的答案就是：

$$\sum_{w'\in N(w,d)}(\min(d_w+d,mx_{w'})-d_{w'}+1)$$

~~之前写的线段树合并做法放在[剪贴板](https://www.luogu.com.cn/paste/5az9mprw)里了，感兴趣可以看看~~

注意到 $N(w,d)$ 其实就是 $w$ 子树内深度在 $d_w\sim d_w+d$ 范围内的结点集合。那么对于上式 $\min$ 外面的部分，只需要在 DFN 序上 $w$ 子树内那一段统计深度合法的节点的个数与其深度之和两个值就行了。跑扫描线即可。

对于 $\min$ 里面的部分，其实是将 $w'$ 分成了 $mx_{w'}>d_w+d$ 和 $mx_{w'}\le d_w+d$ 两部分。看起来既有 $mx_{w'}$ 的限制又有 $w'\in N(w,d)$ 的 $d_{w'}$ 限制，处理起来貌似会比较棘手，但分析一下就会发现当 $mx_{w'}\le d_w+d$ 时，由于 $d_{w'}\le mx_{w'}$，自动保证了 $w'\in N(w,d)$；而剩下那部分只需要求对应 $w'$ 的个数，同样不需要 $d_{w'}$ 的限制。所以我们只需要把 $d_{w'}$ 换成 $mx_{w'}$ 再跑扫描线统计即可。总时间复杂度 $O(n+q\log n)$。

### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,x,y,z,fa[1000010],d[1000010],mx[1000010],num,dfn[1000010],rk[1000010],sz[1000010],c[2][1000010];
long long ans[1000010],C[2][1000010];
vector<int>E[1000010];
struct query
{
	int l,r,x,kd,id;
	friend bool operator <(query a,query b)
	{
		return a.x<b.x;
	}
}Q[2000010];
template<typename T>inline void rd(T &x)
{
	T f=1;
	x=0;
	register char c=getchar();
	for(;c>'9'||c<'0';c=getchar())
		if(c=='-')
			f=-1;
	for(;c<='9'&&c>='0';c=getchar())
		x=(x<<3)+(x<<1)+c-'0';
	x*=f;
}
template<typename T>inline void wt(T x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>=10)
		wt(x/10);
	putchar(x%10+'0');
}
void dfs(int x)
{
	dfn[x]=++num;
	rk[num]=x;
	sz[x]=1;
	d[x]=d[fa[x]]+1;
	mx[x]=d[x];
	for(int y:E[x])
	{
		dfs(y);
		sz[x]+=sz[y];
		mx[x]=max(mx[x],mx[y]);
	}
}
inline void add(int kd,int x)
{
	for(int i=x;i<=n;i+=i&-i)
		c[kd][i]++,C[kd][i]+=x;
}
inline int ask1(int kd,int x)
{
	int res=0;
	for(;x;x-=x&-x)
		res+=c[kd][x];
	return res;
}
inline long long ask2(int kd,int x)
{
	long long res=0;
	for(;x;x-=x&-x)
		res+=C[kd][x];
	return res;
}
int main()
{
	rd(n),rd(q);
	for(int i=2;i<=n;i++)
	{
		rd(fa[i]);
		E[fa[i]].push_back(i);
	}
	dfs(1);
	for(int i=1;i<=q;i++)
	{
		rd(x),rd(y);
		y=min(y,mx[x]-d[x]);
		Q[i]=query{d[x],d[x]+y,dfn[x]+sz[x]-1,1,i};
		Q[i+q]=query{d[x],d[x]+y,dfn[x]-1,-1,i};
	}
	sort(Q+1,Q+2*q+1);
	int pos=1;
	for(int i=1;i<=n;i++)
	{
		add(0,d[rk[i]]);
		add(1,mx[rk[i]]);
		while(Q[pos].x<=i&&pos<=2*q)
		{
			if(Q[pos].x)
			{
				int a=ask1(0,Q[pos].r)-ask1(0,Q[pos].l-1),c=ask1(1,Q[pos].r)-ask1(1,Q[pos].l-1);
				long long b=ask2(0,Q[pos].r)-ask2(0,Q[pos].l-1),e=ask2(1,Q[pos].r)-ask2(1,Q[pos].l-1);
				ans[Q[pos].id]+=1ll*Q[pos].kd*(1ll*Q[pos].r*(a-c)+e-b+a);
			}
			pos++;
		}
	}
	for(int i=1;i<=q;i++)
		wt(ans[i]),putchar('\n');
	return 0;
}
```
