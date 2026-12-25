题意转化为，能否把排序后的序列划分为两个递增且凸的子序列，分别拼在最小值左右。

考虑 dp 到 $i$ 时只需要记录左侧最大的两个点，和右侧最大的两个点。

不妨钦定右侧最大点为 $i$，此时必有 $i-1$ 为左侧最大点或右侧次大点，但是这样还有两个没有确定的位置，这很不好。

所以钦定左侧最大点为 $i-1$，此时 $i-2$ 必然为一侧的次大点，此时已经确定了两个最大点，剩下的那个未知次大点必然越大越好，可以直接计入 dp 值。

总结一下：

记 $f_i$ 为，只考虑了 $1\sim i$，右边子序列最高点为 $i$，次高点为 $i-2$，左边子序列最高点为 $i-1$，次高点最高为 $f_i$；

记 $g_i$ 为，左边子序列次高点为 $i-2$，右边子序列次高点最高为 $g_i$。

这样可以就直接转移了，枚举 $i+1$ 填在哪里：

如果填左边就转移到 $f_{i+1}$；

如果填右边，枚举 $j$ 使得 $i\sim j$ 为凸，并且 $j+1$ 填左边是合法的，转移到 $g_{j+1}$。

在原序列中预处理出 $b_i$ 表示 $i$ 后面最远的使得 $i\sim b_i$ 为凸的点。

显然对于一个 $i$，合法的 $j$ 为一个区间，这个区间的右端点为 $b_i$，可以轻易使用线段树优化到 $O(n\log n)$。

但是我们有更有趣的做法：直接使用 $O(n^2)$ 暴力，发现他[通过了还非常快](https://www.luogu.com.cn/record/303318806)。

:::info[代码]
```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
	char ch=gc();
	for(;ch<'0'||ch>'9';ch=gc());
	for(x=0;ch>='0'&&ch<='9';ch=gc())
		x=(x<<1)+(x<<3)+(ch^48);
}
constexpr int _=3e5+5;
int n,a[_],mn,m,b[_],f[_],g[_];
inline void Max(int &x,int y){x<y&&(x=y);}
void Diving1(){
	rd(n);mn=1e9;
	for(int i=1;i<=n;++i)rd(a[i]),mn=std::min(mn,a[i]);
	a[++n]=mn;std::sort(a+1,a+n+1);a[++n]=2e9;
	for(int i=1,j=2;i<=n;++i){
		f[i]=g[i]=0;
		if(j<n&&j==i)++j;
		for(;j<n&&a[j+1]-a[j]>=a[j]-a[j-1];++j);
		b[i]=j;
	}
	for(int i=3;i<=n;++i)if(a[i]^a[1]){f[i]=g[i]=1;m=i;break;}
	for(int i=m;i<n;++i){
		if(f[i]){
			if(a[i+1]-a[i-1]>=a[i-1]-a[f[i]])Max(f[i+1],i-2);
			if(a[i+1]-a[i]>=a[i]-a[i-2]){
				for(int j=i+2;j<=b[i]+1;++j)if(a[j]-a[i-1]>=a[i-1]-a[f[i]])
					Max(g[j],i-1);
			}
		}
		if(g[i]){
			if(a[i+1]-a[i-1]>=a[i-1]-a[i-2])Max(f[i+1],g[i]);
			if(a[i+1]-a[i]>=a[i]-a[g[i]]){
				for(int j=i+2;j<=b[i]+1;++j)if(a[j]-a[i-1]>=a[i-1]-a[i-2])
					Max(g[j],i-1);
			}
		}
		if(f[n]||g[n])break;
	}
	if(f[n]||g[n])printf("YES\n");
	else printf("NO\n");
}
int main(){
	int T;rd(T);
	for(;T;--T)Diving1();
}
```
:::

要把这份代码卡到 $O(n^2)$ 似乎是很容易的：构造一个远大于 $i$ 的 $b_i$ 即可。

对于 $j\in[i,b_i)$，有 $b_j=b_i$，那么对于一个相同 $b_i$ 的极长段，把转移分为两类：

第一类是段的开头，这样的转移总和为 $O(n)$。

第二类是段的中间，考虑在 $i\sim b_i$ 中任取两个数 $x,y$，其中 $x\ge y+2$，并且 $y\sim x$ 是凸的。

如果在 $x$ 要进入枚举 $j$ 转移的循环，必须满足 $a_{x+1}-a_x\ge a_x-a_y$，但是 $a_x-a_y\ge2(a_{y+1}-a_x)$，斜率直接翻倍了，而斜率不能超过值域 $V$，于是这份代码的复杂度为 $O(n\log n+n\log V)$。
