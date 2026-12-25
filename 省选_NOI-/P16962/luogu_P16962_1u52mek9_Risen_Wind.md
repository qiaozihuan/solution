很容易知道如果左右的 $\gcd$ 相同，那么必然是所有数的 $\gcd$。因此我们将所有数除以它们公共的 $\gcd$，条件就变成了左右互质。

那要让整个数列不存在左右同时互质的情况最简单的办法就是把整个数列分成两部分，并且这两部分的 $\gcd$ 都不等于 $1$，这样只需要将第一部分放在左边，第二部分放在右边就肯定能成立。

我们考虑如果分多组能不能成立：如果有两组的 $\gcd$ 的 $\gcd$ 不等于 $1$，那显然我们可以将这两组合并成一组，并且依然能满足上述条件。那么最终剩下的组的 $\gcd$ 必然都是两两互质的。

考虑将这些组分别放置，那么显然如果我从中间切开，那左右两部分的 $\gcd$ 就正好都等于 $1$。因此不成立。

但是有一种特殊情况：如果我只有三组，并且其中一组只有一个数，那我可以把这一个数放在另外两组的中间，此时依然成立。

至于怎么实现。我们先选出一个基准数 $x$，然后对 $x$ 分解质因数，将所有与它有共同质因数的数放在一起，其他的放在一起，然后尝试从其他的里面抽出一个数让剩下的数满足条件。

最后换一个基准数，再进行一遍上述操作就行了。这一步主要是防止之前选的基准数就是中间的那个数。

时间复杂度：$O(n\log a)$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define code using
#define by namespace
#define plh std
code by plh;
namespace fastio
{
	inline int read()
	{
		int z=0,f=1;
		char c=getchar();
		if(c==EOF)
		{
			exit(0);
		}
		while(c<'0'||c>'9')
		{
			if(c==EOF)
			{
				exit(0);
			}
			if(c=='-')
			{
				f=-1;
			}
			c=getchar();
		}
		while(c>='0'&&c<='9')
		{
			z=z*10+c-'0';
			c=getchar();
		}
		return z*f;
	}
	inline void write(int x)
	{
		if(x<0)
		{
			putchar('-');
			x=-x;
		}
		static int top=0,stk[106];
		while(x)
		{
			stk[++top]=x%10;
			x/=10;
		}
		if(!top)
		{
			stk[++top]=0;
		}
		while(top)
		{
			putchar(char(stk[top--]+'0'));
		}
	}
	inline void write(string s)
	{
		for(auto i:s)
		{
			putchar(i);
		}
	}
	template<typename T>void write(vector<T>v)
	{
		for(auto i:v)
		{
			write(i);
			putchar(' ');
		}
	}
}
using namespace fastio;
int n,a[200006]; 
int gcd(int x,int y)
{
	if(!y)
	{
		return x;
	}
	return gcd(y,x%y);
}
signed main()
{
	int T=read();
	while(T--)
	{
		n=read();
		for(int i=1;i<=n;i++)
		{
			a[i]=read();
		}
		int g=a[1];
		for(int i=2;i<=n;i++)
		{
			g=gcd(g,a[i]);
		}
		for(int i=1;i<=n;i++)
		{
			a[i]/=g;
		}
		int x=a[1];
		string ans="NO";
		for(int i=2;i*i<=x;i++)
		{
			if(x%i==0)
			{
				vector<int>v;
				for(int j=1;j<=n;j++)
				{
					if(a[j]%i)
					{
						v.push_back(a[j]);
					}
				}
				int len=v.size();
				vector<int>fr(len+6,0),ba(len+6,0);
				fr[1]=v[0];
				for(int j=2;j<=len;j++)
				{
					fr[j]=gcd(fr[j-1],v[j-1]);
				}
				ba[len]=v[len-1];
				for(int j=len-1;j>=1;j--)
				{
					ba[j]=gcd(ba[j+1],v[j-1]);
				}
				if(ba[2]!=1)
				{
					ans="YES";
				}
				if(fr[len-1]!=1)
				{
					ans="YES";
				}
				for(int j=2;j<len;j++)
				{
					if(gcd(fr[j-1],ba[j+1])!=1)
					{
						ans="YES";
					}
				}
				while(x%i==0)
				{
					x/=i;
				}
			}
		}
		if(x!=1)
		{
			vector<int>v;
			for(int j=1;j<=n;j++)
			{
				if(a[j]%x)
				{
					v.push_back(a[j]);
				}
			}
			int len=v.size();
			vector<int>fr(len+6,0),ba(len+6,0);
			fr[1]=v[0];
			for(int j=2;j<=len;j++)
			{
				fr[j]=gcd(fr[j-1],v[j-1]);
			}
			ba[len]=v[len-1];
			for(int j=len-1;j>=1;j--)
			{
				ba[j]=gcd(ba[j+1],v[j-1]);
			}
			if(ba[2]!=1)
			{
				ans="YES";
			}
			if(fr[len-1]!=1)
			{
				ans="YES";
			}
			for(int j=2;j<len;j++)
			{
				if(gcd(fr[j-1],ba[j+1])!=1)
				{
					ans="YES";
				}
			}
		}
		x=a[2];
		for(int i=2;i*i<=x;i++)
		{
			if(x%i==0)
			{
				vector<int>v;
				for(int j=1;j<=n;j++)
				{
					if(a[j]%i)
					{
						v.push_back(a[j]);
					}
				}
				int len=v.size();
				vector<int>fr(len+6,0),ba(len+6,0);
				fr[1]=v[0];
				for(int j=2;j<=len;j++)
				{
					fr[j]=gcd(fr[j-1],v[j-1]);
				}
				ba[len]=v[len-1];
				for(int j=len-1;j>=1;j--)
				{
					ba[j]=gcd(ba[j+1],v[j-1]);
				}
				if(ba[2]!=1)
				{
					ans="YES";
				}
				if(fr[len-1]!=1)
				{
					ans="YES";
				}
				for(int j=2;j<len;j++)
				{
					if(gcd(fr[j-1],ba[j+1])!=1)
					{
						ans="YES";
					}
				}
				while(x%i==0)
				{
					x/=i;
				}
			}
		}
		if(x!=1)
		{
			vector<int>v;
			for(int j=1;j<=n;j++)
			{
				if(a[j]%x)
				{
					v.push_back(a[j]);
				}
			}
			int len=v.size();
			vector<int>fr(len+6,0),ba(len+6,0);
			fr[1]=v[0];
			for(int j=2;j<=len;j++)
			{
				fr[j]=gcd(fr[j-1],v[j-1]);
			}
			ba[len]=v[len-1];
			for(int j=len-1;j>=1;j--)
			{
				ba[j]=gcd(ba[j+1],v[j-1]);
			}
			if(ba[2]!=1)
			{
				ans="YES";
			}
			if(fr[len-1]!=1)
			{
				ans="YES";
			}
			for(int j=2;j<len;j++)
			{
				if(gcd(fr[j-1],ba[j+1])!=1)
				{
					ans="YES";
				}
			}
		}
		write(ans);
		putchar('\n');
	}
	return 0;
}
```
