一道好题啊，思维量挺大的。

我们设值域为 $M$，由于前缀与单调不增，那么前缀与的值最多有 $\log M$ 种。我们称前缀与值与上一个不同的点为分割点，对于后缀与同理。

考虑交换操作，不难发现若交换两个非分割点，得到的答案不优于不交换的情况。我们分类讨论另外两种。

#### 若交换双方均为分割点
我们注意到分割点最多有 $2\times \log M$ 个，我们只需枚举交换的分割点并 $O(n)$ 暴力统计答案即可，这部分复杂度为 $O(n\log^2M)$。

#### 若交换双方仅一个是分割点
我们不妨设这个分割点是前缀分割点，对于后缀分割点只需反转序列即可。\
我们发现若是交换后的最大值优于原序列，那么 $k$ 必定在交换的两个位置之间，否则不优于原序列。\
进一步观察，发现 $k$ 必在后缀分割点的前一位，否则不优。那么我们只需枚举参与交换的前缀分割点 $i$，并在枚举非分割点的同时枚举后缀分割点前一位 $k$ 的位置。这部分时间复杂度同样是 $O(n\log^2M)$。

总时间复杂度为 $O(n\log^2M)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define R read()
using namespace std;
int read()
{
	int x=0,f=1;
	char c=getchar();
	while(c>'9'||c<'0')
	{
		if(c=='-')
		{
			f=-1;
		}
		c=getchar();
	}
	while(c>='0'&&c<='9')
	{
		x=(x<<1)+(x<<3)+c-48;
		c=getchar();
	}
	return x*f;
}
void write(int x)
{
	static int st[35],top=0;
	if(x<0)
	{
		x=-x;
		putchar('-');
	}
	do
	{
		st[top++]=x%10;
		x/=10;
	}while(x);
	while(top)
	{
		putchar(st[--top]+48);
	}
	putchar('\n');
}
int T,n,a[100010],num[100010],bk[100010],U=(1ll<<30)-1,ans;
vector<int>b,f;
signed main()
{
	T=R;
	while(T--)
	{
		n=R;
		for(int i=1;i<=n;i++)
		{
			a[i]=R;
		}
		num[0]=bk[n+1]=U,ans=0;
		b.clear(),f.clear();
		for(int i=1;i<=n;i++)
		{
			num[i]=num[i-1]&a[i];
			if(num[i]!=num[i-1]) f.push_back(i);
		}
		for(int i=n;i>=1;i--)
		{
			bk[i]=bk[i+1]&a[i];
			if(bk[i]!=bk[i+1]) b.push_back(i);
		}
		for(int i:f)
		{
			for(int j:b)
			{
				swap(a[i],a[j]);
				for(int k=1;k<=n;k++)
				{
					num[k]=num[k-1]&a[k];
				}
				for(int k=n;k>=1;k--)
				{
					bk[k]=bk[k+1]&a[k];
				}
				for(int k=1;k<n;k++)
				{
					ans=max(ans,num[k]+bk[k+1]);
				}
				swap(a[i],a[j]);
			}
		}
		for(int i:f)
		{
			num[0]=U,bk[n+1]=a[i];
			for(int j=1;j<=n;j++)
			{
				if(j==i) num[j]=num[j-1];
				else num[j]=num[j-1]&a[j];
			}
			for(int j=n;j>=1;j--)
			{
				bk[j]=bk[j+1]&a[j];
			}
			int j=i+1,k;
			while(j<=n)
			{
				k=j;
				while(k<n&&bk[k+1]==bk[j]) k++;
				for(int l=j;l<=n;l++)
				{
					ans=max(ans,(num[j-1]&a[l])+bk[j]);
				}
				j=k+1;
			}
		}
		reverse(a+1,a+n+1);
		for(int ii:b)
		{
			int i=n-ii+1;
			num[0]=U,bk[n+1]=a[i];
			for(int j=1;j<=n;j++)
			{
				if(j==i) num[j]=num[j-1];
				else num[j]=num[j-1]&a[j];
			}
			for(int j=n;j>=1;j--)
			{
				bk[j]=bk[j+1]&a[j];
			}
			int j=i+1,k;
			while(j<=n)
			{
				k=j;
				while(k<n&&bk[k+1]==bk[j]) k++;
				for(int l=j;l<=n;l++)
				{
					ans=max(ans,(num[j-1]&a[l])+bk[j]);
				}
				j=k+1;
			}
		}
		write(ans);
	}
 	return 0;
}

```
