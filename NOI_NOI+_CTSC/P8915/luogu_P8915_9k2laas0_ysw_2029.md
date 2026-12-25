想到转化后就变成简单容斥了。场切了。

为什么我切掉 T3 的紫却没有切 T1 和 T2？SOSDP 是什么东西？

---

发现直接在矩阵上做不现实，考虑转化。

设 $num_i$ 表示存在 $num_i$ 个空格使与其有公共边的空格的数量恰好为 $i$。

:::success[如何预处理 $num$ 数组]

初始化是好做的。显然 $num_2=4$，因为矩阵有四个角。

然后 $num_3$ 就是位于矩阵四边上的格子，其数量为 $(n-2)\times2+(m-2)\times2=2n+2m-8$。

最后 $num_4$ 就等于中间 $(n-2)\times(m-2)$ 的矩形了。

注意特判 $n=1$ 且 $m=1$、$n=1$ 和 $m=1$ 三种情况。具体见下面代码，这里不再一一列举。

```cpp
	if(n==1&&m==1)//特判 n=1 且 m=1 的情况 
	{
		while(t--)read(),read();
		puts("0");//显然当 n=1 且 m=1 时一定无解。
		return;
	}
	//特判 n=1 或 m=1 的情况 
	if(n==1)num[1]=2,num[2]=m-2,num[3]=num[4]=0;
	if(m==1)num[1]=2,num[2]=n-2,num[3]=num[4]=0;
```

---

然后我们考虑处理障碍物。

对于每一个障碍物，我们考虑去看它本身有多少相邻空格，将其贡献减去；然后判断其上下左右的格子有多少相邻空格，将其贡献减一就可以了。由于 $t$ 比较小，你拿 `map` 存一下坐标随便做做就可以了。实现比较简单（至少我这么觉得）。

```
	for(int i=1,x,y;i<=t;i++)
	{
		x=read(),y=read();
		num[getnum(x,y)]--,mp[{x,y}]=-1;
		//getnum 表示判断位置 (x,y) 周围的空格数量 
		for(int j=0;j<4;j++)
		{
			int xx=x+fx[j],yy=y+fy[j];
			if(xx<1||xx>n||yy<1||yy>m)continue;
			int p=getnum(xx,yy);
			if(p==-1)continue;
			num[p]--,mp[{xx,yy}]--;
			if(p>=1)num[~-p]++;
			//将周围空格的相邻数量减一 
		}
	}
```

这里有一个比较好的方法来判断一个格子初始有多少空格与其有公共边。你可以分别判断这个格子是否在第 $1$ 行、第 $1$ 列、第 $n$ 行、第 $m$ 列，然后直接减去即可。

```
int getnum(int x,int y)
//表示判断位置 (x,y) 周围的空格数量 
{
	if(mp.find({x,y})!=mp.end())return mp[{x,y}];
	//如果曾经来过，直接调用 
	int num=4;
	if(x==1)num=--num;
	if(x==n)num=--num;
	if(y==1)num=--num;
	if(y==m)num=--num;
	//判断四周是否是边界 
	return mp[{x,y}]=num;
}
```

然后注意到我们处理完障碍物了。于是我们边做好了 $num$ 数组。

这一段的时间复杂度为 $O(t\log t)$。

:::

发现直接做没有公共边的方案数不太好做，可以转化为总方案数减去有公共边的方案数。

然后直接按照 $k$ 来分讨：

### $k=2$

总方案数很好想。设 $x$ 为矩阵上的空格总数。显然 $x=n\times m-t$。那么从中选择 $2$ 个格子的方案数为 $C_x^2=x\times(x-1)\div2$。

然后我们直接按照 $num$ 数组来讨论：

- $num_1$：如果选择这个空格的话，要想存在公共边，就必须从与之相邻的一个格子里选择另一个空格。此时每个格子的贡献均为 $C_1^1=1$；

- $num_2$：与上面同理，每个格子的贡献均为 $C_2^1=2$；

- $num_3$：每个格子的贡献均为 $C_3^1=3$；

- $num_4$：每个格子的贡献均为 $C_4^1=4$。

将这些贡献都加起来即可。注意我们让所有格子都选择了另一个格子会使每一种方案都计算两遍，所以我们再把和除以 $2$ 即可。

