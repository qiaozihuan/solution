## 详细揭秘：如何实现 $O(n\log n)$ 的 Garsia-Wachs 算法（不限制值域情况下复杂度依然正确）

首先，我们通过查阅其他题解知道了 Garsia-Wachs 算法的正确性证明和操作方法，以下简述一遍操作方法：令 $a_0=a_{n+1}=\inf$，重复下列操作直到序列只有一个元素：找到最小的下标 $k$ 使得 $a_{k-1}\le a_{k+1}$，合并 $a_{k-1}$ 和 $a_k$ 为权值 $v$，将 $v$ 计入答案并将其插入到其前侧最后一个大于等于其的数之后。

下面是一个朴素实现，已经可以通过本题。

```cpp
#include<cstdio>
#include<vector>
const int N=40007;
std::vector<int> a;
int main()
{
	int n;scanf("%d",&n);
	a.push_back(1e9);
	for(int i=1,x;i<=n;++i)
		scanf("%d",&x),a.push_back(x);
	a.push_back(1e9);
	long long ans=0;
	while(a.size()>3)
	{
		int k=1;while(a[k-1]>a[k+1])++k;
		int x=a[k-1],y=a[k];ans+=x+y;
		a.erase(a.begin()+k-1,a.begin()+k+1);
		int p=k-2;while(a[p]<x+y)--p;
		a.insert(a.begin()+p+1,x+y);
	}
	printf("%lld",ans);
	return 0;
}
```

接下来我们考虑优化该实现，注意到我们需要优化的 $O(n^2)$ 瓶颈分别位于寻找最小 $a_{k-1}\le a_{k+1}$ 和寻找插入位置，我们先考虑优化寻找插入位置。运用你聪慧的信息学头脑，即可注意到可以用分别维护奇偶下标位置的两棵平衡树来维护 $a_k$ 及其之前的位置[1]，这是由于在其前侧都不满足 $a_{k-1}\le a_{k+1}$，故奇偶位置分别构成递减序列，因此可以在平衡树上查询最后一个比 $v$ 大的数，并取两个位置中较大的一个作为真正要插入的位置。

接下来，我们可以简单的从前到后依次加入元素，如果最新加入的元素 $a_z$ 满足 $a_{z-2}\le a_z$，则反复合并前两个元素直至不满足条件。

**但是，此时我们还有一个重要的问题需要解决**，当我们新插入元素时，可能在前面引入了一些“不满足对”，接下来我们考虑以 `dfs` 的办法处理这一问题：

$\cdots\ \ A_1\ \ B_1\ \ A_2\ \ B_2\ | \ C\ \ A_3\ \ B_3\ \ \cdots$


假如我们的 $C$ 元素插入在了 $B_2$ 后面一位的位置，那么我们考虑有哪些对会不满足条件。注意到分隔号前面和后面各自都满足条件，故只需考虑分隔符两侧的，但是我们又有 $B_2\ge C>A_3$，这是因为 $B_2$ 是最靠右的比 $C$ 大的。并且我们在接下来的操作中要么将 $A_2$ 和 $B_2$ 同时拿走归来 $B_1$，要么将 $A_2$ 和 $B_2$ 的和放入尾端，那么这样 $C$ 前面的值一直不降，故而接下来处理过程中一定一直有 $B_2>A_3$。

故只需考虑是否有 $A_2\le C$ 即可，如果满足 $A_2\le C$，那么就对 $A_2$ 和 $B_2$ 递归执行合并插入过程，然后再检查 $A_2\le C$ 的条件即可，这里和 `dfs` 式朴素实现[2]是类似的。

更具体地来说，我们使用两个 `treap` 来实现平衡树，这样更好实现分裂和合并操作（注意最后可能会将一个平衡树中的一段合并进另一个平衡树中）。由于可能会对同一个 $C$ 合并多次前面的部分，前面的长度奇偶性也会发生改变，故而每次判断的时候要根据长度判定需要取 $A$ 数组还是 $B$ 数组的最后一位判定，不过 $C$ 本身并不会参加合并，故而可以直接将其和后部数列同奇偶性的合并，代码中的 $A$ 平衡树维护的是奇数位，$B$ 是偶数位，但代码中 `dfs` 内后半段的 $A2,B2$ 分别指代含有 $C$ 元素的后半段模二同余数列和不含其的后半段模二同余数列。

