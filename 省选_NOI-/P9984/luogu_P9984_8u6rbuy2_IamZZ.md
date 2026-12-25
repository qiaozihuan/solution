**P组练习总结#8**

**Benq** 出的图论题，本来看着 **Benq** 的名字下意识想跑（不是），仔细想想，好像还可以做~~实际上是第一第三题不可能自己想出来才来的~~。

stO **Benq** Orz

### 题目大意

Bessie 正在学图论！

给你一个 $n(n\leq2\times10^5)$ 个点的联通图，由 $m(n-1\leq m\leq4\times10^5)$ 条无向边连接，标号 $1\dots m$。

现在我们进行 $n$ 次操作，第 $i$ 次操作一开始有一个点集 $S$，点集一开始只有 $i$。

现在从所有一个端点在点集中而另一个不在的边中找到编号最小的 $e$ 号边，把 $e$ 在 $S$ 外的端点加入 $S$。

同时，我们记录一个值 $h_i$，初始为 0，$h_i=h_i\times10+e$，$h_i$ 对 $10^9+7$ 取模。

重复这个过程一直到所有的点都加入了 $S$。最后对于每个 $i$，输出最终的 $h_i$。

### 解题思路（部分分）

从部分分开始想，先想出关键的一些性质和条件。

首先，把选择的边连起来，最后的图应满足什么性质？是一棵树。

对于每一个 $i$，最后选择的边应该全部是相同的，也就是说，这棵树的形态对于每一个 $i$ 是一样的。

而且，这棵树是这个图的最小生成树（设边长等于编号）！

因为，这个过程，不就是最小生成树算法 Prim？那建出来的树自然是 MST 啦。

哇，这个性质很美妙，一下子我们可以快速确定最后这棵树有哪些边了。

朴素的方法已经出来了，我们对于每个点跑一遍 Prim 算法，正常的 Prim 复杂度 $\Theta(n^2)$，优化后 $\Theta(n\log_2n)$，加上枚举点，总复杂度 $\Theta(n^2\log_2n)$。

就暴力来说，这也不够优秀，部分分都没有骗完，而且对于正解帮助不大。

我们思考的时候不应该仅仅局限在 Prim，不然就被出题人局限了，除了 Prim，大多数人可能更熟悉 Kruskal，它同样可以建 MST。

我们考虑 Kruskal 的过程中，每一个点的答案：

假设现在我们要加入 $(a_i,b_i)$ 这一条边，对于 $a_i$ 目前所在的连通块，里面的任何一个点肯定会先遍历完这个连通块，因为这里面的边都比 $(a_i,b_i)$ 小。

然后跨过 $(a_i,b_i)$ 到达 $b_i$，从 $b_i$ 开始遍历 $b_i$ 的连通块，因为这边的边也是先前加进来的，应该先跑一遍。

从 $b_i$ 开始遍历……这不就是当前 $b_i$ 的答案吗？

是的！我们设 $s_i$ 为 $i$ 连通块的大小，对于每一个属于 $a_i$ 连通块的点 $p$，$h_p=(10h_p+i)\times10^{s_{b_i}-1}+h_{b_i}$，注意是 $s_{b_i}-1$，因为边数比点数少一。

对于 $b_i$ 连通块内的点，答案处理方式类似的。随着我们不断加边，我们也处理了每一个点的答案。

时间复杂度 $\Theta(n^2+m\alpha(n))$，可通过更多的测试点。

### 参考代码（部分分）