~~48 分到手。~~

这个东西写成代码就是这个玩意：

```
if(k==2)ans=((n*m-t)%mod*((n*m-t-1)%mod)%mod*mypow(2,mod-2)%mod
	-num[1]+num[2]*2+num[3]*3+num[4]*4)%mod*mypow(2,mod-2)%mod+mod)%mod;
```

---

### $k=3$

总方案数也很简单。我们仍设 $x=n\times m-t$ 为矩阵上的空格总数。那么总方案数为 $C_x^3=x\times(x-1)\times(x-2)\div6$。

然后有公共边的方案数似乎也很简单。我们考虑把上面选择两个相邻格子直接拿过来，然后再给它选择一个格子（也就是乘上一个 $x-2$）就行。

然后我们就做完了……吗？

并非啊。发现如果三个格子相连的话就会计算四次，除以二也计算了两次。我们需要再减去一个三个格子相连的特殊情况。

那这个要怎么算呢？由于格子只有三个，我们考虑按照中间那个格子进行讨论。

- $num_1$：我们需要再选择两个空格。但是如果选择这个格子作为中间格子的话就没有解了。所以每个格子的贡献均为 $C_1^2=0$；

- $num_2$：从两个格子里选择两个格子，每个格子的贡献均为 $C_2^2=1$；

- $num_3$：每个格子的贡献均为 $C_3^2=3$；

- $num_4$：每个格子的贡献均为 $C_4^2=6$。

将这些加起来，就是三个格子相连的特殊情况。然后大力容斥就做完了。

代码有点石。

```
else
{
	ans=(((n*m-t)%mod*((n*m-t-1)%mod)%mod*((n*m-t-2)%mod)%mod*mypow(6,mod-2)%mod
	-(num[1]+num[2]*2+num[3]*3+num[4]*4)%mod*((n*m-t-2)%mod)%mod*mypow(2,mod-2)%mod
	+(num[2]+num[3]*3+num[4]*6)%mod
	+mod)%mod+mod)%mod;
}
```

分讨结束。

这两段的时间复杂度均为 $O(\log mod)$，其中 $mod=10^9+7$。因为你要做模意义下除法。

---
---
---

总的时间复杂度为 $O(T(t\log t+\log mod))$，足以通过此题。

**注意，无论你干什么都要记得取模。$t$ 非常小，多写几个 `+mod` 和 `%mod` 不会让你 T。**

