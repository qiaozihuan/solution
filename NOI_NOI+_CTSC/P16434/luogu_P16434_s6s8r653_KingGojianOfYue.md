讲一下我的唐诗 Sub3 做法。

不考虑值域，强行塞 $2^0,2^1,2^2,\dots,2^{30}$。对于从左到右扫是否 $a_{i}+a_{i+1}\ge a_{i+2}$，容易证明如果是的话那么该数的二进制有 $i+1$ 位，然后很容易二分出来。

但是显然不能搞 $2^{30}$，我们不妨塞 $10^9$ 然后通过二进制硬凑出来，可能数稍小一些使得搞出来的数 $<2^{30}$，但数小时肯定不影响。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int compare_tastiness(std::vector<int> S1, std::vector<int> S2);
std::vector<int> bake_cakes(int N, int W, int K)
{
	vector<int>v;
	if(K==100)return v.resize(100),iota(v.begin(),v.end(),1),v;
	if(K==1)return v.assign(2,1),v;
	if(K==30){for(int i=0;i<30;++i)v.emplace_back(1<<i);v.emplace_back(1e9);return v;}
	return v.resize(2187),iota(v.begin(),v.end(),1),v;
}
inline vector<int>cal(int i){
	if(i!=29)return {i+2};
	vector<int>v;int k=(1<<30)-1e9;
	for(int i=0;i<29;++i)if((k>>i)&1)v.emplace_back(i); 
	return v.emplace_back(31),v;
}
int find_tastiness(int m, int W, int K)
{
	if(K==100)for(int i=1;;++i)if(compare_tastiness({i-1},{i})==0)return i;
	if(K==1)return 2+compare_tastiness({2},{0,1});
	if(K==30){
		int i=29,now,as;vector<int>v;
		for(;;--i)if(compare_tastiness({i,i+1},cal(i))>=0)break;
		for(now=1<<i,v.emplace_back(i),as=i+1,--i;i>=0;--i)
			v.emplace_back(i),(compare_tastiness({as},v)>=0)?(now|=1<<i):(v.pop_back(),1);
		return now;
	}int l=1,r=2187,s=729,mid1,mid2,x;
	while(s)x=compare_tastiness({mid1=l+s-1,mid2=r-s},{l-1,r})*s,l=mid1+x+1,r=mid2+x,s/=3;
	return l;
}
```
