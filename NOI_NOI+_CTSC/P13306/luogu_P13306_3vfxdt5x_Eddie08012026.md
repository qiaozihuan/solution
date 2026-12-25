## 简要分析
因为先做了 [要求非降的这题](https://www.luogu.com.cn/problem/P10592)，所以这里讲解非降的做法。

对于此题将序列翻转过来就行了。

### 简化版
考虑如果没有 $A$ 非降后就不能继续删数的限制，令 $f_{i,j}$ 表示以 $i$ 为结尾长度为 $j$ 的非降子序列的方案数。有：

$$f_{i,j}=\sum_{k=1}^{i-1} f_{k,j-1}[a_k\le a_i]$$

令 $g_i$ 为长度为 $i$ 的不降子序列的方案数，有：

$$g_i=\sum_{k=1}^n f_{k,i}$$

计算操作方案，对于一个长度为 $i$ 的不降子序列，其他数可以按随意顺序删，因此，这个弱化版题目的答案就是：

$$ans=\sum_{i=1}^n g_i\times (n-i)!$$

复杂度用树状数组可以优化到 $O(n^2\log n)$。

### 本题

考虑加上 $A$ 非降后就不能继续删数的限制，需要减去不降子序列继续删数的方案数。

长度为 $i$ 的不降子序列会算多的方案数，就是长度为 $i+1$ 的不降子序列的方案数 $g_{i+1}\times (n-i+1)!$ 乘上删掉一个数的方案数 $i+1$，即 $g_{i+1}\times (i+1)\times (n-i-1)!$。

因此答案为：

$$\sum_{i=1}^n g_i\times (n-i)!-g_{i+1}\times (i+1)\times (n-i-1)!$$

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=1e4+7; 
int n,a[8005],f[8005][8005],jie[8005],g[8005];
struct pio{
	#define lowbit(x) (x&(-x))
	int sum[8005];
	void add(int x,int y){
		while(x<=n){
			sum[x]+=y;
			sum[x]%=mod;
			x+=lowbit(x);
		}
	}	
	int query(int x){
		int ans=0;
		while(x){
			ans+=sum[x];
			ans%=mod;
			x-=lowbit(x);
		}
		return ans; 
	}
	void clear(int x){
		for(int i=1;i<=x;i++)sum[i]=0;
	}
}tr[8005];
map<int,int>mp;
int cnt;
int solve(){
	cin>>n;
    jie[0]=1; 
    for(int i=1;i<=n;i++){
    	jie[i]=1ll*jie[i-1]*i%mod;
    	g[i]=0;
    	tr[i].clear(n);
	}
	mp.clear();cnt=0;
    for(int i=1;i<=n;i++){
    	cin>>a[i];
    	mp[a[i]]=1;
	}
	for(auto &i:mp)i.second=++cnt;
	for(int i=1;i<=n;i++)a[i]=mp[a[i]];
	reverse(a+1,a+n+1); 
	for(int i=1;i<=n;i++){
		f[i][1]=1;
		g[1]++;
		for(int j=2;j<=i;j++){
			f[i][j]=tr[j-1].query(a[i]);
			g[j]+=f[i][j];
			g[j]%=mod;
		}
		for(int j=1;j<=i;j++){
			tr[j].add(a[i],f[i][j]);
		}
	}
	long long ans=0;
	for(int i=1;i<=n;i++){
		ans+=1ll*g[i]*jie[n-i]%mod-1ll*g[i+1]*(i+1)%mod*jie[n-i-1]%mod+mod;
		ans%=mod;
	}
	return ans;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin>>t;
    for(int _=1;_<=t;_++){
    	printf("Case #%d: %d\n",_,solve());
	}
	return 0;
}
```
