可能这篇题解稍为冗长，但倾注了作者的心血，希望能让你有所收获QAQ~

## 前言（~~废话~~）

个人感觉这道题真的是学习差分约束的好题（甚至把这道题写了也就把差分约束学得差不多了）。在思路层面，很多把具象的题目转化成抽象的最短路算法的思维，让本蒟蒻获益良多。

讲人话：其实个人的思路与题解区 dalao 们的思路在本质上一脉相承（~~看题解才会写的~~），但是本蒟蒻还是想~~水题解~~让像我一样的蒟蒻们也能把这道题理解透彻，所以有了这篇个人认为详细且好理解的题解。

## 分析

很明显，给出了若干（所有）点对之间的重量关系（权值大小关系），这是一道用差分约束解决的问题。

[如果你没有学过差分约束~](https://oi-wiki.org/graph/diff-constraints/)

但是，似乎很多差分约束模板题是求最值或者任意解，对于像本题这样求方案数的该如何解决呢？接下来进行分析。

### 题意

~~题意就不讲了~~。给出 $n$ 个重量为 $1$ 克，$2$ 克或 $3$ 克的砝码及部分重量大小关系，并指定两个砝码放到天平左边，要求选出另外两个砝码，天平左倾、右倾以及平衡的方案数。

### 预处理

总所周知，差分约束的核心思想就是建图然后跑最短路。

那么建最大值图还是最小值图？该跑最短路还是最长路？

全都要 QAQ！因为题目要求。

看一眼数据范围，$n \le 50$。我们选择和蔼可亲，能处理负权的 `Floyd`。

用 $maxx_{i,j}$ 表示第i个砝码和第j个砝码重量差的最大值。

用 $minx_{i,j}$ 表示第i个砝码和第j个砝码重量差的最小值。

建图时则有：
```cpp
char c;
scanf(" %c",&c);//%c前面加个空格，可以跳过换行、空格等空白字符，实现cin的效果。
if(c == '=' || i == j)//已经确定重量相等，则差为0。
{
	maxx[i][j] = 0;
	minx[i][j] = 0;
}
else if(c == '+')//差为正值。
{
	maxx[i][j] = 2;//取最大差：3-1=2
	minx[i][j] = 1;//取最小差：2-1=1 或 3-2=1
}
else if(c == '-')//差为负值。
{
	maxx[i][j] = -1;//取最大差：1-2=-1 或 2-3=-1
	minx[i][j] = -2;//取最小差：1-3=-2
}
else if(c == '?')//差值正负没有限制，尽量取大取小。
{
	maxx[i][j] = 2;
	minx[i][j] = -2;
}
```
### 跑最短路

`Floyd` 大家应该都会跑吧 QAQ~

需要牢记的是，求最大值需要跑最短路，求最小值需要跑最长路。（初学者：0.o）

$$ \begin{cases}maxx_{i,j}=\min(maxx_{i,j},maxx_{i,k}+maxx_{k,i})\\minx_{i,j}=\max(minx_{i,j},minx_{i,k}+minx_{k,i})\end{cases} $$
$$ i,j,k \in [1,n]$$


差分约束就是这么做的，如果不懂的话看看我上面贴的差分约束链接喔。

（具体代码见最后）

### 求出答案

是不是有童鞋觉得：前面的我也看得懂，但是答案怎么求捏？答案跟这两个 `Floyd` 的二维数组有什么关系？

其实核心思想就是分别枚举你放到天平右边的两个砝码，然后判断属于哪一种情况，并给相应情况的计数器加一。

看代码加注释。

```cpp
for(int i = 1;i < n;i++)
{
	if(i == A || i == B)//防止选到已经指定的两个砝码。
		continue;
	
	for(int j = i+1;j <= n;j++)
	{
		if(j == A || j == B)//防止选到已经指定的两个砝码。
			continue;
		
     //注意，由于题目说只有明确确定才能算数。
     //所以我们应该用一种近乎贪心的形式，例如想要检测是否右边的更重，就要考虑左边最重，右边最轻的情况。
     //这样，我们的 maxx 和 minx 两个差分数组就派上了用场~
		if(minx[A][i] > maxx[j][B] || minx[A][j] > maxx[i][B])
			++c1;
		if(maxx[A][i] < minx[j][B] || maxx[A][j] < minx[i][B])
			++c3;
			
     //同样，因为题目要求明确确定，所以对于maxx和minx还不相等的点对（即没有具体值）不计入相等情况。
		if(minx[A][i] == maxx[A][i] && minx[j][B] == maxx[j][B])
		{
			if(minx[A][i] == minx[j][B])++c2;
		}
		else if(minx[A][j] == maxx[A][j] && minx[i][B] == maxx[i][B])
		{
			if(minx[A][j] == minx[i][B])++c2;
		}
	}
}
```

## Code Time

会不会讲得很抽象？~~蒟蒻感觉自己嘴白长了。~~

那么上高清完整代码~

```cpp
#include<bits/stdc++.h>
using namespace std;

int n,A,B;
int maxx[55][55],minx[55][55];
int c1,c2,c3;

int main()
{
	scanf("%d%d%d",&n,&A,&B);
	for(int i = 1;i <= n;i++)
	{
		for(int j = 1;j <= n;j++)
		{
			char c;
			scanf(" %c",&c);
			if(c == '=' || i == j)
			{
				maxx[i][j] = 0;
				minx[i][j] = 0;
			}
			else if(c == '+')
			{
				maxx[i][j] = 2;
				minx[i][j] = 1;
			}
			else if(c == '-')
			{
				maxx[i][j] = -1;
				minx[i][j] = -2;
			}
			else if(c == '?')
			{
				maxx[i][j] = 2;
				minx[i][j] = -2;
			}
		}
	}
	
	for(int k = 1;k <= n;k++)
	{
		for(int i = 1;i <= n;i++)
		{
			for(int j = 1;j <= n;j++)
			{
				maxx[i][j] = min(maxx[i][j],maxx[i][k] + maxx[k][j]);
				minx[i][j] = max(minx[i][j],minx[i][k] + minx[k][j]);
			}
		}
	}
	
	for(int i = 1;i < n;i++)
	{
		if(i == A || i == B)
			continue;
		
		for(int j = i+1;j <= n;j++)
		{
			if(j == A || j == B)
				continue;
			
			if(minx[A][i] > maxx[j][B] || minx[A][j] > maxx[i][B])
				++c1;
			if(maxx[A][i] < minx[j][B] || maxx[A][j] < minx[i][B])
				++c3;
				
			if(minx[A][i] == maxx[A][i] && minx[j][B] == maxx[j][B])
			{
				if(minx[A][i] == minx[j][B])++c2;
			}
			else if(minx[A][j] == maxx[A][j] && minx[i][B] == maxx[i][B])
			{
				if(minx[A][j] == minx[i][B])++c2;
			}
		}
	}
	printf("%d %d %d",c1,c2,c3);
    
	return 0^_^0;//卖个萌QAQ
}
```
个人感觉码风还是比较清晰的，目前吸了氧跑到次次优解。

如果大家有什么不懂的欢迎私信问我，希望管理员大大看我写得这么认真给过 QAQ~
