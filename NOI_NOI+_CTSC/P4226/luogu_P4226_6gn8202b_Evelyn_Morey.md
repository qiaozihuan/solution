可以发现这个贪心会一步步从大到小拆掉 $p$ 中小于 $b$ 的因子。

我们要抓住性质：**从大到小**。

这意味着某些情况下通过匹配质因子获得最小值的情况贪心就会错误。

就比如说样例，样例中的 $216=2\times2\times2\times3\times3\times3$，通过匹配质因子可以得到 $666$，但是从大到小去掉小于 $b=9$ 的因子就会得到 $3338$，就是错误的情况。

那什么情况下匹配能获得更小的 $n$ 呢？仔细观察样例会发现，最终答案的 $n$ 有三位且三位上的数字也是相同的。将位上的数字分解质因数后有两个质因子。

然后呢？要怎么**骗**贪心呢？这个肯定得在两个质因子上下功夫了。

首先设两个质因子分别为 $x$（小的）和 $y$（大的），我们需要保证 $x\times y<b$，否则非法。

接下来我们来看这个样例是怎么骗到贪心的，会发现最后一位的值恰好是 $x^3<b$，其余三位都是 $y$，从中可以再发现两条限制，一条是 $x^3<b$，另一条是 $y^2\ge b$（因为如果是 $y^2<b$ 的话贪心就只有三位而且第一位比匹配的要小），那么我们就有了三条限制：

* $x\times y<b$

* $x^3<b$

* $y^2\ge b$

找出合法的**质数** $x$ 和 $y$ 后输出（共三位，三位的值都是 $x\times y$）即可。

完了吗？还没有，还有无解的情况呢！

可以发现样例中的 $b=8,10$ 的情况是无解的，为什么呢？那就是没有符合前面三种情况的两个质数呗，那怎么办？经过暴力的模拟我们发现在 $b\ge 126$ 的情况下必定有满足情况的质数，那小于的怎么办呢？发现小于的情况 $b$ 很小，小到支持 $O(n^4)$ 计算，所以暴力就好了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5;
int t,n,prim[N+10],mark[N+10],cnt;
void init(){
	for(int i=2;i<=N;i++){
		if(!mark[i])prim[++cnt]=i;
		for(int j=1;j<=cnt&&i*prim[j]<=N;j++){
			mark[i*prim[j]]=1;
			if(i%prim[j]==0)break;
		}
	}
}
bool check(int x,int y,int z){
	int vl=x*y*z,num=0;
	for(int i=n-1;i>=2;i--){
		while(vl%i==0)vl/=i,num++;
	}
	if(num>3)return 1;
	else return 0;
}
void solve1(){
	for(int i=n-1;i>=1;i--){
		for(int j=n-1;j>=1;j--){
			for(int k=n-1;k>=1;k--){
				if(check(i,j,k)){
					cout<<"3 "<<i<<" "<<j<<" "<<k<<"\n";
					return;
				}
			}
		}
	}
	cout<<"-1\n";
	return;
}
void solve2(){
	int x,y;
	for(int i=1;i<=cnt;i++){
		if(prim[i]*prim[i]*prim[i]>=n){
			x=prim[i-1];
			break;
		}
	}
	for(int i=1;i<=cnt;i++){
		if(prim[i]*prim[i]>=n){
			y=prim[i];
			break;
		}
	}
	cout<<"3 "<<x*y<<" "<<x*y<<" "<<x*y<<"\n";
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	init();
	cin>>t;
	while(t--){
		cin>>n;
		if(n<=125)solve1();
		else solve2();
	}
	return 0;
}
```
