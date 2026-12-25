树状数组题解。

考虑我们如果要在某一个时刻返回，一定是返回现在在 $B$ 的所有车。这个是比较显然的，因为你考虑放在前面可以使后面的限制解除一些。一定不比放在后面且不是返回当前所有车的位置优。

然后就有一个 DP：$dp_r=\min_{l=1}^r dp_{l-1}+\max(a_r-dp_{l-1},r-l)+2\times S+r-l$。然后考虑将这个 $\max$ 给拆开，于是当 $a_r-dp_{l-1}>r-l$ 时（也就是 $a_r-r>dp_{l-1}-l$），对于当前位置的贡献是 $a_r+2\times S+r-l$，当 $a_r-dp_{l-1}\le r-l$ 时（也就是 $a_r-r\le dp_{l-1}-l$），对于当前位置的贡献是 $dp_{l-1}+2\times(r-l)+2\times S$。于是用两个树状数组分别维护 $dp_{l-1}-l$ 大于和小于等于 $a_r-r$ 的即可。

## Code
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
#define For(i,a,b) for(int i=a;i<=b;++i)
#define Rof(i,a,b) for(int i=a;i>=b;--i)
using namespace std;
const int N=2e6+5,base=999983,Mod=998244353;
inline int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){f=(ch=='-'?-f:f);ch=getchar();}
    while('0'<=ch&&ch<='9'){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
    return x*f;
}
int n,S;
int dp[N],a[N];
int gg[N],tot;
int tr1[N],tr2[N];
inline int lowbit(int x){
	return (x&(-x));
}inline void add1(int x,int k){
	while(x){
		tr1[x]=min(tr1[x],k);
		x-=lowbit(x);
	}
}inline int qry1(int x){
	int res=2e18;
	while(x<=tot){
		res=min(res,tr1[x]);
		x+=lowbit(x);
	}return res;
}inline void add2(int x,int k){
	x=max(x,1ll);
	while(x<=tot){
		tr2[x]=min(tr2[x],k);
		x+=lowbit(x);
	}
}inline int qry2(int x){
	int res=2e18;
	while(x){
		res=min(res,tr2[x]);
		x-=lowbit(x);
	}return res;
}
signed main(){
	n=read(),S=read();
	a[0]=-1;
	For(i,1,n)a[i]=read(),a[i]=max(a[i-1]+1,a[i]);
	For(i,1,n)gg[++tot]=a[i]-i;
     sort(gg+1,gg+tot+1);
     tot=unique(gg+1,gg+tot+1)-gg-1;
     For(i,0,tot) tr1[i]=tr2[i]=2e18;
    dp[0]=0;
    For(i,1,n){
    	int id=lower_bound(gg+1,gg+tot+1,a[i]-i)-gg;
    	add1(upper_bound(gg+1,gg+tot+1,dp[i-1]-i)-gg-1,dp[i-1]-i*2);
    	add2(lower_bound(gg+1,gg+tot+1,dp[i-1]-i)-gg,-i);
    	dp[i]=min(qry1(id)+i,qry2(id)+a[i])+2*S+i;
	}
	printf("%lld\n",dp[n]);
    return 0;
}

```
