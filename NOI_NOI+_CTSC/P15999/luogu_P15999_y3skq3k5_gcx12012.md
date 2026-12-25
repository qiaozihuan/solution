### 前言
模板题，但是多了一个 $s$ 的代码没卡过去。
### Solution
首先这个问题等价于在一个 $(n-1)\times (m-1)$ 的网格上填大小为 $1\times 1,1\times 2,2\times 2$ 的块并将网格填满。

不难想到按照奇偶性讨论，发现当 $n,m$ 均为奇数时恰好可以只用 $2\times 2$ 的块填满网格，所以答案为 1。

其次考虑有一个是奇数的情况，这里假定 $n$ 是奇数。转化为上述形式后发现每两行有 $\frac{m+1}{2}$ 种方式用 $2\times 2$ 的块填，并且恰好有偶数行，故答案为 $(\frac{n}{2})^{\frac{m+1}{2}}$。

最后讨论全是偶数的情况，考虑按照原题面的条件去约束。

首先设 $s=\frac{n}{2},t=\frac{m}{2}$，发现恰好有 $s\times t$ 个 $2\times 2$ 的块刚好填满 $n\times m$ 的棋盘，且每个块内有且仅有一个放置点。

于是可以考虑按行来 dp，行内相邻两个放置点不能有一个靠左一个靠右的情况，如图：
![](https://cdn.luogu.com.cn/upload/image_hosting/z95ba3yb.png)

于是定义行内有一个分割点，分割点左边的放置点靠右，反之靠左，加上块内上下两种放法，一行就有 $2^s(s+1)$ 种状态。

然后考虑行之间的转移，首先不能出现以下情况：
![](https://cdn.luogu.com.cn/upload/image_hosting/1j4tj2rk.png)

设靠上为 1，靠下为 0，上下两行的状态分别为 $S,T$，那么需要满足 $T$ 是 $S$ 的子集。

这还没完，还有以下情况需要考虑：
![](https://cdn.luogu.com.cn/upload/image_hosting/3cgeuylw.png)

注意到这种情况出现的前提是特殊的分割点位置以及上下状态相等，于是考虑把一些不该靠上的放置点钦定只能转移至靠下。钦定后我们可以唯一确定某个状态的转移集合 $A$，注意到 $A$ 一定是 $S$ 的子集，于是转移时可以先单点加后再使用高维前缀和。

这样总的时间复杂度大概是 $O(2^s s^3+2^s s^2t)$ 的，完全可以通过 16s 的时限。
```
#include<bits/stdc++.h>
#include<cmath>
#define ll long long
#define ull unsigned long long
#define lll __int128
#define N 5010
#define For(i,a,b) for(int i=a;i<=b;++i)
#define Rof(i,a,b) for(int i=a;i>=b;--i)
#define ls x<<1
#define rs x<<1|1
#define lson ls,l,mid
#define rson rs,mid+1,r
#define pb push_back
#define mk make_pair
#define pque priority_queue
#define pii pair<ll,ll>
#define fi first
#define se second

using namespace std;
int to[1<<12][13][13],f[13][1<<12],g[13][1<<12];
int n,m,mod; 

ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}


int main()
{
    //freopen("recollector.in","r",stdin);
    //freopen("recollector.out","w",stdout);
    n=read(),m=read(),mod=read();
    if(n%2 && m%2){
    	cout<<1;
    	return 0;
	}else if(n%2 || m%2){
		if(!(n%2)) swap(n,m);
		int ans=1;
		For(i,1,n/2) ans=1ll*ans*(m/2+1)%mod;
		cout<<ans;
		return 0;
	}
	n/=2,m/=2;
	For(S,0,(1<<n)-1){
		For(i,0,n){
			For(j,0,n){
				int now=S;
				For(k,0,n-1){
					int p=(S>>k)&1,q=(S>>(k+1))&1,r=(S>>(k-1))&1;
					if(!p) continue;
					if(p && !r && i>=k+1 && j<k) now^=(1<<k);
					if(p && !q && j>=k+2 && i<=k) now^=(1<<k);
				}
				to[S][i][j]=now;
				//cout<<S<<' '<<i<<' '<<j<<' '<<to[S][i][j]<<endl;
			}
		}
	}
	For(i,0,n){
		For(j,0,(1<<n)-1){
			f[i][j]=1;
		}
	} 
	For(turn,2,m){
		memset(g,0,sizeof(g));
		For(j,0,(1<<n)-1){
			For(k,0,n){
				For(l,0,n){
					g[l][to[j][k][l]]=(g[l][to[j][k][l]]+f[k][j])%mod;
				}
			}
		}
		For(i,0,n){
			For(j,0,n-1){
				For(k,0,(1<<n)-1){
					if(!((k>>j)&1)) g[i][k]=(g[i][k]+g[i][k|(1<<j)])%mod;
				}
			}
		}
		For(i,0,n){
			For(j,0,(1<<n)-1){
				f[i][j]=g[i][j];
			}
		}
	}
	int ans=0;
	For(i,0,n){
		For(j,0,(1<<n)-1){
			ans=(ans+f[i][j])%mod;
		}
	}
	cout<<ans;
    return 0;
} 
/*
24 1000 1000000007
126636644
10 390 443822447
102455711
*/
```
