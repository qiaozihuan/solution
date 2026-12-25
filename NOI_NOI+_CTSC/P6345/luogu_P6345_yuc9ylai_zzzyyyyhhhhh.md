首先发现可以把一些柱子放在右侧形成一个递减序列从而使这些柱子对答案没有贡献。

考虑每个柱子可以接到多少雨，第 $i$ 根柱子，这根柱子上方接到雨量为 $\min\{ \displaystyle\max _{j=0}^ih_j, \displaystyle\max _{j=i}^nh_j \}$。

因为每根柱子都可以插入在任意两根柱子中间（如果第 $i$ 根柱子要插入的柱子左右两边已经有更高的柱子，就用这个柱子替换掉那根柱子，这样对于答案的变化量是相同的，所以不影响最终答案）所以第 $i$ 根柱子可能接到雨量为 $\{h_j-h_i | h_j > h_i,j\in [1,n]\} \cup \{0\} $,然后枚举柱子进行背包转移就可以了，这种做法是 $O(n^2\times v^2)$ 的。

写出后发现转移式子中有一步是一个序列或上另一个序列左移 $x$ 位，可以 `bitset` 优化，于是最终复杂度为 $O(\frac{n^2\times v^2}{w})$。

```快！让！我！过！
#include<bits/stdc++.h>
using namespace std;
const int N = 510;
int n;
int a[N];
bitset<500*50+1> f[501];//背包转移
set<int> ans,can;
int main()
{
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
	}
	sort(a+1,a+1+n);//排序取前 k - 1 大，最高柱子不会接到雨滴
	for(int i=1;i<n;i++)
	{
		can.insert(a[i]);
	}
	f[0][0]=1;
	for(int i=1;i<n;i++)
	{
		for(int j=1;j<=50;j++)
		{
			if(can.find(a[i]+j)!=can.end())//有高为 a[i]+j 的柱子
			{
				f[i]|=(f[i-1]<<(j));// 背包转移
			}
		}
		f[i]|=f[i-1];
	}
	for(int i=0;i<=n*50;i++)
	{
		if(f[n-1][i])ans.insert(i);
	}
	for(auto i:ans)cout<<i<<' ';
}

```
