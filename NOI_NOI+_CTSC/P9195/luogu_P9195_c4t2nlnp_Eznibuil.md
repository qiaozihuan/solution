采用最暴力的写法即可通过。虽然看似次数 $O(n^3)$，但是实测绝大多数情况次数没有超过 3000。

考虑贪心地从前往后调整，依次检查相邻的 $a_i$ 和 $a_{i+1}$ 模 $K$ 的值，如果不相等则需要放置横块。暴力使需要放置的横块区间外面的高度高于横块区间里的高度，这样一旦横块放入就会消行，所以不用维护任何的浮空。

依次对于 $1\le i\le n-k$ 做上述操作调整。然后你会发现过不了。这是因为，在 $n\bmod k\ne0$ 的情况下，对于 $i\bmod k=0$ 的情况需要从后往前贪心，读者自证不难。于是反过来单独对 $i\bmod k=0$ 做一遍调整即可。

最后因为所有的 $a_i\bmod k$ 的值都相同了，所以调整到同一高度，然后判一下无解就行了。
```cpp
#include<algorithm>
#include<iostream>
int a[51],ans[10001][2];
int main()
{
	std::cin.tie(0)->sync_with_stdio(0);
	int n,k;
	std::cin>>n>>k;
	for(int i=0;i<n;i++)
		std::cin>>a[i];
	int la=0;
	for(int i=0;i<n-k;i++)
		while(a[i]%k!=a[i+1]%k)
		{
			int x=0;
			for(int j=i+1;j<=i+k;j++)
				x=std::max(x,a[j]);
			for(int j=0;j<=i;j++)
				while(a[j]<=x)
					a[j]+=k,ans[la][0]=1,ans[la++][1]=j+1;
			for(int j=i+k+1;j<n;j++)
				while(a[j]<=x)
					a[j]+=k,ans[la][0]=1,ans[la++][1]=j+1;
			for(int j=0;j<=i;j++)
				a[j]--;
			for(int j=i+k+1;j<n;j++)
				a[j]--;
			ans[la][0]=2,ans[la++][1]=i+2;
		}
	for(int i=(n-1)/k*k;i;i-=k)
		while(a[i-1]%k!=a[i]%k)
		{
			int x=0;
			for(int j=i-k;j<i;j++)
				x=std::max(x,a[j]);
			for(int j=0;j<i-k;j++)
				while(a[j]<=x)
					a[j]+=k,ans[la][0]=1,ans[la++][1]=j+1;
			for(int j=i;j<n;j++)
				while(a[j]<=x)
					a[j]+=k,ans[la][0]=1,ans[la++][1]=j+1;
			for(int j=0;j<i-k;j++)
				a[j]--;
			for(int j=i;j<n;j++)
				a[j]--;
			ans[la][0]=2,ans[la++][1]=i-k+1;
		}
	int x=0;
	for(int i=0;i<n;i++)
		x=std::max(x,a[i]);
	for(int i=0;i<n;i++)
		while(a[i]<x)
			a[i]+=k,ans[la][0]=1,ans[la++][1]=i+1;
	for(int i=1;i<n;i++)
		if(a[i]!=a[0])
			return std::cout<<"-1",0;
	std::cout<<la;
	for(int i=0;i<la;i++)
		std::cout<<'\n'<<ans[i][0]<<' '<<ans[i][1];
	return 0;
}
```