以下是代码实现。

```cpp
#include<cstdio>
#include<vector>
#include<random>
const int N=100007;
typedef long long ll;
const ll inf=1e18;
std::mt19937 rng(0x66ccff);
int sz[N],ls[N],rs[N],tar[N],vc;
ll mn[N],mx[N],vl[N];
inline int New(ll v)
{
	int p=++vc;sz[p]=1;mn[p]=mx[p]=vl[p]=v;
	ls[p]=rs[p]=0;tar[p]=rng();return p;
}
inline void pull(int x)
{
	sz[x]=sz[ls[x]]+sz[rs[x]]+1;
	mn[x]=rs[x]?mn[rs[x]]:vl[x];
	mx[x]=ls[x]?mx[ls[x]]:vl[x];
}
void splitw(int p,ll w,int&x,int&y)//>=w,<w
{
	if(!p){x=y=0;return;}
	if(w<=vl[p])x=p,splitw(rs[x],w,rs[x],y);
	else y=p,splitw(ls[y],w,x,ls[y]);
	pull(p);
}
void splitsz(int p,int k,int&x,int&y)//<=k,>w
{
	if(!p){x=y=0;return;}
	if(k>sz[ls[p]])x=p,splitsz(rs[x],k-sz[ls[p]]-1,rs[x],y);
	else y=p,splitsz(ls[y],k,x,ls[y]);
	pull(p);
}
int merge(int x,int y)
{
	if(!x||!y)return x|y;
	if(tar[x]<=tar[y])return rs[x]=merge(rs[x],y),pull(x),x;
	return ls[y]=merge(x,ls[y]),pull(y),y;
}
int a[N],Ts;ll ans;
void dfs(int&A,int&B)
{
	int A1,A2,B1,B2,x,y;
	splitsz(A,sz[A]-1,A,x);splitsz(B,sz[B]-1,B,y);
	vl[x]+=vl[y];ans+=vl[x];pull(x);
	splitw(A,vl[x],A1,A2);splitw(B,vl[x],B1,B2);
	
	int aid=sz[A1]*2-2,bid=sz[B1]*2-1,kpos=std::max(aid,bid);
	if(kpos&1)splitsz(A2,sz[B1]-sz[A1],Ts,A2),A1=merge(A1,Ts),B2=merge(x,B2),std::swap(A2,B2);
	else splitsz(B2,sz[A1]-sz[B1]-1,Ts,B2),B1=merge(B1,Ts),A2=merge(x,A2);
	//A2:hav-x,B2:non-x
	
	while(mn[sz[A1]==sz[B1]?A1:B1]<=vl[x])dfs(A1,B1);
	if(sz[A1]!=sz[B1])std::swap(A2,B2);
	A=merge(A1,A2);B=merge(B1,B2);
}
int main()
{
	int n;scanf("%d",&n);
	for(int i=1;i<=n;++i)scanf("%d",a+i);
	int A=New(inf),B=New(inf);
	for(int i=1;i<=n+1;++i)
	{
		int x=New(i<=n?a[i]:inf-1);
		while(mn[sz[A]==sz[B]?A:B]<=vl[x])dfs(A,B);
		if(sz[A]==sz[B])A=merge(A,x);else B=merge(B,x);
	}
	printf("%lld",ans);
	return 0;
}
```

参考文献：

[1]https://oiwiki.org/misc/garsia-wachs/

[2]https://www.cnblogs.com/NINGLONG/p/7624787.html

[3]\(可能是2的较早出处,2014年\)https://blog.csdn.net/acdreamers/article/details/18043897

[4]\(一篇使用dfs实现的题解\)https://www.luogu.com.cn/discuss/835184
