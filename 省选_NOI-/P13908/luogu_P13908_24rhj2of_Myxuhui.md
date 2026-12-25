### 看到官方题解居然没有启发式合并的算法？  
故来写一发赛时想到的想法。

题意：给一颗树，边带权，要删 $n-1$ 次边，每次删边会给两边的连通块中的每个点加上边权乘对面连通块大小的权值。

你要确定一种删边顺序，使点权和最大。

以这种删边顺序进行，每次删边后更改一个点的点权，求点权和。

---
根据暴力和一些猜想，可以得到原来的删边方式为**优先删边权最大，编号最小的点**。
#### 具体证明可以参考官方题解，这里不再赘述。
---
删边顺序确定，需要处理出每次删边后左右两边的连通块大小，即可算出增加的权值为：
$$2\times c_i\times |V_R| \times |V_L|$$  
可直接处理复杂度是 $O(n^2)$ 不可接受。

---
考虑经典 trick，**正向删边等于反向加边**：

每次加边把小连通块的加到大的连通块里，则这次加边连接的两个连通块就是我们删边后左右两边的连通块。

预处理出每次删边后**较小的的连通块祖先和较小的点**，每次删边将小的连通块重载(~~这是启发式~~)，让他们指向他们的祖先，并算出连通块大小。

因为每次重载小的连通块至少让连通块的减半，则每个点至多被重载 $\log n$ 次，这样即可在 $O(n \log n)$ 下处理出每次删边后**所有点在的连通块和所有的连通块大小**。

---
再考虑修改点权：

每次删边是给连通块内所有点加上一个权值。

所以可以给连通块记一个标记，存这个连通块偏移量 $a_i$，再记每个点的点权减偏移量的值 $b_i$，每次修改的贡献即为：
$$w-a_x+b_x$$
其中 $w$ 为修改的点权, $x$ 为要修改的点。

同时修改偏移量，每次删边分离连通块将 $a_i$ 传下去即可。

总复杂度为 $O(n \log n)$，**~~比平衡树好写~~**。

# AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
long long rd()//快读不用管 
{
	long long k=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9')
	{
		if(c=='-') f=-1;
		c=getchar();
	} 
	while(c>='0'&&c<='9')
	{
		k=k*10+c-'0';
		c=getchar();
	}
	return k*f;
}
long long n,ans,sum,num;
long long w[1000005],f[1000005],fy[1000005];
long long cz[1000005],opp[1000005];
long long py[1000005],vv[1000005];
vector<int>e[1000005];
struct node
{
	long long l,r,c,id;
}a[1000005];
bool cmp(node x,node y) 
{
	if(x.c==y.c) return x.id<y.id;
	return x.c>y.c;
}
int find(int x)
{
	if(f[x]==x) return x;
	return f[x]=find(f[x]);
}
int smfa,sm;//连通块小的一边的点,和他的祖先
void hb(int x,int y)
{
	sm=y;
	int u=find(x),v=find(y);
	if(w[u]<w[v])//小的和到大的 
		swap(u,v),sm=x;
	smfa=v;
	w[u]+=w[v];//连通块大小 
	f[v]=u;
	w[v]=0;
}
void dfs(int u,int fa,int zx)//重载 
{
	f[u]=zx;//改变他们的祖先 
	num++;//记录连通块大小 
	for(int i=0;i<e[u].size();i++)
	{
		int v=e[u][i];
		if(v!=fa)
		{
			dfs(v,u,zx);
		}
	}
}
int main()
{
	n=rd();
	for(int i=1;i<=n;i++)
		f[i]=i,w[i]=1;
	for(int i=1;i<n;i++)
	{
		a[i].l=rd(),a[i].r=rd(),a[i].c=rd();
		a[i].id=i;
	}
	sort(a+1,a+n+1,cmp);//删边顺序 
	
	for(int i=n-1;i>=1;i--)
	{
		e[a[i].l].push_back(a[i].r);
		e[a[i].r].push_back(a[i].l);
	}//按顺序加 
	for(int i=n-1;i>=1;i--)
	{
		hb(a[i].l,a[i].r);
		fy[i]=smfa;
		cz[i]=sm;//记录每次删边的小的点和他的祖先，opp[i]记录对面的点 
		if(cz[i]==a[i].l)
			opp[i]=a[i].r;
		else
			opp[i]=a[i].l;
	}
	for(int i=1;i<n;i++)
	{
		long long X=rd(),W=rd();
		X=X^ans,W=W^ans;
		num=0;
		e[a[i].l].pop_back();
		e[a[i].r].pop_back();//删边 
		dfs(cz[i],0,fy[i]);//重载 
		int u=fy[i],v=find(opp[i]);
		w[u]=num;//num为重载后小的连通块大小 
		w[v]-=num;
		py[u]=py[v];//py[i]偏移量,vv[i]为实际点权-偏移量 
		py[u]+=a[i].c*w[v];
		py[v]+=a[i].c*w[u];
		ans+=2*a[i].c*w[v]*w[u];
		ans-=py[find(X)]+vv[X];
		ans+=W;
		vv[X]-=py[find(X)]+vv[X]-W;
		sum=sum^ans;
	}
	cout<<sum;
} 
```
马蜂巨丑，勿喷。
