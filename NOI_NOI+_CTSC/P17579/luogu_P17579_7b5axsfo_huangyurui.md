### 题意转化
简单来说，消噪序列就是 $x_i=-x_{i+m}$。也就是说我们可以枚举半长 $m$，统计有多少个半长为 $m$ 的区间，使其每一个位置都满足 $a_j=-a_{j+m}$
### 核心思路
直接枚举显然是不行的，$O(n^2)$。但是我们如果稍加观察即可发现，任意一个长度为 $m$ 区间恰好包含一个 $m$ 的倍数。也就是说对于每一个合法的区间，它都会恰好归属到一个 $m$ 的倍数的锚点。那么我们就可以去枚举这个锚点，然后去向左二分找到最长长度的 $ansl$，连续满足 $a_j=-a_{j+m}$。同理向右找到最长长度的 $ansr$。那么合法区间就长为 $ansl+ansr$。那么包含锚点 $i$ 的合法的区间数量就为 $max(0,ansl+ansr-m+1)$。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
const int N=5e5+5;
const int base=131;
const int mod=1e9+7;
int T,n,a[N],p[N],h[N],hb[N];
inline int getb(int l,int r)
{
	return ((h[r]-h[l-1]*p[r-l+1])%mod+mod)%mod;
}
inline int getbx(int l,int r)
{
	return ((hb[r]-hb[l-1]*p[r-l+1])%mod+mod)%mod;
}
signed main(){
	cin.tie(0)->sync_with_stdio(false);
	cin>>T;
	while(T--)
	{
		cin>>n;
		int ans=0;
		for(int i=1;i<=n;++i)
		cin>>a[i];
		p[0]=1;
		for(int i=1;i<=n;++i)
		{
			p[i]=p[i-1]*base%mod;
			h[i]=(h[i-1]*base+a[i])%mod;
			hb[i]=(hb[i-1]*base-a[i])%mod;
		}
		for(int len=1;len<=(n>>1);++len)
		for(int i=len;i+len<=n;i+=len)
		{
			int l=1,r=len,ansl=0,ansr=0;
			while(l<=r)
			{
				int mid=l+r>>1;
				if(getb(i-mid+1,i)==getbx(i+len-mid+1,i+len))	
				{
					l=mid+1;
					ansl=mid;
				}else r=mid-1;
			}
			l=1,r=min(len-1,n-i-len);
			while(l<=r)
			{
				int mid=l+r>>1;
				if(getb(i+1,i+mid)==getbx(i+len+1,i+len+mid))	
				{
					l=mid+1;
					ansr=mid;	
				}
				else r=mid-1;
			}
			ans+=max(0ll,ansr+ansl-len+1);
		} 
		cout<<ans<<endl;
	}
	return 0;
}
```
