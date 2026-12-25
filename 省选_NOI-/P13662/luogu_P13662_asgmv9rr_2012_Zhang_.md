## 前言
这题算是惊艳到我了，思路比较新奇。
## 思路解析
这题按照惯性思维，我们会选择优先算出排列再对于排列计算贡献，但可行性不高，因为我们只能求出部分的排列。  
求部分排列时若 $a_k \ne a_{k-1}$ 则 $q_k=a_k$，若 $b_k \ne b_{k+1}$ 则 $q_k=b_k$。   
但有些位置无法确定，我们绝对可以确定的是 $0$ 和 $1$ 的位置。（此处可以自行思考）  
接下来就是本题较为关键的思考了。  
首先我们有一个确定的结论不包含 $0$ 的区间一定没有贡献，那么我们对于一个有贡献的区间必有 $l \le pos_0 \le r$，此处设 $pos_x$ 为排列中 $x$ 的位置。  
但我们只考虑了贡献至少为 $1$ 的区间，那么贡献更大的区间怎么求，这里有个统一的套路。  
如果现在贡献枚举到 $x$ 那么区间内一定包含 $0\sim x-1$ 中所有数，那么我们的区间必有 $l \le \min_{i=0}^{x-1} pos_i \le \max_{i=0}^{x-1}pos_i \le r$。  
其中的 $\min$ 值和 $\max$ 值，我们可以边枚举边求出，每次只需考虑 $x-1$ 的位置。  
但是如果无法确定 $x-1$ 的位置，那么它必定处于当前的区间 $[\min,\max]$ 中，那么排列的情况需要乘上 $\max-\min+1-x$ 种，因为区间中剩余的位置恰好有这么多。（此处 $\min$ 和 $\max$ 代指上文中的 $\min$ 值和 $\max$ 值）  
每次算出新的区间时，只需对每种区间的贡献在原有情况下 $+1$ 即可，最后乘上区间种类数就是答案。  
此处附上代码。  
## AC CODE
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=5e5,mod=998244353;
int t,n,b[maxn],c[maxn],a[maxn],pos[maxn],d[maxn];
signed main(){
	cin>>t;
	while(t--){
		cin>>n;
		for(int i=0;i<=n+1;i++) pos[i]=0,d[i]=0,a[i]=b[i]=c[i]=-1;
		for(int i=1;i<=n;i++) cin>>b[i];
		for(int i=1;i<=n;i++) cin>>c[i];
		for(int i=1;i<=n;i++)
			if(b[i]!=b[i-1]) a[i]=b[i];
		for(int i=n;i>=1;i--)
			if(c[i]!=c[i+1]) a[i]=c[i];
		for(int i=1;i<=n;i++)
			if(a[i]>=0) pos[a[i]]=i;
		int res=1;
		int l=pos[0],r=pos[0],ans=0;
		ans+=pos[0]*(n-pos[0]+1)%mod,ans%=mod;
		for(int i=1;i<n;i++){
			if(!pos[i]){
                res*=(r-l+1-i),res%=mod;
				ans+=l*(n-r+1)%mod,ans%=mod;
				continue;
			}
			l=min(l,pos[i]),r=max(r,pos[i]);
			ans+=l*(n-r+1)%mod,ans%=mod;
		}
        ans*=res,ans%=mod;
		cout<<ans<<endl;
	}
}
