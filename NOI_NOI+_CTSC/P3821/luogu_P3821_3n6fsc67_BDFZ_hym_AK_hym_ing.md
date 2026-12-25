~~第一篇紫题题解欸！~~  
### 题目解~~毒~~：
1. 一共有 $k$ 次操作，要求从点 $s$ 开始，经过 $k$ 次操作后正好到达点 $t$。
2. 每次操作必须前往下一秒没有怪物的房间，且自身血量大于等于这条道路所需的血量。
3. 求出最小所需血量，即在所有能从 $s$ 走到 $t$ 的路径中，找出路径最大边权的最小值。
4. （接下来为**坑点**）以撒与怪物出生在同一个房间，以撒不会受伤。
5. 怪物第 $0$ 秒在输入的第一个数。
6. `'IMP0SSBLE!!'`有引号和 $0$，最好直接复制进去。
### 做法分析
注意到数据范围中 $k$ 较大， 而 $n$ 只有 $50$，那么就可以直接使用**矩阵快速幂**（不会的[来这学](https://oi-wiki.org/math/linear-algebra/matrix/)）了（吗？）。 

由于这里求的是路径最大边权的最小值，而不是以前的路径数量，所以要把 $+,\times$ 矩阵换成 $\min,\max$ 矩阵。  
即做矩阵乘法中的内层与外层，枚举 $i$ 到 $j$ 的中间点 $k$，在找到最小的路径最大边权，而 $i$ 到 $j$ 的最大边权可以取 $i$ 到 $k$ 和 $k$ 到 $j$ 路径最大边权的较大值，所以使用 $\min,\max$ 矩阵。 

所以可以使用邻接矩阵，不能通过的地方直接赋值为正无穷。  
但是本题还有一个怪物的条件（与[P2579 沼泽鳄鱼](https://www.luogu.com.cn/problem/P2579)中的食人鱼类似），再次注意到 $T$，的范围极小，仅为 $2\le T \le4$，所以以 $\operatorname{lcm}(2,3,4)=12$ 为一循环。将 $k$ 拆为 $12\times p+q$，则只需计算出 $(cs_{12})^{p}+cs_{q}$,若 $q$ 为 $0$，则直接计算 $(cs_{12})^{p}$。  

预计复杂度 $O(n^3\log k)$。
### 代码：
码前提示：抄题一时爽，棕名两行泪。  
#### 纯享版：
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long inf=0x3f3f3f3f3f3f3f3f;
struct jz{
	long long x,y;
	long long f[105][105];
	jz(){
		memset(f,0x3f,sizeof(f));
	}
	void mn(){
		memset(f,0x3f,sizeof(f));
		long long i;
		for(i=1;i<=x;i++)
		{
			f[i][i]=0;
		}
	}
};
jz mult(jz a,jz b){
	jz c;
	c.x=a.x;
	c.y=b.y;
	long long i,j,k;
	for(i=1;i<=a.x;i++)
	{
		for(k=1;k<=b.y;k++)
		{
			for(j=1;j<=a.y;j++)
			{
				c.f[i][k]=min(c.f[i][k],max(a.f[i][j],b.f[j][k]));
			}
		}
	}
	return c;
}
jz qpower(jz a,long long b){
	jz c;
	c.x=a.x;
	c.y=a.y;
	c.mn();
	while(b)
	{
		if(b&1)
		{
			c=mult(c,a);
		}
		a=mult(a,a);
		b>>=1;
	}
	return c;
}
long long n,m,s,t,k,a;
jz cs[15];
long long gw[15];
int main(){
	
	ios::sync_with_stdio(false);
	cin.tie();
	cout.tie();
	cin>>n>>m>>s>>t>>k;
	long long i,j;
	for(i=1;i<=12;i++)
	{
		cs[i].x=cs[i].y=n;
	}
	for(i=1;i<=m;i++)
	{
		long long u,v,w;
		cin>>u>>v>>w;
		for(j=1;j<=12;j++)
		{
			cs[j].f[u][v]=cs[j].f[v][u]=w;
		}
	}
	cin>>a;
	while(a--)
	{
		long long T;
		cin>>T;
		for(i=0;i<T;i++)
		{
			cin>>gw[i];
		}
		for(i=1;i<=12;i++)
		{
			for(j=1;j<=n;j++)
			{
				cs[i].f[j][gw[i%T]]=inf;
			}
		}
	}
	for(i=2;i<=12;i++)
	{
		cs[i]=mult(cs[i-1],cs[i]);
	}
	cs[12]=qpower(cs[12],k/12);
	if(k%12)
	{
		cs[12]=mult(cs[12],cs[k%12]);
	}
	if(cs[12].f[s][t]==inf)
	{
		cout<<"\'IMP0SSBLE!!\'";
		return 0;
	}
	cout<<cs[12].f[s][t];
	
	return 0;
}
```
#### 注释版：

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long inf=0x3f3f3f3f3f3f3f3f;
struct jz{
	long long x,y;
	long long f[105][105];
	jz(){
		memset(f,0x3f,sizeof(f));
	}
	void mn(){//这里是将矩阵初始化，即花费代价0从自己到自己，相当于没走 
		memset(f,0x3f,sizeof(f));
		long long i;
		for(i=1;i<=x;i++)
		{
			f[i][i]=0;
		}
	}
};
jz mult(jz a,jz b){//乘法模板
	jz c;
	c.x=a.x;
	c.y=b.y;
	long long i,j,k;
	for(i=1;i<=a.x;i++)
	{
		for(k=1;k<=b.y;k++)
		{
			for(j=1;j<=a.y;j++)
			{
				c.f[i][k]=min(c.f[i][k],max(a.f[i][j],b.f[j][k]));
			}
		}
	}
	return c;
}
jz qpower(jz a,long long b){//快速幂模板
	jz c;
	c.x=a.x;
	c.y=a.y;
	c.mn();
	while(b)
	{
		if(b&1)
		{
			c=mult(c,a);
		}
		a=mult(a,a);
		b>>=1;
	}
	return c;
}
long long n,m,s,t,k,a;
jz cs[15];
long long gw[15];
int main(){
	
	ios::sync_with_stdio(false);
	cin.tie();
	cout.tie();
	cin>>n>>m>>s>>t>>k;
	long long i,j;
	for(i=1;i<=12;i++)
	{
		cs[i].x=cs[i].y=n;
	}
	for(i=1;i<=m;i++)
	{
		long long u,v,w;
		cin>>u>>v>>w;
		for(j=1;j<=12;j++)
		{
			cs[j].f[u][v]=cs[j].f[v][u]=w;
		}
	}
	cin>>a;
	while(a--)
	{
		long long T;
		cin>>T;
		for(i=0;i<T;i++)
		{
			cin>>gw[i];
		}
		for(i=1;i<=12;i++)
		{
			for(j=1;j<=n;j++)//让所有到怪物所在点的边暂时断开 
			{
				cs[i].f[j][gw[i%T]]=inf;
			}
		}
	}
	for(i=2;i<=12;i++)
	{
		cs[i]=mult(cs[i-1],cs[i]);
	}
	cs[12]=qpower(cs[12],k/12);
	if(k%12)//没有定义cs[0]，所以这里特判 
	{
		cs[12]=mult(cs[12],cs[k%12]);
	}
	if(cs[12].f[s][t]==inf)
	{
		cout<<"\'IMP0SSBLE!!\'";
		return 0;
	}
	cout<<cs[12].f[s][t];
	
	return 0;
}
```
