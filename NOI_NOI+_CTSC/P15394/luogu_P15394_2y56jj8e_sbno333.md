比较难处理是跨过整个全排列。

考虑直接算阶乘，然后每次跨过整个全排列就用期望算总体贡献，实现 $k$ 对 $n!$ 取模。

然后考虑 `next_permutation` 过程，要求复杂度是改变的数的个数。

从后向前，每次如果出现前面数比后面相邻那个小，那么就是那个数找到后面最小的比它大代替，然后剩下的升序排序。

考虑全排列可以按照这个去分若干段，每一段长度形如 $c!$，表示对 $c$ 长度后缀已经形成降序，现在在 $c+1$ 位置进行整次轮换，$c$ 正好第一个是小的，贡献是 $c$ 后面都贡献期望，前面不变。

每次找到这样的块，要求 $k$ 必须够用，然后做就行。

如果不够用或者返回假，那就操作单次，然后剩下慢慢折腾。

不过要计算后缀加上自己若干次，需要懒标记。

首先第一步取模复杂度是对的，是 $O(\frac{\log k}{\log\log k})$。

之后每一轮都是这个复杂度，返回假的操作单次最多一次，找到位置在 $O(\frac{\log k}{\log\log k})$ 更前面也是 $O(1)$ 次，然后 $k$ 再也够不上去了。

考虑每次在一个位置停留次数是后缀长度量级，然后 $O(\frac{\log k}{\log\log k})$ 个后缀都有所停留。

并且每次取到足够位置需要对前面跑。

于是就是 $O(n+(\frac{\log k}{\log\log k})^4)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int jc[1000009];
int p[200009];
int ans[200009];
int tg[200009];
int n,k;
void did(){
	for(int i=n;i>=1;i--){
		ans[i]+=tg[i]*p[i];
		tg[i-1]+=tg[i];
		tg[i]=0;
		if(i>1){
			ans[i-1]+=tg[i-1]*p[i-1];
			tg[i-2]+=tg[i-1];
			tg[i-1]=0;
		}
		
		if(p[i]>p[i-1]){
			if(i==1){
				for(int i=1;i<=n/2;i++){
					swap(p[i],p[n-i+1]);
				}
				for(int i=1;i<=n;i++){
					ans[i]+=p[i];
				}
				k--;
				return;
			}
		}else{
			continue;
		}
		if(k<jc[n-i+1]){
			k--;
			tg[i-2]++;
			for(int j=n;j>=i;j--){
				if(p[j]>p[i-1]){
					swap(p[j],p[i-1]);
					break;
				}
			}
			for(int j=i;j<=(n+i)/2;j++){
				swap(p[j],p[n-j+i]);
			}
			for(int j=i-1;j<=n;j++){
				ans[j]+=p[j];
			}
			return;
		}
		k-=jc[n-i+1];
		tg[i-2]+=jc[n-i+1];
		int sum;
		sum=0;
		for(int j=n;j>=i;j--){
			if(p[j]>p[i-1]){
				swap(p[j],p[i-1]);
				break;
			}
		}
		ans[i-1]+=p[i-1]*jc[n-i+1];
		for(int j=i;j<=n;j++){
			sum+=p[j];
		}
		for(int j=i;j<=n;j++){
			ans[j]+=jc[n-i]*sum;
		}
		return;
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	jc[0]=1;
	for(int i=1;i<=1000000;i++){
		jc[i]=jc[i-1]*i;
	}
	int ewewiew;
	cin>>ewewiew>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>p[i];
	} 
	bool fl;
	fl=0;
	for(int i=1;i<=n;i++){
		if(jc[i]>k){
			fl=1;
			break;	
		}
	}
	if(!fl){
		for(int i=1;i<=n;i++){
			ans[i]+=n*(n+1)/2*jc[n-1]*(k/jc[n]);
		}
		k%=jc[n];
	}
	while(k){
		did();
	}
	for(int i=n;i>=1;i--){
		ans[i]+=p[i]*tg[i];
		tg[i-1]+=tg[i];
	}
	for(int i=1;i<=n;i++){
		cout<<ans[i]<<endl;
	}
	return 0;
}
```
