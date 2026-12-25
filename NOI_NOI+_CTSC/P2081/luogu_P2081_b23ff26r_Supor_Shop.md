做了一个下午终于是做出来了，写一篇题解记录一下。

### Subtask 1 ~ 5

下文记 $w(x,y)$ 表示 $(x,y)$ 这条边的边权。

由于 $m=n-1$，那么这个图肯定就是一棵树了。

因为题目告诉我们每一个点都可以作为起点，因此我们可以联想到**换根 DP**。换根 DP 的写法相信大家已经轻车熟路了。我们先钦定一个根为 $1$，然后进行二次扫描。

- 第一次搜索：记录 $dp_x$ 表示以 $x$ 为起点，终点在以 $x$ 为根的子树中的某一个叶子节点上的路径的长度期望。此时 $x$ 向下走一步可以到达他的儿子节点，那么第一步可供选择的点就有 $son_x$ 个，其中 $son_x$ 表示 $x$ 的儿子个数。假设现在我们确定了 $x$ 的下一个点为 $y$，那么 $y$ 接着往下走的期望长度就是 $dp_y$，再加上 $w(x,y)$ 作为新的代价。因此我们就可以得到转移：

$$dp_x=\sum_{y\in Son(x)}\dfrac{dp_y+w(x,y)}{son_x}$$

- 第二次搜索：记录 $up_x$ 表示以 $x$ 为起点，终点在**以 $x$ 为根的子树之外**的某一个节点上的路径的长度期望。首先我们可以知道 $up_1=0$，然后搜索的时候我们可以利用 $x$ 的 $up$ 值去更新他的儿子 $y$ 的答案。

	对于 $up_y$ 的答案，现在我们确定了起点为 $y$，第二个点是 $x$，此时第三步可以走到 $fa_x$，也可以走到 $x$ 的其他儿子节点一共有 $1+(son_x-1)=son_x$ 种选择，但是要注意根没有父亲节点，因此 $1$ 的下一步只有 $son_x-1$ 种可能。那么我们也不难得到转移：
    
$$up_y = 
\begin{cases}
w(x,y) & x=1 \wedge son_x=1 \\
\dfrac{dp_x\times son_x-dp_y-w(x,y)}{son_x-1}+w(x,y) & x=1\wedge son_x>1 \\
\dfrac{up_x+dp_x\times son_x-dp_y-w(x,y)}{son_x}+w(x,y) & x\not= 1
\end{cases}$$

统计完两种答案之后，我们再对于每一个点 $x$，求出以它为起点的路径长度期望值 $P(x)$。

- 如果 $x=1$，那么 $P(x)=\dfrac{dp_x}{son_x}$。

- 如果 $x\not= 1$，我们就需要考虑向下走和向上走，于是有 $P(x)=\dfrac{up_x+dp_x\times son_x}{son_x+1}$。

求完每一个点的贡献之后，由于开头我们是等概率选择一个起点，因此总的答案就是 $\begin{aligned}\sum _{i=1}^n \dfrac{P(i)}{n}\end{aligned}$。

### Subtask 6 ~ 10

上难度了，是个基环树。。

下文设 $cnt$ 为环的节点个数，$stk_i$ 表示第 $i$ 个环上节点。

我们发现依旧可以考虑求出 $dp$ 和 $up$。我们特别规定环上节点的儿子就是其**相邻的不是环上节点的节点**。那么基环树就相当于将若干个树的根连成一个环形。

于是我们的 $dp_x$ 的求法与上面是完全一致的，只不过是要进行 $cnt$ 次搜索。

而对于 $up_x$，我们只需要求的环上节点的 $up$ 值，就可以根据上面的式子进行类似的递推了（**注意不是完全一致**，需要再根据 $x$ 相邻的点数进行思考，这里不再具体赘述）。

我们发现题目特意把 $cnt$ 搞得很小，这启示我们可以暴力求解。大致可能是个 $O(cnt^2)$。

我们先钦定一个环的遍历方向，对于一个环上节点 $x$，我们发现他的第一步可以是顺时针，也可以是逆时针。记录方向 $T$ 表示顺时针还是逆时针，假设我们现在走到了环上节点 $y$ 时（$y\not= x$），我们有几种情况去讨论：

- 如果按照 $T$ 方向走的下一个节点是 $x$：由于不能走到重复的点（包括起点），此时只能往 $y$ 的子树方向走。

- 如果按照 $T$ 方向走的下一个节点不是 $x$：

	- 继续往 $T$ 方向走到下一个节点上。
    
   - 往 $y$ 的子树方向走。
   
当我们统计 $up_x$ 时，我们可以枚举另一个环上节点 $y$，表示此时朝 $y$ 的子树方向走，即令 $y$ 为转折点。这样的时间复杂度就是 $O(cnt^2)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/5y3jfgnh.png)

我们其实可以找到其中的递推性。设 $f_{i,j,T}$ 表示第一步方向为 $T$，**以 $stk_i$ 为起点，途径 $stk_j$ 的路径中，$stk_j$ 往后走的期望长度**。说得可能有点模糊，我们拿上图举一个例子：找到以 $1$ 为起点，并且**保证经过**了 $3$ 的所有路径，定义随机变量 $p$ 表示这些路径中自 $3$ 开始走到底形成的子路径长度，此时 $f_{1,3,T}$ 就表示 $E(p)$。在上图中，$p$ 只可能是 $dist(3,6)$。

转移的思路在上文已经点到过了，这里直接给出方程：

