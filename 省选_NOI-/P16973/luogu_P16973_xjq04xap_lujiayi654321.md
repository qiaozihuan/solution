## Solution
最小化剪切次数等价于最大化合并次数。

看到数据范围先进行离散化（后文中 $h_i$ 均已离散化），然后显然可以把等高连续段合并成一点。

根据题意，身高矮的一定在高的前面，考虑按照身高从矮到高进行 DP。

设 $f_i$ 表示**将 $\le h_i$ 的数全部处理好，并且恰好以 $h_i$ 结尾的最大合并次数**，容易发现只有首尾是特殊的。
> 定义集合 $S_V=\{i\mid h_i=V\}$。
- 对于只存在一个身高 $h_i$ 的情况：$h_i$ 既作头也作尾。直接剪切 $h_i$ 并和前面的某个数粘贴不贡献合并次数，即 $f_i=\max\limits_{j\in S_{h_i-1}}f_j$；但如果 $h_{i-1}+1=h_i$，那么可以合并 $h_{i-1}$ 和 $h_i$，即 $f_i=f_{i-1}+1$。两者取较大值即可。
- 对于存在多个相等的身高 $h_i$ 的情况：钦定 $h_i$ 为结尾，则其它任意一个与 $h_i$ 相等的身高均可作为开头。直接剪切的情况同上，考虑什么时候能够合并：$\forall j\in S_{h_i}$，若 $h_{j-1}+1=h_j$，我们称位置 $j$ 为**潜在合并点**。
  
  对于 $f_i$，由于我们已经钦定了 $h_i$ 为结尾，所以即使 $i$ 为一个潜在合并点，也不能将它与前一个数合并（否则剩下的等于 $h_i$ 的数无法插入）。维护潜在合并点合并之后贡献的最大值和非严格次大值，如果 $f_i$ 没有和最大值冲突，即 $i$ 不是潜在合并点或 $f_{i-1}+1$ 不等于最大值，就取最大值；否则取次大值。

具体实现时，我们用邻接表记录相同的 $h$ 值，然后按值从小到大 DP。注意处理身高为 $1$ 时不能向前合并的边界情况。

离散化时间复杂度 $\mathcal O(n\log n)$，DP 时间复杂度 $\mathcal O(n)$，瓶颈在于离散化。
## Code
:::success[[AC](https://www.luogu.com.cn/record/296223541) Code]
```cpp
#include <cstdio>
#include <unordered_map>
#include <vector>
#include <algorithm>
#include <cstring>
#define re register
#define all(list) for(auto it=list.begin();it!=list.end();++it)
inline int read() {
	re int x=0; re char c; while((c=getchar())<'0');
	do x=(x<<1)+(x<<3)+(c^48); while((c=getchar())>'-');
	return x;
}
const int N=1e6+6,INF=-0x3f3f3f3f;
int h[N],a[N],f[N];
std::unordered_map<int,int> b;
std::vector<int> g[N];
inline void Max(int &a,int b) {if(a<b) a=b;}
int main()
{
	int n,tot=0; scanf("%d",&n);
	for(re int i=0;i!=n;h[i]=a[++i]=read());
	std::sort(a+1,a+n+1);
	for(re int i=1;i<=n;++i)
		if(a[i]!=a[i-1]) b[a[i]]=++tot;
	for(re int i=1;i<=n;++i)
		g[h[i]=b[h[i]]].push_back(i);
	memset(f,-0x3f,(n+1)*sizeof(int));
	all(1[g]) f[*it]=0;
	for(re int i=1;i!=tot;)
		// 单个情况
		if(g[++i].size()==1) {
			int u=g[i][0];
			all(g[i-1]) Max(f[u],f[*it]);
			if(h[u-1]+1==h[u]) Max(f[u],f[u-1]+1);
		}
		// 多个情况
		else {
			int mx=0,mx1=INF,mx2=INF,p=0;
			all(g[i-1]) Max(mx,f[*it]);
			all(g[i]) {
				int u=*it;
				if(h[u-1]+1==h[u]) {
					int val=f[u-1]+1;
					if(mx1<val) mx2=mx1,mx1=val,p=u;
					else if(mx2<val) mx2=val;
				}
			}
			all(g[i]) {
				int u=*it; f[u]=mx;
				Max(f[u],u!=p?mx1:mx2);
			}
		}
	int ans=0;
	for(re int i=0;i!=n;) Max(ans,f[++i]);
	for(re int i=1;i!=n;++i) if(h[i]==h[i+1]) ++ans;
	printf("%d",n-1-ans);
	return 0;
}
```
:::
