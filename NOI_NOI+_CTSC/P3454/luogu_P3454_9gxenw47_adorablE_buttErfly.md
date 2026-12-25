这题大部分题解要不是错误的（见[这里](https://www.luogu.com.cn/discuss/1007106)），要不是暴力。所以这篇题解可能是目前唯一复杂度和正确性都有保证的一篇题解。

考虑对于每一个边角信息都交替记录下来，串成一个环。考虑如果一个地方是对称轴的话，那么从这里断开环，剩下的那一条链一定是回文的。

首先断环为链（即倍长原串），然后枚举 $1\le i\le2n$，判断有几个 $i$ 使得 $[i,i+2n]$ 是为回文即可。这个可以使用 manacher 算法，但是我实现的是哈希做法。

至此，此题得解……吗？

还有被我们忽略掉的一个问题：

如果用上面的方法，浮点数精度太烂并且几乎没法取模。

边长是好处理的，可以直接平方，但是角度怎么办？

考虑 $\theta_1=\theta_2\leftrightarrow \sin\theta_1=\sin\theta_2\wedge\cos\theta_1=\cos\theta_2$，于是就直接存 $\sin$ 和 $\cos$ 就行了。

但是 $\sin$ 和 $\cos$ 仍然是有理数，所以我们使用一个维护点乘和叉乘模长的 `pair<int,int>` 就行了。

还有一个问题就是如果用上面的方法，边长值域达到了 $10^{16}$，而角度值域达到了惊人的 $10^{32}$，普通哈希 fst 掉的概率很大。

但是你发现不同的边角其实最多有 $10^5$ 种，于是跑个离散化就行了。

时间复杂度 $O(Tn\log n)$ 或 $O(Tn)$，由于前者已经足够通过，所以我实现了前者。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=100005,bas=100019,mod=399985681,inv=283659948;
int T,n,cnta,cntb,ans,x[N],y[N],X[N],Y[N],a[N],t[N<<2],pw[N<<2],iv[N<<2],hs1[N<<2],hs2[N<<2];
pair<int,int>b[N],o[N];
int geths1(int l,int r){return ((hs1[r]-hs1[l-1])*iv[l  -1]%mod+mod)%mod;}
int geths2(int l,int r){return ((hs2[l]-hs2[r+1])*iv[n*4-r]%mod+mod)%mod;}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>T;
	pw[0]=iv[0]=1;
	for(int i=1;i<400005;i++)
	{
		pw[i]=pw[i-1]*bas%mod;
		iv[i]=iv[i-1]*inv%mod;
	}
	while(T--)
	{
		cin>>n;
		for(int i=1;i<=n;i++)cin>>x[i]>>y[i];
		for(int i=1;i<=n;i++)
		{
			X[i]=x[i%n+1]-x[i];
			Y[i]=y[i%n+1]-y[i];
			t[i*2-1]=a[i]=X[i]*X[i]+Y[i]*Y[i];
		}
		for(int i=1,p,q;i<=n;i++)
		{
			p=X[i]*Y[i%n+1]-X[i%n+1]*Y[i];
			q=X[i]*X[i%n+1]+Y[i]*Y[i%n+1];
			o[i]=b[i]=make_pair(p,q);
		}
		sort(a+1,a+n+1);cnta=unique(a+1,a+n+1)-a-1;
		sort(b+1,b+n+1);cntb=unique(b+1,b+n+1)-b-1;
		for(int i=1;i<=n;i++)
		{
			t[i*2-1]=lower_bound(a+1,a+cnta+1,t[i*2-1])-a;
			t[i*2  ]=lower_bound(b+1,b+cntb+1,o[i    ])-b;
		}
		for(int i=n*2+1;i<=n*4;i++)t[i]=t[i-2*n];
		for(int i=1;i<=n*4;i++)hs1[i]=(hs1[i-1]+t[i]*pw[i-1  ]%mod)%mod;
		for(int i=n*4;i>=1;i--)hs2[i]=(hs2[i+1]+t[i]*pw[n*4-i]%mod)%mod;
		ans=0;
		for(int i=1;i<=n*2;i++)if(geths1(i,i+n*2)==geths2(i,i+n*2))ans++;
		cout<<ans/2<<'\n';
	}
}
```
