~~24号就打了 $4$ 分，输麻了~~。

Task $1$：二进制枚举，$O(n2^n)$。

特殊性质 $A$：

规定两个点之间有边，当且仅当异或权值 $\lt k=k_1=k_2$。

问题转化为每个连通块内部必须是二分图，可以交换染色方案。

答案为 $2^{cnt}$，$cnt$ 为连通块个数，注意判无解。

采用 Trie 优化建图可以做到 $O(n\log \max a)$。


------------

Task $2 \sim 8$：暴力 dp。

对于这种任意满足，可以排序，观察是否可以转化成相邻满足。

注意到两两不相等，考虑 $a \lt b \lt c$，有 $a \oplus c \gt \min (a \oplus b,b \oplus c)$。

设 $a$ 与 $c$ 最高的不一样 $bit$ 位为 $i$，那么 $a_i=0,c_i=1$。

那么直接讨论 $b$ 这一位，因为 $bit$ 上一定一样，选择 $b_i \oplus 1$ 的那一个就可以让 $bit$ 这一位为 $0$，而 $a_i \oplus c_i=1$。

排序后问题转化为，按顺序将原序列分为满足条件的两个非空子序列，每次在加入最后一个数的时候判断合法。

设 $f_{n,i,j}$ 表示第一个序列结尾是 $a_i$，第二个序列记为是 $a_j$ 的方案数，枚举 $a_{n+1}$ 放哪个序列即可转移到 $f_{n+1,n+1,j}/f_{n+1,i,n+1}$，$O(n^3)$，这个应该放个 $10$ 分的。

注意到我们是按顺序插入的，所以一定有一个序列结尾是 $a_{n}$，只需要知道另一个序列结尾是什么即可。

$f_{i,j,0/1}$ 表示 $a_i$ 在第 $1/2$ 个子序列，另一个子序列的结尾是 $a_j$ 的方案数，分四种情况讨论转移，$O(n^2)$，暴力应该给到 `44` 差不多。


```cpp
const int N=1e4+10,Q=1e9+7;
int n,k1,k2;
int a[N],pos[N],f[N][2],g[N][2];
void mod(int &x,int y){if((x+=y)>=Q) x-=Q;} //(x+y)%mod

signed main()
{
	n=fr(),k1=fr(),k2=fr(); //快读
	for(int i=1;i<=n;i++) a[i]=fr();
	sort(a+1,a+1+n);

	f[0][0]=f[0][1]=g[0][0]=g[0][1]=1;
	for(int i=2;i<=n;i++)
	{
		memcpy(f,g,sizeof f);
		memset(g,0,sizeof g);
		for(int j=0;j<=i;j++)
		{
			if((a[i-1]^a[i])>=k1) mod(g[j][0],f[j][0]);
			if(!j || (a[j]^a[i])>=k2) mod(g[i-1][1],f[j][0]);
			
			if((a[i]^a[i-1])>=k2) mod(g[j][1],f[j][1]);
			if(!j || (a[i]^a[j])>=k1) mod(g[i-1][0],f[j][1]);
		}
	}
	
	int ans=0;
	for(int i=0;i<=n;i++)
		mod(ans,g[i][0]),mod(ans,g[i][1]);
	fw(ans);
	return 0;
}
```

------------

Task $9 \sim 25$：优化 dp。

注意到我们每次只会更新含有 $i-1$ 的状态以及 $[0,i-2]$ 的状态从之前的继承，前者是一个前缀和操作，满足 $a_i \oplus a_j \geq k_1/k_2$，考虑用 Trie 优化这个求和。

第一种操作：

设 $f(now,x,y,d)$ 表示当前在 Trie 树节点 $now$，求所有满足 $a_j \oplus x \geq y$ 的 $j$ 的方案总和，当前考虑到第 $d$ 层，讨论 $x,y$ 在 $d$ 位是 $0/1$，$x \oplus a_j\gt y$ 的方案树直接加入答案，这一部分是子树和，插入节点时跳链维护，相等则继续递归。

每次只会递归相等的，所以是 $O(\log \max a)$ 的。

注意还要特判序列全空的情况，但是最后不能算入答案！

第二种：

继承成功就不管了，不会影响结果，继承失败就是清空 $[0,i-2]$ 的值，但是一个节点最多被清空一次，因为如果某一次继承失败了，这个节点的值会变成 $0$，而每次只会更新 $i-1$，之后也一直是 $0$，所有每次从上次清空完的后一个节点开始清空到 $i-2$，$O(n\log \max a)$。

总复杂度 $O(n\log \max a)$。

以下代码省去快读 `fr` ，快写 `fw` 和头文件。

```cpp
const int N=2e5+10,Q=1e9+7;
int n,k1,k2;
int a[N],pos[N];
void mod(int &x,int y){if((x+=y)>=Q) x-=Q;}

struct Trie
{
	int idx,tr[N*62][2],s[N*62],fa[N*62],lt=0;
	Trie(){idx=0;}
	int ins(int x)
	{
		int now=0;
		for(int i=60;~i;i--)
		{
			int word=(x>>i)&1;
			if(!tr[now][word]) fa[tr[now][word]=++idx]=now;
			now=tr[now][word];
		}
		return now;
	}
	
	void upd(int x,int v)
	{
		v=(v+Q)%Q,x=pos[x];
		while(x) (s[x]+=v)%=Q,x=fa[x];
	}
	
	void clear(int r)
	{
		if(!r) fill(s,s+idx+1,0);
		for(int i=lt+1;i<=r;i++)
			upd(i,-s[pos[i]]);
		lt=r;
	}
	
	int query(int now,int x,int y,int d)
	{
		//x^a[j]>=y;
		if(!~d) return s[now];
		int k=(x>>d)&1;
		if((y>>d)&1) return tr[now][k^1]?query(tr[now][k^1],x,y,d-1):0;
		else return (s[tr[now][k^1]]+(tr[now][k]?query(tr[now][k],x,y,d-1):0))%Q;
	}
}A,B;

signed main()
{
	n=fr(),k1=fr(),k2=fr();
	for(int i=1;i<=n;i++) a[i]=fr();
	sort(a+1,a+1+n);
	for(int i=1;i<=n;i++) pos[i]=A.ins(a[i]),B.ins(a[i]);

	for(int i=2,ety1=1,ety2=1;i<=n;i++)
	{
		int v1=B.query(0,a[i],k1,60)+ety2,v2=A.query(0,a[i],k2,60)+ety1;
		if((a[i-1]^a[i])<k1) A.clear(i-2),ety1=0;
		if((a[i-1]^a[i])<k2) B.clear(i-2),ety2=0;
		A.upd(i-1,v1),B.upd(i-1,v2);
	}
	
	fw((A.s[A.tr[0][0]]+A.s[A.tr[0][1]]+B.s[B.tr[0][0]]+B.s[B.tr[0][1]])%Q);
	return 0;
}
```
