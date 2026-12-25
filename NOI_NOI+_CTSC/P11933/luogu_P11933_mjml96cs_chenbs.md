一道计算几何 + DP。

首先 DP 显然是一维的，令 $f_i$ 为修路修到 $i$ 点所需的最短路径，那么 $f_i = \min_{1 \le j < i-1}({f_j + \sqrt{(x_i-x_j)^2 +(y_i-y_j)^2} + T \times d_{i,j}})$，其中 $d_{i,j}$ 表示 $i$ 到 $j$ 穿过了多少次河（贴着河修另外处理）。

接下来讲述快速处理 $d$ 数组。

![](https://cdn.luogu.com.cn/upload/image_hosting/d9s8gfo7.png)

此处将 $x$ 和 $y$ 交换，方便等会计算斜率。我们注意到：线段 $JI$ 能穿过中间的线段 $AB$，当且仅当 $JI$ 的斜率在 $AI$ 与 $BI$ 之间，所以，设当前处理到 $i$，只需要将 $i$ 前面的点按照到 $i$ 的斜率排序，然后用树状数组区间加单点求值即可。

但是有一个问题，边界到底有没有穿过呢？我们看下面两张图。

![](https://cdn.luogu.com.cn/upload/image_hosting/yqguypzt.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/7jxpsrnn.png)

它们都是 $j$ 到 $i$ 的转移，但是显然穿过的次数不同。所以我们需要更改 DP 状态。

最终方案如下：令 $f_{i,0}$ 为从河的上方到达 $i$ 点的最优花费，$f_{i,1}$ 为从河的下方到达 $i$ 点的最优花费。转移时根据 $i-1$ 到 $i$ 的斜率以及 $j$ 到 $j+1$ 的斜率进行分类讨论即可。时间复杂度 $O(n^2 \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, x[1505], y[1505], t[1505];
double T;
#define lowbit(x) (x&-x)
void add(int x, int v) {
	while(x<=n) t[x]+=v, x+=lowbit(x);
}
int get(int x) {
	int s=0;
	while(x) s+=t[x], x-=lowbit(x);
	return  s;
}
int base;
bool cmp(int i, int j) {
//	(y[base]-y[i])/(x[base]-x[i]) > (y[base]-y[j])/(x[base]-x[j]);
	return 1ll*(y[base]-y[i])*(x[base]-x[j]) > 1ll*(y[base]-y[j])*(x[base]-x[i]);
}
double dis(int i, int j) {
	return sqrt(1ll*(x[i]-x[j])*(x[i]-x[j])+1ll*(y[i]-y[j])*(y[i]-y[j]));
}
int a[1505], rnk[1505];
double f[1505][2]; // 修到 i 点上 / 下的最小代价
int main() {
	cin>>n>>T;
	for(int i=1; i<=n; i++) cin>>x[i]>>y[i], swap(x[i], y[i]);
	memset(f, 0x7f, sizeof f);
	f[1][0]=f[1][1]=0;
	for(int i=2; i<=n; i++) {
		for(int j=1; j<i; j++) a[j]=j;
		base=i;
		sort(a+1, a+i, cmp);
		for(int j=1; j<i; j++) rnk[a[j]]=j;
		memset(t,0,sizeof t);
		for(int j=i-2; j>=1; j--) {
			int l=rnk[j], r=rnk[j+1];
			if(l>r) swap(l, r);
			add(l+1, 1), add(r, -1);

			int to=cmp(j,i-1), from=cmp(j,j+1);
			f[i][to]=min(f[i][to], f[j][from]+get(rnk[j])*T+dis(j, i));
		}
		f[i][0]=min(f[i][0], f[i-1][0]+dis(i-1, i));
		f[i][1]=min(f[i][1], f[i-1][1]+dis(i-1, i));
		f[i][0]=min(f[i][0], f[i][1]+T);
		f[i][1]=min(f[i][1], f[i][0]+T);
//		printf("#%d %.3lf %.3lf\n",i,f[i][0],f[i][1]);
	}
	printf("%.9lf", min(f[n][0], f[n][1]));
}
```
