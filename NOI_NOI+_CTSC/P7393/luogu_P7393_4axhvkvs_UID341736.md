### 算法一

手玩然后打表输出。

大概能玩到 $n=3$。

### 算法二

考虑钦定 $k$ 为根。

显然 $k$ 必须存在 $1\sim k-1$ 的儿子，否则将 $k$ 换掉会更优。

可以递归解决这些子树，但儿子的数量需要多少呢？

我们依次进行**替换**，假设儿子 $p(p<k)$ 替换 $k$，必须保证替换后权值和**更大**。

因为替换后两个 $p$ 会相邻，所以 $p$ 子树的根我们要换掉。

考虑换成 $p+1$，这样能够在保证不冲突的情况下使得权值和尽量小。

如果存在 $y$ 个 $p$ 儿子，那么可以列出不等式：

$$k+yp<p+y(p+1)$$

解出来 $y>k-p$，至少需要 $k-p+1$ 个儿子。

实际得分 $55$。

### 算法三

感觉这个递归结构很难优化，考虑能否减少儿子数量。

要改变儿子数量就得改变替换成的数。但问题是，改成比 $p$ 小的数不可能比改成 $p+1$ 要优，因为下面至少有两个数会冲突。

但是对于 $p=k-1$ 来说，如果改成了 $k$，**$\boldsymbol k$ 仍旧会在树中出现！**而我们想要的是 $k$ 不出现，所以在这个地方可以进行一个优化。

考虑将 $k-1$ 换成 $k-2$，然后会发现后面的 $k-3$ 又可以换成 $k-1$，回到了与原先相同的情况。这样将第二层 $k-1$ 的子树数量从 $2$ 减少到了 $1$，虽然该子树中第三层每种子树数量均会增加 $1$，但**总体**结点数量会减少。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 1000005
#define For(i,x,y)for(i=x;i<=(y);i++)
#define Down(i,x,y)for(i=x;i>=(y);i--)
struct node
{
	int next,to;
}e[N];
int head[N],g,cnt,k;
inline void add(int u,int v)
{
	e[++g].to=v;
	e[g].next=head[u];
	head[u]=g;
}
void write(int X)
{
	if(X<0)putchar('-'),X=-X;
	if(X>9)write(X/10);
	putchar(X%10|48);
}
int build(int siz,bool now)
{
	if(siz==1)return++cnt;
	int u=++cnt,i;
	int j;
	if(u==1)add(u,build(siz-1,1));
	Down(i,siz-1-(u==1),1)
	For(j,1,siz-i+1+now)add(u,build(i,0));
	return u;
}
int main()
{
//	freopen("C.in","r",stdin);
//	freopen("C.out","w",stdout);
	int i,j,x;
	cin>>k>>x;
	build(k,0);
	write(cnt);
	putchar('\n');
	For(i,1,cnt)
	for(j=head[i];j;j=e[j].next)
	{
		write(i);
		putchar(' ');
		write(e[j].to);
		putchar('\n');
	}
	return 0;
}
```
