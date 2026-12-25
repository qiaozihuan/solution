# 题解：P7789 [COCI 2016/2017 #6] Sirni

~~乱搞~~（没准吧），不懂得如何证明时间复杂度正确，留给后人吧。

不喜勿喷。

模拟赛考到了，写一篇题解。
## 首先说题意
给你一个数组 $P$，你需要求出一颗最小生成树，每两个点连接的代价是：$\min(P_a\bmod P_b, P_b\bmod P_a)$。
## 思路
首先对原数列排序去重，这里不计算答案（因为相同的数取模就是 $0$）。

又继续考虑：

如果一个数对当前数取模那么一定会是一个长度为当前数 $x$，值域为 $0\to x-1$ 的循环区间，我们考虑每一次取出这个区间的某个位置。

另一个显然的点是：我们可以使用并查集来维护联通信息。

那我们可以枚举某个数字对当前数字取模后的结果，然后通过当前数倒推原数字，如果不在同一个集合内那么就合并这两个集合。所以说，排序的用处不只是在去重 awa。

等等！我们是不是忘了正确性证明！

其实非常简单，你想想最小生成树的 Kruskal 算法，其实这个做法和 Kruskal 的本质是相同的。

那么正确性也就显然了。

为了避免超时，在 $n-1$ 次合并之后直接剪枝。

[提交记录](https://www.luogu.com.cn/record/237381673)
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=10000010;
int a[N],n;
int fa[N];
int findfa(int u)
{
	return (fa[u]==u)?(fa[u]):(fa[u]=findfa(fa[u]));
}
long long ans=0;
int tot;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
	}
	sort(a+1,a+n+1);
	n=unique(a+1,a+n+1)-a-1;
	for(int i=1;i<=n;i++)
	{
		fa[a[i]]=a[i];//初始化并查集
	}
	for(int i=0;tot<n;i++)//枚举区间长度
	{
		for(int j=1;j<n;j++)
		{
			int f=findfa(a[j]);
			for(int k=i+a[j];k<=a[n];k+=a[j])//枚举区间
			{
				if(k!=a[j]&&fa[k]!=0)//非重复且存在于数列中
				{
					int u=findfa(k);
					if(u==f)//已经在同一个集合
					{
						continue;
					}
					tot++;
					ans+=i;
					fa[u]=f;
					if(tot==n-1)//剪枝
					{
						cout<<ans<<'\n';
						return 0;
					}
				}
			}
		}
	}
	cout<<0<<'\n';//按理来说走不到这里
	return 0;
}
```

感谢观看，希望对你有帮助。如果有不懂的地方，欢迎留言私信讨论。