看看代码？想到这一步了，正解已经呼之欲出了！

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,d=1e9+7;
int n,m,x,y,c,f[N],_x,_y,a,b,g[N]={1},h[N],s[N];
struct edge
{
	int t,e,h;
}e[N<<1];
void add(int u,int v)
{
	++c;
	e[c].t=v;
	e[c].e=e[u].h;
	e[u].h=c;
	return ;
}
int find(int p)//kruskal 判断是否连通
{
	if(f[p]^p)
	  f[p]=find(f[p]);
	return f[p];
}
void modify(int p,int fa,int w,int v,int l)
{
	int i;
	h[p]=(10ll*h[p]%d+w)%d;//一定是先经过i号边
	h[p]=(1ll*h[p]*l%d+v)%d;//加入对面端点的答案
	for(i=e[p].h;i;i=e[i].e)
	{
		if(e[i].t==fa)
		  continue;
		modify(e[i].t,p,w,v,l);
	}
	return ;
}
int main()
{
	int i;
	scanf("%d%d",&n,&m);
	for(i=1;i<=n;++i)
	  f[i]=i,g[i]=10ll*g[i-1]%d,s[i]=1;//处理了10的阶乘
	for(i=1;i<=m;++i)
	{
		scanf("%d%d",&x,&y);
		_x=find(x);
		_y=find(y);
		if(_x==_y)//基本kruskal
		  continue;
		a=h[x],b=h[y];//因为可能中途被更改，要记下来
		modify(y,0,i,a,g[s[_x]-1]);
		modify(x,0,i,b,g[s[_y]-1]);
		add(x,y),add(y,x);//选取了就连上边
		f[_y]=_x;//并查集同步
		s[_x]=s[_x]+s[_y];
	}
	for(i=1;i<=n;++i)
	  printf("%d\n",h[i]);
	return 0;
}
```

### 解题思路（正解）

基本的思路已经有了，处理的方式也比较优秀了。

瓶颈在于，我们仍然需要遍历两个连通块来更新答案，会使复杂度无法支持。

合并两个连通块？合并……合并，启发式合并！

没错，我们考虑用启发式合并来解决合并问题，可以把 $\Theta(n)$ 的遍历复杂度降到均摊 $\Theta(\log_2n)$。

我们发现，对于一条边一侧的连通块，答案的处理是一样的，这提示我们应该要用**懒标记**来解决这个问题。

可是，一个懒标记只能记录整个连通块的信息，而两个即将合并的连通块，处理方式却不一样。合并了之后，答案不会算错吗？

这就要体现这道题的一个性质了，答案处理的过程，是有可逆的！

我们先把集合内的元素用 vector 记下来，把较小的那个集合的懒标记下发，并将答案更新。

这时，我们可以对这些答案用合并后的懒标记**逆处理**一下，这样，当懒标记下发的时候，相当于被这次操作抵消了，我们仍然保留了正确的答案。

之后的启发式合并把小的并入大的就好啦。

具体的实现可以参考代码，时间复杂度 $\Theta(n\log_2n+m\alpha(n))$，完结撒花(●'◡'●)！

### 参考代码（正解）

注释尽量多打了，应该可以看懂吧(¬_¬ )？

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,d=1e9+7;
int n,m,x,y,f[N],_x,_y,a,b,g[N]={1},h[N],tz[N],dz[N],ig[N]={1},iv,o;//两个懒标记，tz[i]表示当前连通块要乘的值，dz[i]表示加的值
vector<int>p[N];
int find(int p)
{
	if(f[p]^p)
	  f[p]=find(f[p]);
	return f[p];
}
int quickpow(int b,int p)
{
	int w=1;
	while(p)
	{
		if(p&1)
		  w=1ll*w*b%d;
		b=1ll*b*b%d;
		p=p>>1;
	}
	return w;
}
int main()
{
	int i,j;
	scanf("%d%d",&n,&m);
	iv=quickpow(10,d-2);
	for(i=1;i<=n;++i)
	{
		tz[i]=1,f[i]=i;//乘法懒标记先设为1
		g[i]=10ll*g[i-1]%d,ig[i]=1ll*ig[i-1]*iv%d;//10的阶乘和10的逆元的阶乘
		p[i].push_back(i);//扔进vector
	}
	for(i=1;i<=m;++i)
	{
		scanf("%d%d",&x,&y);
		_x=find(x);
		_y=find(y);
		if(_x==_y)
		  continue;
		if(p[_x].size()<p[_y].size())//启发式合并比大小
		  swap(_x,_y),swap(x,y);//交换为x大y小
		a=(1ll*h[x]*tz[_x]%d+dz[_x])%d;//a是x给y的答案贡献
        b=(1ll*h[y]*tz[_y]%d+dz[_y])%d;//b是y给x的答案贡献
		a=(a+1ll*i*g[p[_x].size()-1]%d)%d;//别忘了这一条边的贡献
        b=(b+1ll*i*g[p[_y].size()-1]%d)%d;
        //懒标记打在并查集根上
		tz[_x]=1ll*tz[_x]*g[p[_y].size()]%d;//处理新的连通块的懒标记，乘法先来
		dz[_x]=(1ll*dz[_x]*g[p[_y].size()]%d+b)%d;//加法先乘后加
		for(j=0;j<p[_y].size();++j)
		{
			o=p[_y][j];
			h[o]=(1ll*h[o]*tz[_y]%d+dz[_y])%d;//懒标记下发
			h[o]=(1ll*h[o]*g[p[_x].size()]%d+a)%d;//把x的贡献拿来
			h[o]=1ll*(h[o]-dz[_x]+d)*ig[p[_x].size()+p[_y].size()-1]%d;//逆处理，先减再除（乘逆元）
		}
		for(j=0;j<p[_y].size();++j)
		  p[_x].push_back(p[_y][j]);//更新连通块，y加入x
		f[_y]=_x;//并查集更新
	}
	for(i=1;i<=n;++i)
	  printf("%d\n",(1ll*h[i]*tz[find(i)]%d+dz[find(i)])%d);//懒标记下发后的答案
	return 0;
}
```
