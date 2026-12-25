模拟赛搬两个 IOI 和一个爆炸。。。

## 思路

把连续的红点和蓝点缩起来，一块一块地处理。

考虑相邻两块之间的连边长啥样，大概是前块的一个后缀向右连，后块的一个前缀向左连。

如果前者的点数比后者多，那么优先两两匹配，没匹配的连给后块的第一个点。反过来，没匹配的连给前块第一个点。

考虑把贡献全拆了，贡献有：块的一个前缀连到第一个点，块的一个后缀连到最后一个点，两块之间的路被前块的一个后缀的点经过，两块之间的路被后块的一个前缀的点经过。实现上把第二个和第三个一起计算。

设 $f[i]$ 表示前一块有一个长度为 $i$ 的后缀的点向右连。

考虑前一块的最后一个点与这一块的第一个点之间的这段路，这段路被前一块的点经过的贡献已经在前一块处理的时候统计过了，考虑被这一块的点经过的贡献：

- 前块的点比后块多，没有贡献。实现上就是一个后缀取最小值。
- 后块的点比前块多，贡献就是点数差乘上这段路的长度。实现上就是个典。

现在 $f[i]$ 的含义就是这一块有一个长度为 $i$ 的前缀的点向左连。

然后要加上这个前缀的点连到这一块的第一个点的贡献。

然后把 $f$ 翻转，就变成了这一块有一个长度为 $i$ 的后缀的点向下一块连。

然后要加上这个后缀的点连到下一块的第一个点的贡献。

然后就是下一块的事情了。

复杂度是 $\mathcal O(n)$ 的。

## code

```cpp
#include<vector>
#define N 100009
#define int long long
using namespace std;
int n,m,p,f[N];vector<int>c[N];
long long min_total_length(vector<signed>a,vector<signed>b)
{
	n=a.size();m=b.size();
	for(int i=0,j=0;;++p)
	{
		if(i==n)
		{
			for(;j<m;c[p].emplace_back(b[j++]));
			break;
		}
		if(j==m)
		{
			for(;i<n;c[p].emplace_back(a[i++]));
			break;
		}
		if(a[i]<b[j])for(;i<n&&a[i]<b[j];c[p].emplace_back(a[i++]));
		else for(;j<m&&a[i]>b[j];c[p].emplace_back(b[j++]));
	}
	for(int i=0;i<c[0].size();++i)f[c[0].size()]+=c[1][0]-c[0][i];
	for(int i=0;i<c[0].size();f[i++]=1ll<<60);
	for(int i=1;i<=p;++i)
	{
		for(int j=c[i-1].size()+1;j<=c[i].size();f[j++]=1ll<<60);
		for(int j=c[i-1].size()-1;j>=0;--j)f[j]=min(f[j],f[j+1]);
		for(int j=0,minn=1ll<<60;j<=c[i].size();++j)
			minn=min(minn,f[j]-j*(c[i][0]-c[i-1].back())),
			f[j]=min(f[j],minn+j*(c[i][0]-c[i-1].back()));
		for(int j=0,s=0;j<=c[i].size();++j)
		{
			f[j]+=s;
			if(j<c[i].size())s+=c[i][j]-c[i][0];
		}
		for(int j=0;j<c[i].size()-j;++j)swap(f[j],f[c[i].size()-j]);
		if(i==p)break;
		for(int j=0,s=0;j<=c[i].size();++j)
		{
			f[j]+=s;
			if(j<c[i].size())s+=c[i+1][0]-c[i][c[i].size()-j-1];
		}
	}
	return f[0];
}
```
