### 分析

令 $m=\max h_i$。

首先显然的是可行的答案数最多为 $O(nm)$，因为值域就这么大。

考虑我们可以用以下方式构造出所有可行的盛水量：首先拿出最高和次高的木板，再从剩下的木板里选若干个木板夹在这两个木板之间。这个结构形成了一个接水的容器。继续从剩下的木板里选出一个最高的，然后选出若干木板夹在该木板与次高木板之间。一直重复上述操作，直到将木板用尽。可以证明，所有情况都能转化到这种情况来。

考虑这个东西接满水后形状类似于阶梯。将贡献拆开，用面积减去木板高度之和就是答案。先将木板从小到大排序，然后我们就能得到这个计算答案的式子：$\sum h_i c_i-\sum h_i$。其中 $c_i\le i,\sum c_i=n$。

这个东西就是背包。直接做是 $O(n^3m)$。考虑对于相同的木板，其约束是一样，没必要重复更新，因此我们排序后相同的木板等到最后一个再更新，这样复杂度就变成 $O(n^2m^2)$ 了。使用 bitset 可以变成 $O(\frac{n^2m^2}{w})$。

### 代码

代码非常简单。

```cpp
#include<bits/stdc++.h>
#define MAXN 2005
using namespace std;
int n,sum;
int a[MAXN];
bitset<MAXN*55>f[MAXN];
int T[MAXN*55];
int main(){
	ios::sync_with_stdio(0);
	cin>>n;
	for(int i=1;n>=i;i++)cin>>a[i],sum+=a[i];
	sort(a+1,a+n+1);
	sum-=a[n];a[n]=0;
	f[0][0]=1;
	for(int i=1;n>i;i++){
		if(a[i]==a[i+1])continue;
		for(int j=1;i>=j;j++){
			f[j]|=f[j-1]<<a[i];
		}
	}
	for(int i=sum;n*50>=i;i++)
		if(f[n-1][i])T[i-sum]=1;
		
	for(int i=0;n*50>=i;i++)
		if(T[i])cout<<i<<" ";
	cout<<endl;
}
```
