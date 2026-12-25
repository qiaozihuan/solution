经典问题，先离散化，然后考虑 dp。设 $f_i$ 表示在 $i$ 上放一个点，处理所有右端点 $r \le i$ 的区间的最小代价，$g_i$ 为其方案数。

每次相当于是找到一个后缀位置 $lst$ 满足不存在区间 $[l_k,r_k]$ 使得 $lst < l_k < r_k \le i$。转移显然为 $f_i = f_lst +1$，然后 $g_i$ 加上所有可能成为答案的 dp 值对于的方案即可，这样就可以做到 $O(n^2)$ 了。

发现 $lst$ 单调，所以 $f_i$ 也是单调的，这启示我们双指针维护。

记录 $col_i$ 表示说区间 $[lst,i)$ 内 $f_x = i$ 的所有 $g_x$ 之和，转移的时候先移动指针撤销非法 $f$ 然后计算方案数的时候直接调用 $col_{f_{lst}}$ 就可以了，注意由于离散化了需要乘上系数。

瓶颈在于离散化，时间复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e6+5,inf=1e9,mod=1e9+7;
int n,t,a[N],b[N],m,c[N],len,R[N],dp[N],g[N],col[N];
void work(){
	cin >> m >> n;len=0;c[++len]=0;c[++len]=m;
	for(int i = 1;i <= n;i++)cin >> a[i] >> b[i],c[++len]=a[i],c[++len]=b[i];
	sort(c+1,c+1+len);len=unique(c+1,c+1+len)-1-c;
	for(int i = 1;i <= len;i++)R[i]=0;
	for(int i = 1;i <= n;i++){
		a[i]=lower_bound(c+1,c+1+len,a[i])-c;
		b[i]=lower_bound(c+1,c+1+len,b[i])-c-1;
		R[b[i]]=max(R[b[i]],a[i]);
	}
	for(int i = 1;i <= n;i++)col[i]=0;R[0]=1;
	for(int i = 1;i <= len;i++)R[i]=max(R[i],R[i-1]),dp[i]=inf,g[i]=0;
	int l = 0,lst = 1;dp[1]=0,g[1]=1;col[0]=1;
	for(int i = 2;i <= len;i++){
		while(l+1<lst){
			l++;
			col[dp[l]]=(col[dp[l]]-g[l]+mod)%mod;
		} 
		if(i<len)dp[i]=dp[lst]+1,g[i]=col[dp[lst]]*(c[i+1]-c[i])%mod;
		else dp[i]=dp[lst],g[i]=col[dp[lst]];
		col[dp[i]]=(col[dp[i]]+g[i])%mod;lst=max(lst,R[i]);
	}
	cout << dp[len] << " " << g[len] << "\n";
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> t;
	while(t--)work();
	return 0;
}

```
