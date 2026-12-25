一道细节相当多的构造题。

之前有一篇题解说这道题难度只有绿。别信他。

开题的时候我还在纳闷为什么通过率不到百分之五，交了十几发之后终于领教了。

## 解题思路

主要的思路很简单，但是细节还是要看代码。

考虑通过大量的操作使得所有 $1$ 都在两个点右边，其他不能立刻确定的放在两个点左边。

那么我们对于一个位于两个点左边的 $1$（假设其位置为 $i$），考虑进行如下操作将它放到右边。

- $\texttt{???1??..11}$ 将 $[i-1,i]$ 移动到两个点的位置（记为 $k$）。
- $\texttt{???..??111}$ 将 $[2,3]$ 移动到 $[i-1,i]$。
- $\texttt{?????..111}$ 将 $[k-1,k]$ （即原先两个点的位置往前一位）移动到 $[2,3]$。
- 使 $k\leftarrow k-1$。

注意到这种方法适用于所有 $i\in [5,k-1]$ 的 $a_i=1$ 的情况。

那么接下来就是特判时间了。

- $|S|\gt 7$ 时一定有解，否则需要枚举手推所有情况。（或者 DFS）
- 很多时候 $a_1=1$ 会不太好解决，因此考虑通过预处理使得在进行操作前 $a_1=0$。
- 以上方法**仅**适用于所有 $i\in [5,k-1]$ 的 $a_i=1$ 的情况，因此对于 $i\leq 4$ 考虑特判。

代码细节部分见下，省略了特判 1 和特判 3，完整代码见[剪贴板](https://www.luogu.com.cn/paste/49kovzb3)。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long MAXN=10040;
long long a[MAXN],ans,ansset[MAXN][2],n,tag;
char s[MAXN];
long long abs_(long long x)
{
	return x<0?-x:x;
}
void move(long long x,long long y)
{
	if(abs_(x-y)<=1)
	{
		return;
	}
	long long i;
	ans++;
	ansset[ans][0]=x;
	ansset[ans][1]=y;
	a[y]=a[x];
	a[y+1]=a[x+1];
	a[x]=-1;
	a[x+1]=-1;
	return;
}
void spj();
void spj2();
int main()
{
	long long i,j;
	long long flag0=0,flag1=0;
	scanf("%s",s+1);
	n=strlen(s+1);
	tag=n+1;
	for(i=1;i<=n;i++)
	{
		if(s[i]=='1')
		{
			a[i]=1;
			flag1=1;
		}
		else if(s[i]=='0')
		{
			a[i]=0;
			flag0=1;
		}
		else
		{
			a[i]=-1;
		}
	}
	if(n<=6)
	{
		spj();
		return 0;
	}
	if(!(flag1&&flag0))
	{
		printf("0");
		return 0;
	}
	if(a[1]==1)
	{
		for(i=1;i<=n;i++)
		{
			if(a[i]==0)
			{
				break;
			}
		}
		if(i==n-3)
		{
			printf("2\n1 %lld\n%lld 1",n-1,n-3);
			return 0;
		}
		else if(i==n-2)
		{
			printf("2\n1 %lld\n%lld 1",n-1,n-2);
			return 0;
		}
		else if(i==2)
		{
			move(3,n-1);
			move(1,3);
			move(4,1);
			move(n-1,4);
		}
		else
		{
			move(1,n-1);
			move(i,1);
			move(n-1,i);// To make a_1=0.
		}
	}
	for(i=n;i>=5;i--)
	{
		while(a[i]==1)// while
		{
			move(i-1,tag-2);
			move(2,i-1);
			tag--;
			move(tag-2,2);
		}
	}
	spj2();
	printf("%lld\n",ans);
	for(i=1;i<=ans;i++)
	{
		printf("%lld %lld\n",ansset[i][0],ansset[i][1]);
	}
	return 0;
}
```
