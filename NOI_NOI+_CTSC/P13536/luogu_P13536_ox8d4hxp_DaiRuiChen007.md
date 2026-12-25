[Problem Link](https://www.luogu.com.cn/problem/P13536)

简单分析一下 $i-j,k-j$ 的关系，然后枚举 $a_i,a_j,a_k$ 对应那种情况，注意到只有 $a_i=k-j,a_j=k-i,a_k=j-i$ 的情况较难计数，其他情况都能枚举其中一个元素然后直接算出另外两个。

考虑 $a_i=k-j,a_j=k-i$ 得到 $a_i-i=a_j-j$，$a_j=k-i,a_k=j-i$ 得到 $a_j+j=a_k+k$。

如果枚举 $j$，那么就是在过 $(j,a_j)$ 的斜率为 $\pm 1$ 的直线上分别找一个点 $(i,k)$ 使得 $k-i=a_j$。

考虑所有斜率为 $-1$ 的直线，按其大小根号分治，如果点数 $\le\sqrt n$ 暴力枚举 $(j,k)$ 判断。

对于剩下的 $j$，暴力枚举 $i$，由于同一条直线上的点 $a_j-j$ 必定不同，因此每条直线均摊访问 $\mathcal O(n)$ 个 $i$，复杂度可以接受。

时间复杂度 $\mathcal O(n\sqrt n)$。

代码：

```cpp
#include<bits/stdc++.h>
#include "triples.h"
#define ll long long
using namespace std;
const int MAXN=2e5+5;
int n,a[MAXN]; ll ans=0;
void sol() {
	for(int i=1,x,y;i<=n;++i) {
		//(2x,x,x)
		if(a[i]%2==0&&i+a[i]<=n&&a[i+a[i]/2]==a[i]/2&&a[i+a[i]]==a[i]/2) ++ans;
		//(x+y,x,y) (y,x,x+y)
		if(i-a[i]>=1) {
			y=a[i-a[i]]-a[i],ans+=y>a[i]&&i+y<=n&&a[i+y]==y;
			y=a[i-a[i]],ans+=y>a[i]&&i+y<=n&&a[i+y]==a[i]+y;
		}
		//(x+y,y,x) (x,y,x+y) (x,x+y,y)
		if(i+a[i]<=n) {
			x=a[i+a[i]],ans+=x<a[i]&&i-x>=1&&a[i-x]==a[i]+x;
			x=a[i+a[i]]-a[i],ans+=0<x&&x<a[i]&&i-x>=1&&a[i-x]==x;
			y=a[i+a[i]]-a[i],ans+=a[i]<y&&i+a[i]+y<=n&&a[i+a[i]+y]==y;
		}
	}
}
int c[MAXN*2],h[MAXN*2],Q[MAXN];
ll count_triples(vector<int>H) {
	n=H.size();
	for(int i=1;i<=n;++i) a[i]=H[i-1];
	int B=sqrt(n);
	for(int i=1;i<=n;++i) ++c[i+a[i]];
	for(int i=n;i>=1;--i) if(c[i+a[i]]<=B) {
		Q[i]=i,swap(Q[i],h[i+a[i]]);
		for(int j=Q[i];j;j=Q[j]) ans+=i-a[j]>=1&&a[i-a[j]]==j-i;
	}
	memset(h,0,sizeof(h));
	for(int i=1;i<=n;++i) {
		Q[i]=i,swap(Q[i],h[a[i]-i+n]);
		if(c[i+a[i]]>B) {
			for(int j=Q[i];j;j=Q[j]) ans+=i+a[j]<=n&&a[i+a[j]]==i-j;
		}
	}
	sol(),reverse(a+1,a+n+1),sol();
	return ans;
}
vector<int>construct_range(int M,int K){ return {}; }
```
