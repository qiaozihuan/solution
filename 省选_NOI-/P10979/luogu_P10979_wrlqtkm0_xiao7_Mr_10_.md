哦豁，这个题找到了。同学说他 $O(n^2)$ 过去了难绷。

我们设 $f_i$ 表示前 $i$ 个任务的花费，考虑**费用提前计算**思想，我们把对后续有影响的机器的启动费用先算了。

有 $f_{i}= \min(f_j+t_i\times(c_i-c_j)+s\times(s_n-s_i))$。

其中数组 $c$ 和 $t$ 都是经过前缀和后的注意。 

这样你就可以通过弱化版 P2365 了，但是据说这题好像也能过。

不会斜率优化的请移步模板题。

我们显然化简后令注意到形如点 $(c_i,f_i)$ 然后斜率为 $s+t_i$ 的直线，然后暴力斜优即可。

这里用的是二分，个人习惯。也可以过加强版，时间复杂度 $O(n \log n)$。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+5;
int n,f[N],sum1[N],sum2[N],tail,q[N],l;
inline int find(int x){
	int l1=1,r1=tail,ans=-1;
	while(l1<=r1){
		int mid=(l1+r1)>>1;
		if(f[q[mid+1]]-f[q[mid]]<(sum1[x]+l)*(sum2[q[mid+1]]-sum2[q[mid]]))l1=mid+1;
		else ans=mid,r1=mid-1;
	}
	if(ans==-1)return q[1];
	return q[ans];
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> l;
	for(int i = 1;i <= n;i++){
		cin >> sum1[i] >> sum2[i];
		sum1[i]+=sum1[i-1];
		sum2[i]+=sum2[i-1];
	}
	memset(f,0x3f,sizeof(f));
	q[++tail]=f[0]=0;
	for(int i = 1;i <= n;i++){
		int id=find(i);
		f[i]=f[id]+sum1[i]*(sum2[i]-sum2[id])+l*(sum2[n]-sum2[id]);
		while(tail>1&&(f[q[tail]]-f[q[tail-1]])*(sum2[i]-sum2[q[tail]])>=(f[i]-f[q[tail]])*(sum2[q[tail]]-sum2[q[tail-1]]))tail--;
		q[++tail]=i;
	}
	cout << f[n];
	return 0;
}
```
