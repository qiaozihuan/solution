分讨题，见识到了。

## 判定

显然拿到 $4n$ 的可以拿至少一分，看另一分谁拿。

我们称拿到这份的一方为 A，另一方为 B。

如果 $4n-1$ 也在 A 队，不难发现 A 可以拿两分，所以只讨论 $4n-1$ 在 B 的情况。

如果先让 $4n$ 持有者决定是否出这张，再让 B 的 $4n-1$ 持有者决定是否出，不难发现 B 可以拿走这一分，只需要对面出了自己不出，对面不出自己出即可。

如果先轮到 B 的 $4n-1$ 持有者，那么如果他出了，A 的 $4n$ 持有者一定会出；如果他不出，对方一定不出（否则都会直接丢掉这分）。

因此 $4n$ 和 $4n-1$ 会在同一轮出，据此不能看出谁拿分，需要讨论 $4n-2$。

如果 $4n-2$ 在 B 队手中，第一场 B 可以选择出 $4n-2$，不出 $4n-1$，这是一定能获得另一分的。

否则如果 $4n-2$ 在 A 队手中，并且在 $4n-1$ 之后选，可以直接根据 B 队 $4n-1$ 的抉择确定自己要不要出，然后为 A 队拿到两分。

剩下的情况就是按顺序轮到 $4n-2,4n-1,4n$，且属于队伍 A、B、A。发现这三个牌依旧在同一轮出，因此需要看 $4n-3$。

按照上面的逻辑进行归纳证明，可以得到：

对于最大的 $k$，满足牌 $4n-k+1,4n-k+2,\dots,4n$ 的位置被按顺序轮到，且交替属于队伍 A、B（$4n$ 属于 A）。那么对于最优策略，上述牌会在同一轮出，牌 $4n-k$ 会在另一轮出。因此 A 能获得其中一分，拥有牌 $4n-k$ 的队伍能获得另一分。

## 计数

设 A 队拥有 $4n$。

首先对于出现 $0$ 的数列可以翻转并循环位移一个，使其只有 $1/2$。

这样我方是 A，且有至少一分。

### 全 1

经过一些简单的讨论，可以发现 $4n-1$ 和 $4n-2$ 都在 B 队的时候，不管从哪里起手 B 都能拿到另一分。

对其计数即可，别忘了枚举 A 是谁乘以 $2$。

### 全 2

$4n-1$ 也在 A 队就行。

### 普遍情况

一个一个走，如果 $a_i=1$，$a_{i+1}=2$，那么 $i$ 一定是偶数。因为过了这张牌后
 A 就拿到分了，说明这张牌变成了判定问题中的 $4n-k$，且在 A 队（偶数）。

如果 $a_i=2$，$a_{i+1}=1$，同理 $i$ 一定是奇数。

然后我们枚举 $4n$ 所在位置，这个位置 $i$ 一定是偶数且 $a_i=1$。

从 $4n$ 往前走，每变一次 $1/2$ 就需要放一个 $4n-x$ 且 $x$ 递增一个。但是最后 $k$ 究竟是多少是不确定的，

所以需要分四种情况来讨论，分别是 $4n-k+1$ 和 $4n-k$ 在哪队手里。

每种情况还要考虑 $4n-k$ 是否和该队某张卡牌在同一个位置，来在计数的时候，判断除以 $2$ 的几次幂。

所以需要堆 $8$ 个式子加起来。

这部分的讨论读者可以自行尝试，在现有的另一篇题解中已经展示地很清楚了，可以参考。

---

代码没那么难写。在纸上画了一整天，写代码很快就过了（？）

由于我一开始读题把对面和自己看反了，所以代码中 A 队是对面。具体来说 $1,2$ 变成 $1,0$，奇偶性也是和文中相反的。~~不想改了~~。

