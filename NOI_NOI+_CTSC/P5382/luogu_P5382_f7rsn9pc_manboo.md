解释题意：

$n$ 个点，$m$ 条边的有向图，每个点有已知的的类型（群友）和价值（时间），可以选择 **至少一个** 类型为 $1$ 的点作为起始点，设 $\text{sum}_k$ 表示起始点能到达的所有点中类型为 $k$ 的点的价值和，求 $\frac{\max_{k=2}^n\text{sum}_k}{\text{sum}_1}$ 的最大值。

我们注意到只选择一个起始点一定是最优解之一，证明如下：

首先考虑只选择一个起始点与选择两个起始点进行比较。

设 $a_{1,i}$ 表示选择 $i$ 号点为起始点的 $\text{sum}_1$，$a_{k,i}$ 表示选择 $i$ 号点为起始点的 $\max\limits_{k=2}^n\text{sum}_k$，$j$ 同理。

设 $k_i=\frac{a_{k,i}}{a_{1,i}},k_j=\frac{a_{k,j}}{a_{1,j}},k_{ij}=\frac{a_{k,i}+a_{k,j}}{a_{1,i}+a_{1,j}}$，不妨设 $k_i\ge k_j$。

- 当 $k_i=k_j$ 时，由等比性质可得 $k_i=k_{ij}$。

- 当 $k_i>k_j$ 时，可以得到 $a_{k,i}=k_i\times a_{1,i},a_{k,j}=k_j\times a_{1,j}$。

$$
\begin{aligned}
  k_{i,j}&=\frac{a_{k,i}+a_{k,j}}{a_{1,i}+a_{1,j}}\\
         &=\frac{k_i\times a_{1,i}+k_j\times a_{1,j}}{a_{1,i}+a_{1,j}}\\
         &<\frac{k_i\times a_{1,i}+k_i\times a_{1,j}}{a_{1,i}+a_{1,j}}\\
         &=k_i
\end{aligned}
$$

综上所述，$k_i\geq k_{ij}$。

即，只选择一个起始点比选择两个起始点更优。

同理，选择两个起始点比三个起始点更优。

易得，只选择一个起始点比选择大于等于两个起始点更优。

因此，问题转化为：

$n$ 个点，$m$ 条边的有向图，每个点有已知的的类型（群友）和价值（时间），从类型为 $1$ 的点中选择 **一个** 点作为起始点，设 $\text{sum}_k$ 表示起始点能到达的所有点中类型为 $k$ 的点的价值和，求 $\frac{\max_{k=2}^n\text{sum}_k}{\text{sum}_1}$ 的最大值。

我们只需要枚举类型为 $1$ 的起始点，进行 DFS 搜索下去，用桶数组存储每种类型 $k$ 的 $\text{sum}_k$ ，求出对于当前起始点的 $\frac{\max_{k=2}^n\text{sum}_k}{\text{sum}_1}$，最后取总的最大值 $\max\left(\frac{\max_{k=2}^n\text{sum}_k}{\text{sum}_1}\right)$ 即为答案。

注意，DFS 时可能会遇到环，注意判环。

最坏情况下，对于每个起始点，都要把全图遍历一遍，遍历全部点和边，因此总时间复杂度为 $O((n+m)\times n) \approx4\times 10^7$，太对啦！

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=710;
int n,m,c[N],w[N],sum[N],ans;
//c[i]为i号点的类型（群友），w[i]为i号点的价值（时间），sum[i]为起始点能到达的所有点中类型为i的点的价值和 
bool vis[N];
//vis[i]判断i号点是否走过 
vector<int> st,son[N];
//st存储类型为1的点，即可选择的起始点，son[x]存储所有有向边(x,y)的y值 
void dfs(int x)
{
	sum[c[x]]+=w[x],vis[x]=1;//令当前点x的类型的sum加上当前点x的价值，标记当前点已经走过 
	for(auto y:son[x]) if(!vis[y]) dfs(y);//枚举有向边(x,y)的y值，未走过的继续dfs 
}
int main()
{
	n=read(),m=read();//读入点数和边数 
	for(int i=1;i<=n;i++)
	{
		c[i]=read();//读入类型 
		if(c[i]==1) st.push_back(i);//存入类型为1的点作为起始点备选 
	}
	for(int i=1;i<=n;i++) w[i]=read();//读入价值 
	for(int i=1,x=0,y=0;i<=m;i++)
	{
		x=read(),y=read();
		son[x].push_back(y);//存边 
	}
	for(auto s:st)
	{
		memset(sum,0,sizeof(sum));
		memset(vis,0,sizeof(vis));//记得清空 
		dfs(s);
		int maxn=0;
		for(int i=2;i<=n;i++) maxn=max(maxn,sum[i]);//求出分子max(sum[k]) 
		ans=max(ans,maxn/sum[1]);//分母为sum[1],更新总答案 
	}
	print(ans);//输出总答案 
	return 0
}
```
