# 题目描述
给你一个序列 $a$，要求不断删去其中一个元素，使其变为一个不降序列，求方案数。

# 题解
## 思路
首先，我们考虑在整个序列转化为一个不降序列的过程中，$a$ 序列没有出现过不降的情况，合法方案数为总方案数减去非法方案数。

设转化为长度为 $i$ 的不降序列共有 $g_i$ 种，那么 $g_i\times (n-i)!$ 即为总方案数。不合法的就是从长为 $i+1$ 的不降序列转移而来的情况，$g_{i+1}\times (n-i-1)!\times (i+1)$ 即为不合法方案数。则合法方案数即为两者之差。

接下来问题就是如何求 $g_i$ 了。

考虑用 dp 来求。设 $dp_{i,j}$ 表示的是前 $i$ 个数中，选择了 $j$ 个且包括 $a_i$ 的方案数。则转移方程为 $dp_{i,j}=\sum_{k=1}^{i} dp_{k,j-1}\times (a_k\le a_i)$。则 $g_i=\sum_{j=1}^{n}dp_{j,i}$。

但是在求 $g$ 的过程中，复杂度为 $O(n^3)$ 显然过不了。我们关注到，转移到 $dp_{i,j}$ 的所有 $k$ 都满足 $k\le i$ 且 $a_k\le a_i$，那么我们可以用树状数组维护所有满足这两个条件的 $dp$ 值的和。复杂度 $O(n^2\log n)$。

## Code:

```cpp
#include<bits/stdc++.h>
#define N 2005
#define lowbit(x) (x&(-x))
#define mod 1000000007
#define int long long
using namespace std;
int n,a[N],g[N],f[N][N],num[N],ans;
int t[N];
void add(int x,int d){
	while(x<=n){
		t[x]+=d;
		t[x]%=mod;
		x+=lowbit(x);
	}
}
int query(int x){
	int ans=0;
	while(x>0){
		ans+=t[x];
		ans%=mod;
		x-=lowbit(x); 
	}
	return ans;
}
signed main(){
	cin>>n;
	t[0]=0;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		t[i]=a[i];
	}
	sort(t,t+n+1);
	for(int i=0;i<=n;i++){
		a[i]=lower_bound(t,t+1+n,a[i])-t+1;//找a[i]排序后的位置，即找k的个数。
	}
	f[0][0]=1;
	for(int j=1;j<=n;j++){
		memset(t,0,sizeof(t));
		for(int i=1;i<=n;i++){
			add(a[i-1],f[i-1][j-1]);
			f[i][j]=query(a[i]);//相当于以 log 的复杂度求出所有 f[k][j-1] 的和。
			g[j]=(g[j]+f[i][j])%mod;
		}
	}
	num[0]=1;
	for(int i=1;i<=n;i++){
		num[i]=num[i-1]*i%mod;//阶乘
	}
	for(int i=1;i<=n;i++){
		ans=(ans+g[i]*num[n-i]%mod)%mod;
		ans=((ans-g[i+1]*num[n-i-1]%mod*(i+1)%mod)%mod+mod)%mod;//这里一定要反复取模，以防负数
	}
	cout<<ans;
	return 0;
}
```