时间复杂度 $O(\sum n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MOD=1000000007;
int fac[4000010],pw[4000010],i2[4000010];
inline void upd(int &x,int y){x=(x+y)%MOD;}
int T,n,a[4000010],nxt[4000010];
signed main(){
	ios::sync_with_stdio(false); cin.tie(nullptr);
	pw[0]=i2[0]=1;for(int i=1;i<=4000000;i++) pw[i]=pw[i-1]*2%MOD,i2[i]=i2[i-1]*500000004LL%MOD;
	fac[0]=1;for(int i=1;i<=4000000;i++)fac[i]=fac[i-1]*i%MOD;
	cin>>T;
	while(T--){
		cin>>n; int N=n*2;
		int flg=0;
		for(int i=1;i<=N;i++) cin>>a[i],flg|=(1<<a[i]);
		if(flg==5||flg==7){
			cout<<0<<'\n';
			continue;
		}
		if(flg&4){
			for(int i=1;i<=N;i++) a[i]=2-a[i];
			for(int i=1;i<N;i++) swap(a[i],a[i+1]);
		}
		flg=0;
		for(int i=1;i<=N;i++) flg|=(1<<a[i]);
		int ans=0;
		if(flg==2){
			// 4n:A, 4n-1&4n-2:B
			// 4n-1 & 4n-2 same place
			upd(ans,n*n%MOD*fac[4*n-3]%MOD*i2[2*n-2]%MOD);
			// 4n-1 & 4n-2 diff place
			if(n!=1) upd(ans,n*n%MOD*(n-1)%MOD*fac[4*n-3]%MOD*i2[2*n-3]%MOD);
			ans=ans*2%MOD;
		}else if(flg==1){
			// 4n&4n-1:A
			// same
			upd(ans,n*fac[4*n-2]%MOD*i2[2*n-1]%MOD);
			// diff
			upd(ans,n*(n-1)%MOD*fac[4*n-2]%MOD*i2[2*n-2]%MOD);
		}else{
			a[2*n+1]=a[1];
			bool bflg=0; int cnt=0,lcnt=0,rcnt=0;
			for(int i=1;i<=N;i++)if(a[i]!=a[i+1]){
				if(a[i]==1&&i%2==1) lcnt++;
				else if(a[i]==0&&i%2==0) rcnt++;
				else bflg=1;
				cnt++;
			}
			if(!bflg){
				for(int i=N+1;i<=2*N;i++) a[i]=a[i-N];
				for(int i=2*N;i>=1;i--) nxt[i]=a[i]==a[i+1]?(nxt[i+1]+1):1;
				for(int i=1;i<=N;i++)if(a[i]==1&&i%2==1){
					int cur=0,k;
					if(a[i+1]==1){
						k=cnt+2;
						// k,k+1:B
						int psk=nxt[i+1]-1; psk=(psk+1)/2;
						// k+1 in same
						upd(cur,psk*(rcnt+1)%MOD*fac[4*n-k-1]%MOD*i2[2*n-k]%MOD);
						// k+1 in diff
						upd(cur,psk*(n-rcnt-1)%MOD*fac[4*n-k-1]%MOD*i2[2*n-k-1]%MOD); 
						
						k=cnt+1;
						// k:A , k+1:B
						int bps=nxt[i+1]/2;
						// k+1 in same
						upd(cur,rcnt*fac[4*n-k-1]%MOD*i2[2*n-k]%MOD);
						// k+1 in diff
						upd(cur,(n-rcnt-bps)*fac[4*n-k-1]%MOD*i2[2*n-k-1]%MOD);
					}else{
						k=cnt+1;
						// k,k+1:A
						int psk=nxt[i+1]-1; psk/=2;
						// k+1 in same
						upd(cur,psk*(lcnt+1)%MOD*fac[4*n-k-1]%MOD*i2[2*n-k]%MOD);
						// k+1 in diff
						upd(cur,psk*(n-lcnt-1)%MOD*fac[4*n-k-1]%MOD*i2[2*n-k-1]%MOD);
						
						k=cnt;
						// k:B, k+1:A
						int bps=nxt[i+1]-1; bps/=2;
						// k+1 in same
						upd(cur,lcnt*fac[4*n-k-1]%MOD*i2[2*n-k]%MOD);
						// k+1 in diff
						upd(cur,(n-lcnt-bps)*fac[4*n-k-1]%MOD*i2[2*n-k-1]%MOD);
					}
					upd(ans,cur);
				}
			}
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
