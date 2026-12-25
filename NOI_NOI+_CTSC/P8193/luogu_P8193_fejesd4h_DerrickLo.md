若 $(\sum a_i)\bmod q_i\neq 0$ 则无解。显然的操作策略是，先将所有数合成 $q_i$ 的倍数，然后再拆成 $q_i$，显然要合成完后剩余的数量最大，那么可以贪心地合成：每次碰到 $q_i$ 的倍数就合成为 $1$ 个数，记 $a_i$ 的前缀和为 $s_i$，那么这样子合成完的个数就是 $cnt=\sum[s_j\bmod q_i=0]$，答案即 $n-cnt+\dfrac{s_n}{q_i}-cnt$，那么问题的关键就是 $cnt$ 怎么求。假设我们可以将 $s_n$ 分解质因数，考虑预处理出答案，那么就是对于每一个质因数做一次前缀和，这是容易的。但是 $s_n\le 10^{18}$ 太大了，考虑只分解出 $\le 10^6$ 的质因数，然后 $s_n$ 剩余的部分为至多两个素数的乘积，对这两个素数额外记一个状态 $S\in[0,3]$ 即可。这里我们钦定小的那个质数状态在前面，那么每个数的状态也是容易求出来的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,a[100005],s[100005],q,x,sum,b[1000005],c[1000005],d[1000005],cnt,now,p;
unordered_map<int,int>mp[4];
int calc(int x){if(x==now)return 3;if(x==1)return 0;if((__int128)x*x<=now)return 1;return 2;}
void dfs(int u,int x){
	if(u==cnt+1){d[++p]=x;return;}
	for(int i=0;i<=c[u];i++)dfs(u+1,x),x*=b[u];
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],sum+=a[i],s[i]=s[i-1]+a[i];
	for(int i=1;i<n;i++)s[i]=__gcd(s[i],s[n]);now=s[n];
	for(int i=2;i<=1e6;i++)if(now%i==0){
		b[++cnt]=i;
		while(now%i==0)now/=i,c[cnt]++;
	}
	dfs(1,1),reverse(d+1,d+p+1);
	for(int i=1;i<=n;i++){
		int x=__gcd(s[i],s[n]/now),y=__gcd(s[i],now);
		mp[calc(y)][x]++;
	}
	for(int i=1;i<=cnt;i++){
		for(int j=1;j<=p;j++)if(d[j]%b[i]==0)for(int k=0;k<4;k++)mp[k][d[j]/b[i]]+=mp[k][d[j]];
	}
	for(int i=1;i<=p;i++)for(int j=0;j<2;j++)for(int k=0;k<4;k++)if(k&(1<<j))mp[k^(1<<j)][d[i]]+=mp[k][d[i]];
	cin>>q;
	while(q--){
		cin>>x;
		if(sum%x){cout<<"-1\n";continue;}
		int o1=__gcd(x,s[n]/now),o2=__gcd(x,now),cnt=mp[calc(o2)][o1];
		cout<<n-cnt+sum/x-cnt<<"\n";
	}
}
```
