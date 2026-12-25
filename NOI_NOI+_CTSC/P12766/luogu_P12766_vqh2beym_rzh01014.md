## 做法：
可以先看部分分，发现有 $b\leq 10^7$，易发现这部分可以使用枚举约数的调和级数来求解。

剩下的就是 $b > 10^7$ 的情况了。由于题目是约数与位数之间的关系，那我们可以对位数进行分类讨论：

- $10^7 \leq b \leq 10^8$，即要求 $d(n)=8$。对于 $d(n)=\prod_{i=1}{k_i+1}$，故可以枚举质因数。发现只有三种情况，令 $x=k_1,y=k_2,z=k_3$。
  
  1. $n=x\times y\times z$。
  2. $n=x^3\times y$。
  3. $n=x\times y^3$。
  
- $10^8 \leq b \leq 10^9$，即要求 $d(n)=9$。同上一种情况一样考虑。发现只有两种情况，令 $x=k_1,y=k_2$。

  1. $n=x^2\times y^2$。
  2. $n=x^8$。

大胆猜测满足该条件的数不会太多，可以开个数组记录下来。实际上只有大约 $2\times10^7$ 个，在排序之后进行二分查找即可。
## code：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e7,M=2e8+5,K=1e8;
int n,T,sum[N+5],cntt[N+5],prime[N<<2],ans[N<<2],cnt,tot;
int a,b;
bool vis[M];
void init() {
	for(int i=1; i<=N; i++) {
		for(int j=1; j*i<=N; j++) cntt[j*i]++;
	}
	ans[++tot]=1;
	int noww=10,nowww=1;
	for(int i=2; i<=N; i++) {
		if(i==noww) noww*=10,nowww++;
		if(nowww==cntt[i]) ans[++tot]=i;
	}
	sum[N]=sum[N-1];
	for(int i=2; i<M; i++) {
		if(!vis[i]) {
			vis[i]=1;
			prime[cnt++]=i;
		}
		for(int j=0; j<cnt; j++) {
			if(prime[j]*i>M) break;
			vis[i*prime[j]]=1;
			if(i%prime[j]==0) break;
		}
	}
	long long x,y,z;
	for(int i=0; i<cnt; i++) {
		x=prime[i];
		if(x*prime[i+1]*prime[i+2]>K) break;
		for(int j=i+1; j<cnt; j++) {
			y=prime[j];
			if(x*y*prime[j+1]>K) break;
			for(int k=j+1; k<cnt; k++) {
				if(x*y*prime[k]<N) continue;
				if(x*y*prime[k]>K) break;
				ans[++tot]=x*y*prime[k];
			}
		}
	}
	for(int i=0; i<cnt; i++) {
		x=prime[i];
		if(x>1e2) break;
		for(int j=i+1; j<cnt; j++) {
			y=prime[j];
			if(x*x*x*y<N) continue;
			if(x*x*x*y>K) break;
			ans[++tot]=x*x*x*y;
		}
	}
	for(int i=0; i<cnt; i++) {
		x=prime[i];
		if(x>1e2) break;
		for(int j=i+1; j<cnt; j++) {
			y=prime[j];
			if(x*y*y*y<N) continue;
			if(x*y*y*y>K) break;
			ans[++tot]=x*y*y*y;
		}
	}
	for(int i=0; i<cnt; i++) {
		x=prime[i];
		if(x*x*x*x*x*x*x<N) continue;
		if(x*x*x*x*x*x*x>K) break;
		ans[++tot]=x*x*x*x*x*x*x;
	}
	for(int i=0; i<cnt; i++) {
		x=prime[i];
		if(x>3e2) break;
		for(int j=i+1; j<cnt; j++) {
			y=prime[j];
			if(x*y*x*y<K) continue;
			if(x*x*y*y>1e9) break;
			ans[++tot]=x*x*y*y;
		}
	}
	for(int i=0; i<cnt; i++) {
		x=prime[i];
		if(x*x*x*x*x*x*x*x<K) continue;
		if(x*x*x*x*x*x*x*x>1e9) break;
		ans[++tot]=x*x*x*x*x*x*x*x;
	}
	sort(ans+1,ans+1+tot);
}
inline int solve(int r) {
	return upper_bound(ans+1,ans+1+tot,r)-ans-1;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>T;
	init();
	while(T--) {
		cin>>a>>b;
		cout<<solve(b)-solve(a-1)<<"\n";
	}
	return 0;
}
```