:::success[AC code]

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
int read(){int x;cin>>x;return x;}
inline void write(int x){cout<<x;}
const int mod=1000000007,fx[4]={0,1,0,-1},fy[4]={1,0,-1,0};
int mypow(int a,int b)
{
	int ans=1;
	while(b)
	{
		if(b&1)ans=ans*a%mod;
		a=a*a%mod,b>>=1;
	}
	return ans;
}
//快速幂 
int T,n,m,k,t,num[10];
map<pair<int,int>,int>mp;
int getnum(int x,int y)
//表示判断位置 (x,y) 周围的空格数量 
{
	if(mp.find({x,y})!=mp.end())return mp[{x,y}];
	//如果曾经来过，直接调用 
	int num=4;
	if(x==1)num--;
	if(x==n)num--;
	if(y==1)num--;
	if(y==m)num--;
	//判断四周是否是边界 
	return mp[{x,y}]=num;
}
void work()
{
	n=read(),m=read(),k=read(),t=read(),mp.clear(),
	num[1]=0,num[2]=4,num[3]=n*2+m*2-8,num[4]=(n-2)*(m-2);
	if(n==1&&m==1)//特判 n=1 且 m=1 的情况 
	{
		while(t--)read(),read();
		puts("0");//显然当 n=1 且 m=1 时一定无解。
		return;
	}
	//特判 n=1 或 m=1 的情况 
	if(n==1)num[1]=2,num[2]=m-2,num[3]=num[4]=0;
	if(m==1)num[1]=2,num[2]=n-2,num[3]=num[4]=0;
	for(int i=1,x,y;i<=t;i++)
	{
		x=read(),y=read();
		num[getnum(x,y)]--,mp[{x,y}]=-1;
		//getnum 表示判断位置(x,y)周围的空格数量 
		for(int j=0;j<4;j++)
		{
			int xx=x+fx[j],yy=y+fy[j];
			if(xx<1||xx>n||yy<1||yy>m)continue;
			int p=getnum(xx,yy);
			if(p==-1)continue;
			num[p]--,mp[{xx,yy}]--;
			if(p>=1)num[~-p]++;
			//将周围空格的相邻数量减一 
		}
	}
	for(int i=1;i<=4;i++)num[i]%=mod;
	int ans;
	if(k==2)ans=((n*m-t)%mod*((n*m-t-1)%mod)%mod*mypow(2,mod-2)%mod
		-(num[1]+num[2]*2+num[3]*3+num[4]*4)%mod*mypow(2,mod-2)%mod+mod)%mod;
	else
	{
		ans=(((n*m-t)%mod*((n*m-t-1)%mod)%mod*((n*m-t-2)%mod)%mod*mypow(6,mod-2)%mod
		-(num[1]+num[2]*2+num[3]*3+num[4]*4)%mod*((n*m-t-2)%mod)%mod*mypow(2,mod-2)%mod
		+(num[2]+num[3]*3+num[4]*6)%mod
		+mod)%mod+mod)%mod;
	}
	//大力容斥 
	write(ans),putchar('\n');
}
signed main()
{
	T=read();
	while(T--)work();
	return 0;
}
```

:::

:::success[AC code（高清无注释版）]

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
int read(){int x;cin>>x;return x;}
inline void write(int x){cout<<x;}
const int mod=1000000007,fx[4]={0,1,0,-1},fy[4]={1,0,-1,0};
int mypow(int a,int b)
{
	int ans=1;
	while(b)
	{
		if(b&1)ans=ans*a%mod;
		a=a*a%mod,b>>=1;
	}
	return ans;
}
int T,n,m,k,t,num[10];
map<pair<int,int>,int>mp;
int getnum(int x,int y)
{
	if(mp.find({x,y})!=mp.end())return mp[{x,y}];
	int num=4;
	if(x==1)num--;
	if(x==n)num--;
	if(y==1)num--;
	if(y==m)num--;
	return mp[{x,y}]=num;
}
void work()
{
	n=read(),m=read(),k=read(),t=read(),mp.clear(),
	num[1]=0,num[2]=4,num[3]=n*2+m*2-8,num[4]=(n-2)*(m-2);
	if(n==1&&m==1)
	{
		while(t--)read(),read();
		puts("0");
		return;
	}
	if(n==1)num[1]=2,num[2]=m-2,num[3]=num[4]=0;
	if(m==1)num[1]=2,num[2]=n-2,num[3]=num[4]=0;
	for(int i=1,x,y;i<=t;i++)
	{
		x=read(),y=read();
		num[getnum(x,y)]--,mp[{x,y}]=-1;
		for(int j=0;j<4;j++)
		{
			int xx=x+fx[j],yy=y+fy[j];
			if(xx<1||xx>n||yy<1||yy>m)continue;
			int p=getnum(xx,yy);
			if(p==-1)continue;
			num[p]--,mp[{xx,yy}]--;
			if(p>=1)num[~-p]++;
		}
	}
	for(int i=1;i<=4;i++)num[i]%=mod;
	int ans;
	if(k==2)ans=((n*m-t)%mod*((n*m-t-1)%mod)%mod*mypow(2,mod-2)%mod
		-(num[1]+num[2]*2+num[3]*3+num[4]*4)%mod*mypow(2,mod-2)%mod+mod)%mod;
	else
	{
		ans=(((n*m-t)%mod*((n*m-t-1)%mod)%mod*((n*m-t-2)%mod)%mod*mypow(6,mod-2)%mod
		-(num[1]+num[2]*2+num[3]*3+num[4]*4)%mod*((n*m-t-2)%mod)%mod*mypow(2,mod-2)%mod
		+(num[2]+num[3]*3+num[4]*6)%mod
		+mod)%mod+mod)%mod;
	}
	write(ans),putchar('\n');
}
signed main()
{
	T=read();
	while(T--)work();
	return 0;
}
```

:::

:::epigraph[——我]
我太菜了。我**只会做** $k=2$ 和 $k=3$。我连 $k=4$ 都不会。
:::


:::epigraph[——同学]
……
:::
