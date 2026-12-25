考虑什么时候选择结束。如果有多个结束位置，那么从这些位置开始直接跳下去会最优，其他位置则一直走直到到达一结束位置并跳下去最优。

如果我们已经知道了若干个结束位置，怎么算夹在中间的位置的答案呢？如果记 $dp_i$ 表示 $i$ 位置的答案，两边最近的结束位置为 $l,r$，那么 $dp_l=f(l),dp_r=f(r),f_i=\frac{1}{2}f_{i-1}+\frac{1}{2}f_{i+1}$，发现两边的值已经知道，且函数所有点共线，带入直线就能求出所有值了。

现在只需要判断一个位置是否是结束位置了。以下标为横轴，$f$ 为纵轴建系，如果一个位置是不是结束位置，证明其两边各找一个点，它们的连线在该位置处大于该点的 $f$，即该位置在上凸包之下。那么是结束位置肯定构成了一个上凸包，可以通过找出凸包的方式找到结束位置。

代码如下：
```cpp
#include<bits/stdc++.h>
#define ll long long
#define for_(a,b,c) for(int a=b;a<=c;++a)
using namespace std;
int n;
const int N=1e5+10;
ll w[N],f[N],st[N],tp=1;
bool stp[N];
int main(){
	cin>>n;
	for_(i,1,n)cin>>w[i];
	for_(i,1,n+1){
		while(tp>=2&&(w[i]-w[st[tp]])*(st[tp]-st[tp-1])>=(w[st[tp]]-w[st[tp-1]])*(i-st[tp]))--tp;
		st[++tp]=i;
	}
	for_(i,1,tp)stp[st[i]]=1;
	int cur=1;
	for_(i,1,n){
		if(stp[i]){cout<<w[i]*100000<<"\n";++cur;continue;}
		ll x=st[cur],y=st[cur+1];
		ll ans_i=((y-i)*w[x]+(i-x)*w[y])*100000/(y-x);
		cout<<ans_i<<"\n";
	}
	return 0;
}
```
