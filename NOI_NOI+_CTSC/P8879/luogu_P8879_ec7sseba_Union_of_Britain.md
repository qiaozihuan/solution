据说是 Hanghang 验的题。牛逼！为什么题解区都是一种做法？

如果所有 $b_i$ 都和 $\frac{a_i}{2}$ 相等，那是最好的。现在 $b$ 具有不降的要求，我考虑把后缀 $[L,n]$ 加上 $dx$，答案不应增加；因此：

$$\sum_{i=L}^n b_i-\frac{a_i}2\ge 0$$

然而，在 $L=1$ 或者 $b_L>b_{L-1}$ 的位置减去 $dx$ 再结合上面的式子将得到：

$$\sum_{i=L}^n b_i-\frac{a_i}2= 0$$

因此，任何一个连续相等段全都取 $\frac{a}{2}$ 的平均值。根据不等式还得到：第一个 $b$ 一定 $\le \frac a2$。

在调整过程中，容易证明我一定不会拆开某一段。因此，我只需考虑一个下降的数对前面数的改变；

方法是不断向前取平均值直到满足递增性质。

我们证明这是最优的：如果不取足够，不符合条件（为什么不此时调整前面的，类似地参见下一段）；取多了，不符合第一个 $b\le \frac a2$ 的条件。

正好取在这个位置 $p$ 的时候，注意到此时对 $1\sim p-1$ 的递增限制变严了，如果有 $1\sim p-1$ 的改变一定可以在上一次执行，因此 $1\sim p-1$ 不会改变。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e6+5;
double A[maxn],s[maxn],b[maxn];
int n;
stack<pair<int,int> > st;
double calc(pair<int,int> p){
	return (s[p.second]-s[p.first-1])/(p.second-p.first+1);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>A[i];A[i]/=2;
		s[i]=s[i-1]+A[i];
	}
	for(int i=1;i<=n;i++){
		int l=i;
		while(st.size()&&calc(st.top())>calc({l,i})){
			l=st.top().first;
			st.pop();
		}
		st.push({l,i});
	}
	while(!st.empty()){
		pair<int,int> p=st.top();
		for(int i=p.first;i<=p.second;i++)b[i]=calc(p);
		st.pop();
	}
	double ans=0;
	for(int i=1;i<=n;i++)ans+=b[i]*(b[i]-2*A[i]);
	printf("%.10lf\n",ans);
	return 0;
}

```