$$f_{i,j,T} = 
\begin{cases}
dp_{stk_j} & nxt_T(j)=i \\
\dfrac{dp_{stk_j}\times son_{stk_j}+f_{i,nxt_T(j),T}+w(j,nxt_T(j))}{son_{stk_j}+1} & nxt_T(j)\not= i
\end{cases}$$

其中 $nxt_T(j)$ 表示在 $T$ 方向上的 $j$ 的下一个节点。

由于 $f_{i,j,T}$ 和 $f_{i,nxt_T(j),T}$ 有关，因此我们可以先从 $nxt_T(j)=i$ 的 $j$ 开始，以 $T$ 的反方向进行更新。若 $T=0/1$ 分别表示顺时针和逆时针，那最终 $up_x=\dfrac{f_{x,nxt_0(i),0}+f_{x,nxt_1(i),1}}{2}$。这是因为 $x$ 开始是需要选择顺时针或逆时针，每个结果的概率为 $\dfrac{1}{2}$。

这样就可以 $O(cnt^2)$ 求出 $up_x$ 了，然后再套用树的处理方法更新其他节点即可。

最后统计答案依旧是看每个点的相邻点数。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e5+5;
void read(int &x)
{
	x=0;
	short flag=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')	flag=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	x*=flag;
}
int head[MAXN],nxt[MAXN<<1],to[MAXN<<1],val[MAXN<<1],tot;
void add(int x,int y,int z)
{
	to[++tot]=y,val[tot]=z;
	nxt[tot]=head[x];
	head[x]=tot;
}
int vv[MAXN],vis[MAXN],stk[MAXN];
int cnt;
int dfspre(int x,int fa)//找环 
{
	if(vv[x]==1)
	{
		vv[x]=2,stk[++cnt]=x,vis[x]=1;
		return 1;
	}
	vv[x]=1;
	for(int i=head[x];i;i=nxt[i])
	{
		if(i!=((fa-1)^1)+1&&dfspre(to[i],i))
		{
			if(vv[x]!=2)
			{
				stk[++cnt]=x,vis[x]=1;
				return 1;
			}
			return 0;
		}
	}
	return 0;
}
int n,m;
int son[MAXN];
double dp[MAXN],up[MAXN];
void dfs1(int x,int fa)//更新 dp
{
	for(int i=head[x];i;i=nxt[i])
	{
		if(to[i]==fa||vis[to[i]])	continue;
		dfs1(to[i],x);
		son[x]++,dp[x]+=dp[to[i]]+val[i];
	}
	if(son[x])	dp[x]/=son[x];
}
void dfs2(int x,int fa)//更新非环上节点或树上节点的 up 
{
	for(int i=head[x];i;i=nxt[i])
	{
		if(to[i]==fa||vis[to[i]])	continue;
		if(son[x]==1)	up[to[i]]=up[x]+val[i];
		else	up[to[i]]=(dp[x]*son[x]-dp[to[i]]-val[i]+up[x]*(1+vis[x]))/(son[x]-(m<n&&x==1)+(m==n&&vis[x]))+val[i];
		dfs2(to[i],x);
	}
}
unordered_map<int,int> mp[MAXN];//储存 w(x,y) 
int Nxt(int x){ return (x==cnt)?1:(x+1); }
int Pre(int x){ return (x==1)?cnt:(x-1); }
int main()
{
	read(n),read(m);
	for(int i=1;i<=m;i++)
	{
		int x,y,z;
		read(x),read(y),read(z);
		add(x,y,z),add(y,x,z);
	}
	if(m==n-1)
	{
		dfs1(1,0),dfs2(1,0);
		double res=0;
		for(int i=1;i<=n;i++)	res+=(dp[i]*son[i]+up[i])/(son[i]+(i!=1))/n;
		printf("%.5lf",res);
		return 0;
	}
	dfspre(1,0);
	for(int i=1;i<=cnt;i++)
	{
		for(int j=head[stk[i]];j;j=nxt[j])
		{
			if(vis[to[j]])	mp[stk[i]][to[j]]=val[j];
		}
	}
	for(int i=1;i<=cnt;i++)	dfs1(stk[i],0);//先处理 dp
	//下面是求环上节点的 up 
	for(int i=1;i<=cnt;i++)
	{
		int now=Nxt(i);
		up[stk[i]]=dp[stk[now]],now=Nxt(now);
		//f[i][j][T] 的处理可以直接省去数组，只弄一个变量放进去一步步更新 
		while(now!=i)	up[stk[i]]=(dp[stk[now]]*son[stk[now]]+up[stk[i]]+mp[stk[now]][stk[Pre(now)]])/(son[stk[now]]+1),now=Nxt(now);
		up[stk[i]]+=mp[stk[i]][stk[Pre(i)]];//注意最后还有加上 w(i,nxt_i)
	}
	for(int i=1;i<=cnt;i++)
	{
		double sum=0;
		int now=Pre(i);
		//方法同理 
		sum=dp[stk[now]],now=Pre(now);
		while(now!=i)	sum=(dp[stk[now]]*son[stk[now]]+sum+mp[stk[now]][stk[Nxt(now)]])/(son[stk[now]]+1),now=Pre(now);
		sum+=mp[stk[i]][stk[Nxt(i)]],up[stk[i]]+=sum,up[stk[i]]/=2;
	}
	for(int i=1;i<=cnt;i++)	dfs2(stk[i],0);//再处理其他点的 up 
	double res=0;
	for(int i=1;i<=n;i++)	res+=(dp[i]*son[i]+up[i]*(1+vis[i]))/(son[i]+1+vis[i])/n;//统计答案 
	printf("%.5lf",res);
	return 0;
}
```
