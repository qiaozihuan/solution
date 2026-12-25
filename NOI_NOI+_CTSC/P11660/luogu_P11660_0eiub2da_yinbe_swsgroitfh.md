## 思路

首先显然让 $a$ 对 $b$ 取模不影响答案，发现此时 $a,b$ 很小启示我们可以预处理，于是分块，散快和块与快之间的直接暴力，整块预处理。

枚举 $b$，我们发现 $f(x)=\left \lfloor \dfrac{x}{b} \right \rfloor +\left \lfloor   \dfrac{a}{b}\right \rfloor+[x\bmod b+a\ge b]$，若有 $f(x)=f(y)$，则 $ [y\bmod b+a\ge b]-[x\bmod b+a\ge b]=\left \lfloor \dfrac{x}{b} \right \rfloor -\left \lfloor \dfrac{y}{b} \right \rfloor$，由于 $x=A_{i-1},y=A_{i},b$ 都是确定的，所以我们可以令 $c=\left \lfloor \dfrac{x}{b} \right \rfloor -\left \lfloor \dfrac{y}{b} \right \rfloor$，然后看一下 $a$ 怎么取可以满足 $ [y\bmod b+a\ge b]-[x\bmod b+a\ge b]=c$，显然 $[y\bmod b+a\ge b]-[x\bmod b+a\ge b]\in\{-1,0,1\}$，因此 $c\in\{-1,0,1\}$。

- 当 $c=-1$ 时
  
   $\therefore [y\bmod b+a\ge b]-[x\bmod b+a\ge b]=-1$
  
  $\therefore [y\bmod b+a\ge b]=0,[x\bmod b+a\ge b]=1$

  $\therefore y\bmod b+a< b,x\bmod b+a\ge b$

  $\therefore b-x\bmod b\le a<b-y\bmod b$

- 当 $c=1$ 时
  
   $\therefore [y\bmod b+a\ge b]-[x\bmod b+a\ge b]=1$
  
  $\therefore [y\bmod b+a\ge b]=1,[x\bmod b+a\ge b]=0$

  $\therefore y\bmod b+a\ge b,x\bmod b+a< b$

  $\therefore b-y\bmod b\le a<b-x\bmod b$

- 当 $c=0$ 时
  
   $\therefore [y\bmod b+a\ge b]-[x\bmod b+a\ge b]=0$

  这一类还需要再分两类
  
  - $[y\bmod b+a\ge b]=0,[x\bmod b+a\ge b]=0$

    $\therefore y\bmod b+a< b,x\bmod b+a< b$

    $\therefore a<\min(b-y\bmod x,b-y\bmod y)$

  - $[y\bmod b+a\ge b]=1,[x\bmod b+a\ge b]=1$

    $\therefore y\bmod b+a\ge b,x\bmod b+a\ge b$

    $\therefore a\ge\max(b-y\bmod x,b-y\bmod y)$
 
  $\therefore a<\min(b-y\bmod x,b-y\bmod y)$ 或 $a\ge\max(b-y\bmod x,b-y\bmod y)$

我们发现对于确定的 $x,y,b$，满足要求的 $a$ 都是一段区间，所以我们可以差分处理，注意要判断区间是否存在。

## 代码

```cpp
#include<iostream>
#include<cmath> 
using namespace std;
int n,m,block_l[505],block_r[505],A[100005],lst;
short ans[505][505][505],belong[100005],len;
void build()
{
	len=sqrt(n);
	for(int i=1;i<=len;i++)
	{
		block_l[i]=(i-1)*len+1;
		block_r[i]=i*len;
		for(int j=block_l[i];j<=block_r[i];j++)
		{
			belong[j]=i;
			if(j>block_l[i])
			{
				int x=A[j-1],y=A[j];
				for(int b=1;b<=500;b++)
				{
					int cha=x/b-y/b;
					if(cha==0)
					{
						int Max=max(b-x%b,b-y%b),Min=min(b-x%b,b-y%b);
						ans[i][b][0]++,ans[i][b][Min]--,ans[i][b][Max]++;
					}
					else if(cha==1)
					{
						int l=b-y%b,r=b-x%b;
						if(l<r)
							ans[i][b][l]++,ans[i][b][r]--;
					}
					else if(cha==-1)
					{
						int l=b-x%b,r=b-y%b;
						if(l<r)
							ans[i][b][l]++,ans[i][b][r]--;						
					}
				}
			}
		}
		for(int b=1;b<=500;b++)
		{
			for(int j=1;j<b;j++)
				ans[i][b][j]+=ans[i][b][j-1];
		}			
	}
	if(block_r[len]!=n)
	{
		block_l[len+1]=len*len+1;
		block_r[len+1]=n;
		for(int j=block_l[len+1];j<=block_r[len+1];j++)
		{
			belong[j]=len+1;
			if(j>block_l[len+1])
			{
				int x=A[j-1],y=A[j];
				for(int b=1;b<=500;b++)
				{
					int cha=x/b-y/b;
					if(cha==0)
					{
						int Max=max(x%b,y%b),Min=min(x%b,y%b);
						ans[len+1][b][0]++,ans[len+1][b][Min]--,ans[len+1][b][Max]++;
					}
					else if(cha==1)
					{
						int l=b-y%b,r=b-x%b;
						if(l<r)
							ans[len+1][b][l]++,ans[len+1][b][r]--;
					}
					else if(cha==-1)
					{
						int l=b-x%b,r=b-y%b;
						if(l<r)
							ans[len+1][b][l]++,ans[len+1][b][r]--;							
					}
				}
			}
		}
		for(int b=1;b<=500;b++)
		{
			for(int j=1;j<b;j++)
				ans[len+1][b][j]+=ans[len+1][b][j-1];
		}	
	}
}
int ask(int l,int r,int a,int b)
{
	short idl=belong[l],idr=belong[r];
	int sum=0;
	if(idl==idr)
	{
		for(int i=l+1;i<=r;i++)
			sum+=((A[i]+a)/b==(A[i-1]+a)/b);
		return sum;
	}
	for(int i=l+1;i<=block_r[idl];i++)
		sum+=((A[i]+a)/b==(A[i-1]+a)/b);
	for(int i=block_l[idr]+1;i<=r;i++)
		sum+=((A[i]+a)/b==(A[i-1]+a)/b);
	for(int i=idl+1;i<=idr-1;i++)
		sum+=ans[i][b][a%b];
	for(int i=idl+1;i<=idr;i++)
		sum+=((A[block_l[i]]+a)/b==(A[block_r[i-1]]+a)/b);
	return sum;
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)
		scanf("%d",&A[i]);
	build();
	while(m--)
	{
		int l,r,a,b;
		scanf("%d%d%d%d",&l,&r,&a,&b);
		l^=lst,r^=lst,a^=lst,b^=lst;
		lst=ask(l,r,a,b);
		printf("%d\n",lst);
	}
	return 0;
}
```
