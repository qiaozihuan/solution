鸣谢：@xzy_AK_IOI 巨佬的题解

---

我们需要**将区间加不同值转化为维护关于“操作次数的线性表达式”的 $\gcd$**。

对于位置 $i$，它有一个固定的增量系数 $b_i$。假设到目前为止，位置 $i$ 一共被操作了 $x$ 次（即有多少次操作 $1$ 覆盖了它），那么当前的实际值就是：

$$
a_i + x \cdot b_i
$$

我们把它写成 $k_i x + a_i$ 的形式，其中 $k_i = b_i$，$a_i$ 是初始的 $a_i$。

假设有两个这样的表达式：

$$
f_1 = k_1 x + a_1,f_2 = k_2 x + a_2
$$

我们想求 $\gcd(f_1, f_2)$。因为 $x$ 是整数，我们可以用**辗转相除法**处理多项式。

回忆整数的辗转相除：$\gcd(p,q) = \gcd(q, p \bmod q)$。  
这里同样，我们可以把 $f_1$ 取余 $f_2$（把 $x$ 当成变量，这里先假设其相同，做带余除法）：

于是：

$$
\gcd(k_1 \times x+a_1,k_2 \times x+a_2)=\gcd(k_2 \times x+a_2,k_1 \bmod k_2 \times x+(a_1- \left\lfloor\dfrac{k_1}{k_2}\right\rfloor \times a_2))
$$

重复这个过程，直到某个表达式的 $k=0$，变成纯常数。例如当 $k_2=0$ 时，$f_2=a_2$ 是常数，那么：
$\gcd(f_1,f_2)$ 的结果就可以表示为 $\gcd(k_1 x + a_1,a_2)$。

也就是说，**任意两个这种一次式取 $\gcd$，结果都可以写成“一个一次式与一个常数的 $\gcd$”**。

因为 $\gcd$ 满足结合律，所以我们可以把多个位置的表达式两两合并，最终整个区间的 $\gcd$ 也能写成 $\gcd(kx + a,c)$ 的形式。

合并两个三元组 $(k_1, a_1, c_1)$ 和 $(k_2, a_2, c_2)$（分别代表 $\gcd(k_1 x + a_1, c_1)$ 和 $\gcd(k_2 x + a_2, c_2)$）时：

- 先把两个一次式 $k_1 x + a_1$ 和 $k_2 x + a_2$ 合并成 $(k, a, c')$
- 最终常数项 $c$ 需要包含之前的常数和新的常数：$c = \gcd(c', c_1, c_2)$

---

对线段树的每个节点，我们存下该节点对应区间的合并结果 $(k, a, c)$，以及一个懒标记 `tag`，表示该区间所有位置整体被操作过的次数（即 $x$ 增加了多少）。

当我们对一个区间执行操作 $1$（区间加）时：

- 当前区间内所有位置的 $x$ 增加 $1$
- 对于节点上已经合并好的表达式 $\gcd(kx + a, c)$，$x$ 变成 $x+1$ 后：
  
  $$
  \gcd(k(x+1) + a, c) = \gcd(kx + (a+k),c)
  $$
  
  所以只需要把 $a$ 加上 $k$，并给 `tag` 加 $1$。这样就能保证合并任意两个表达式时 $x$ 是相同的，实际上都是 $0$，下文也会再提及。

这样，每个节点内维护的表达式总是基于“当前节点内所有位置的操作次数相同”这一假设。由于操作是区间加，我们只需要在修改时打标记，查询时把标记下传（`pushdown`），保证子节点和父节点的 $x$ 同步。

查询一个区间 $[l,r]$ 时，我们在线段树上找到对应节点（或合并多个节点），得到一个三元组 $(k, a, c)$。由于此时所有标记都已经下传，我们可以认为 $x=0$（标记已经转化为 $a$ 的增加量），因此答案就是：$\gcd(a,c)$。

---

需要注意的是，最终答案可能为负，要取绝对值。因为上文中两个线性表达式合并时出现了减法，或引进负号，而符号并不影响 $\gcd$。

时间复杂度 $O(n \log n \log V)$。

---

:::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define lson ls(id),l,mid
#define rson rs(id),mid+1,r
using namespace std;
const int N=7e5+5;
int n,q,a[N],b[N],tag[N<<2];
struct Node
{
	int k,a,c;//k=b[i],a=a[i],gcd(k*x+a,c)
	bool operator==(const Node &t)const{return k==t.k&&a==t.a&&c==t.c;}
}tr[N<<2];
int gcd(int a,int b){return b?gcd(b,a%b):a;}
Node egcd(int k1,int a1,int k2,int a2)
{
	if(!k2) return (Node){k1,a1,a2};
	return egcd(k2,a2,k1%k2,a1-(k1/k2)*a2);
}
inline Node merge(Node p,Node q)
{
	int k1=p.k, a1=p.a, c1=p.c, k2=q.k, a2=q.a, c2=q.c;
	Node tmp=egcd(k1,a1,k2,a2);
	tmp.c=gcd(tmp.c,gcd(c1,c2));
	return tmp;
}
inline void pushup(int id)
{
	tr[id]=merge(tr[ls(id)],tr[rs(id)]);
}
inline void pushdown(int id)
{
	tr[ls(id)].a+=tag[id]*tr[ls(id)].k,tag[ls(id)]+=tag[id];
	tr[rs(id)].a+=tag[id]*tr[rs(id)].k,tag[rs(id)]+=tag[id];
	tag[id]=0;
}
void build(int id,int l,int r)
{
	tag[id]=0;
	if(l==r)
	{
		tr[id]=(Node){b[l],a[l],0};
		return;
	}
	int mid=l+r>>1;
	build(lson),build(rson);
	pushup(id);
}
void upt(int id,int l,int r,int x,int y)
{
	if(x<=l&&r<=y)
	{
		tr[id].a+=tr[id].k,tag[id]++;
		return;
	}
	pushdown(id);
	int mid=l+r>>1;
	if(mid>=x) upt(lson,x,y);
	if(mid<y) upt(rson,x,y);
	pushup(id);
}
Node qry(int id,int l,int r,int x,int y)
{
	if(x<=l&&r<=y) return tr[id];
	pushdown(id);
	int mid=l+r>>1;Node res=(Node){-1,-1,-1};
	if(mid>=x) res=qry(lson,x,y);
	if(mid<y)
	{
		if(res==(Node){-1,-1,-1}) res=qry(rson,x,y);
		else res=merge(res,qry(rson,x,y));
	}
	return res;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);

	int CSN,op,l,r;cin>>CSN;
	while(CSN--)
	{
		cin>>n>>q;
		for(int i=1;i<=n;i++) cin>>a[i];
		for(int i=1;i<=n;i++) cin>>b[i];
		build(1,1,n);
		while(q--)
		{
			cin>>op>>l>>r;
			if(op&1) upt(1,1,n,l,r);
			else
			{
				Node tmp=qry(1,1,n,l,r);
				cout<<labs(gcd(tmp.a,tmp.c))<<'\n';
			}
		}
	}
	return 0;
}
```
:::
