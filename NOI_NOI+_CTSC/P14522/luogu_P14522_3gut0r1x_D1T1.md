答案的上界显然是区间最大值。那么我们考虑这个最大值是否可以取到。一个最优的策略是取出最大值，然后将其他数通过这个操作变成 $0$，那么这样就能取到最大值了。那么现在就是要考虑其他数是否能凑成 $0$，此时的最优策略是取出其中一个数，然后用它减去其他所有数。那么能变成 $0$ 当且仅当这个数含有的所有为 $1$ 的位在这些数中至少有 $2$ 个数这一位是 $1$。也就是如果将这些数放进一个可重集里，那么每个数加入的时候必然不能被可重集里的所有数二进制的并所包含，否则就能凑成 $0$ 了，那么每加入一个数这个可重集的并的 $\text{popcount}$ 都会至少增加 $1$，也就是说取不到区间最大值的区间最长是 $\log V+1$ 的。

现在考虑有了这个性质怎么计算答案。对于所有区间的最大值可以简单地使用单调栈维护。对于长度 $\le \mathcal \log V+1$ 的区间，一个暴力的想法是枚举前面选的两个数，然后预处理一些东西可以做到 3log，不太优秀。考虑如何优化，不妨换一个思路，从高往低位确定答案，那么每次就是判断答案的二进制表示下的一段前缀为 $x$ 是否可行，显然我们只需要考虑 $x$ 中的 $1$，第一个数显然要包含这些位，对于第二个数，考虑每个位在 $[l,r]$ 中的出现次数，如果这一位出现次数 $=1$ 或者 $>2$  那么选哪个数都是可以的，如果 $=2$ 那么就是这一位必须为 $0$。那么对于第一个数的限制是一些位必须是 $1$，对第二个数的限制是一些位必须是 $0$，暴力实现好像还是 3log 的，事实上由于长度 $\le \log V+1$，我们可以对于每个位预处理出一个二进制数表示每个位置是否包含这一位，那么每次的限制就是若干位所对应的二进制数与起来的结果不为 $0$，这样就可以少掉一个 log，时间复杂度 $\mathcal O(n\log^2 V)$ 。

```cpp
#include<bits/stdc++.h>
#define mod 998244353
#define int long long
using namespace std;
int n,a[200005],ans,vis[200005],s[35][200005],f[35],g[35],st[200005],l[200005],r[200005],top;
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=0;i<25;i++)for(int j=1;j<=n;j++)s[i][j]=s[i][j-1]+(a[j]>>i&1);
	for(int i=1;i<=n;i++){
		while(top&&a[st[top]]<=a[i])top--;
		l[i]=st[top]+1,st[++top]=i;
	}
	st[top=0]=n+1;
	for(int i=n;i;i--){
		while(top&&a[st[top]]<a[i])top--;
		r[i]=st[top]-1,st[++top]=i;
	} 
	for(int i=1;i<=n;i++)ans+=(i-l[i]+1)*(r[i]-i+1)*a[i];
	for(int i=1;i<=n;i++){
		int maxx=0;
		for(int j=0;j<25;j++)f[j]=g[j]=0;
		for(int j=i;j<=min(n,i+30);j++){
			maxx=max(maxx,a[j]);for(int k=0;k<25;k++)if(a[j]>>k&1)f[k]|=1<<j-i;else g[k]|=1<<j-i;
			if(j==i)continue;
			int res=0,p1=(1ll<<31)-1,p2=(1ll<<31)-1,y=0;
			for(int k=24;~k;k--){
				int nx=res+(1<<k),ny=y;
				int s1=p1&f[k],s2=p2;
				if(s[k][j]-s[k][i-1]==2)ny+=1<<k,s2&=g[k];
				if(s1&&s2)res=nx,y=ny,p1=s1,p2=s2;
			}
			ans+=res-maxx;
		}
	}
	cout<<ans%mod;
}
```
