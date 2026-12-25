模拟赛 T1。场上只会 $O(n^3\log n)$ 的做法。

这题其实有一个 $O(n^2\log n)$ 的做法。

首先一个结论是，众人拾柴火焰高，所有人肯定去一个地方演讲。因为天数可以是浮点数，那么去同一个地方演讲肯定不劣。并且可能存在一个人讲完然后还有一个人没讲的情况出现。所以感性理解一下，这个结论是对的。

那么我们明显有一个 $O(n^4)$ 的做法。贪心地将 $b$ 比较小的往前排，然后优先选 $b$ 比较小的作为协助者。但是要注意，可能存在 $b$ 比较小但是也排在前面，可其的 $a$ 更小的情况。这个时候优先选协助者反而更劣。此时我们可以将这个贪心方式和 dp 结合。

设 $f_{i,j,k}$ 表示考虑了前 $i$ 个人，有 $j$ 个地方拿协助者与选票，$k$ 个地方只拿选票，剩下地方什么都不拿。枚举最终协助者的总人数，然后大力转移即可。

然后我们会发现一个事情：随着 $l$ 递增，最终的最小值先减小后增加。单峰函数求峰值我们可以使用三分法。然后这样复杂度就降到了 $O(n^3\log n)$，但还是不足以通过本题。

稍微证明一下这个单峰正确性。因为你贪心的选择了前面的协助者，随着协助者的增加，你得到选票与协助者的速率会增加。

一个显然的结论是，如果上一次你选了 $l$ 个协助者，这次枚举到你要选 $l+1$ 个协助者，那么必然是从上一次的 $l$ 个协助者的基础上继续选下去的。

当你的速率与为了得到协助者所做的多余努力，达到饱和的时候，便就是峰值的出现时刻。此后做出的多余努力更多，但是增加的速率仍然是以 $1$ 递增，并且这个函数变缓幅度变小，重新上升。

那么回归正题，要如何把这个复杂度降成 $O(n^2\log n)$ 呢？首先，要想降低复杂度，那么显然是要把状态数先降下来。三维状态不可能在三次方以内转移。

可以这样考虑：我们设 $f_{i,j}$ 表示考虑前 $i$ 个地点，选取了 $j$ 个协助者的最小代价。

首先我们可以这样分割选择：肯定是首先选取一堆协助者+一堆票，然后选取一堆票+一堆不选。这个东西用贪心是好证的，因为你要选的 $b$ 只能在前面选，在后面的 $b$ 必然不优，这个前面就有提及。

所以我们用贪心的方式进一步优化了我们的 dp 转移。然后对于后面的 $k-i$ 个地点，只要拿到 $k-i$ 个选票即可。根据贪心思维，我们肯定优先选选票代价最低的 $k-i$ 个。这件事情我们直接排序然后后缀和预处理一下即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=505;
int n,k;
bool f1;
struct node{
	double x,y;
	friend bool operator < (node x,node y){
		if(x.y<0&&y.y<0)return x.x<y.x;
		if(y.y<0)return 1;
		if(x.y<0)return 0;
		return x.y==y.y?x.x<y.x:x.y<y.y;
	}
}a[maxn];
namespace Noel{
	double f[maxn][maxn],sum[maxn][maxn],t[maxn];
	void init(){
		for(int i=n;i>=1;i--){
			t[n-i+1]=a[i].x;
			sort(t+1,t+n-i+1+1);
			for(int j=1;j<=n-i+1;j++)
				sum[i][j]=sum[i][j-1]+t[j];
			for(int j=n-i+2;j<=n;j++)
				sum[i][j]=1e9;
		}
	} 
	double check(int l){
		double ans=10000000.0;
		for(int i=0;i<=n;++i)
			for(int j=0;j<=l;++j)
				f[i][j]=100000000.0;
		f[0][0]=0;
		for(int i=1;i<=n;++i){
			for(int j=0;j<=l;++j)
				f[i][j]=min(f[i][j],f[i-1][j]+a[i].x/(l+1));
			for(int j=1;j<=l;++j)
				if(a[i].y>=0.0)f[i][j]=min(f[i][j],f[i-1][j-1]+a[i].y/j);
		}
		for(int i=l;i<=n;i++)
			ans=min(ans,(f[i][l]+sum[i+1][k-i]/(l+1)));
		return ans;
	}
	double find(){
		double ans=2e9;
		int l=0,r=k;
		double k1=0,k2=0;
		while(l<r){
			int lmid=l+(r-l)/3,rmid=r-(r-l)/3;
			k1=check(lmid),k2=check(rmid);
			if(k1<=k2)r=rmid-1;
			else l=lmid+1;
		}
		return min(k1,k2);
	}
}
bool f2;
int main(){
	scanf("%d%d",&n,&k);
	for(int i=1;i<=n;i++)
		scanf("%lf%lf",&a[i].x,&a[i].y);
	sort(a+1,a+n+1);
	Noel::init();
	printf("%.6lf\n",Noel::find());
	return 0;
}
```
