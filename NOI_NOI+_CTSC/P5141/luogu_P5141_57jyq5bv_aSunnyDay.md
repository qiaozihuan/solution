这题不难，我和2018年那篇题解的思路貌似不一样？

我的思路是这样的，先不要看 $a$，直接计算 $\leq b$ 的第 $k$ 大的数字 $ans$，如果 $ans<a$ 或 $ans$ 根本不存在，就是无解。否则直接输出。

现在的任务就是计算 $\leq b$ 的第 $k$ 大的数字

# 数位DP+各种位运算

$f_{i,lmt}$ 代表枚举权值最低的 $i$ 位， 当前是否受到 $b$ 的限制，其方案数

这里要分类讨论很多东西，大概有 $lmt$，$b$ 是否允许，“巨佬”在不在旁边之类的。


# 对于 $f_{i,1}$

**若 $b$ 不允许放在第 $i$ 位，那么只能放 $0$ ，$f_{i,1}=f_{i-1,1}$**

**若 $b$ 允许放在第 $i$ 位**

继续分类讨论

 如果巨佬站在第 $i$ 位，那么这一位必须得是 $0$，而且 $lmt=0$, $f_{i,1}=f_{i-1,0}$

 如果巨佬不站在第 $i$ 位，那么 $0$ 和 $1$ 都可以。 $f_{i,1}=f_{i-1,0}+f_{i-1,1}$

=======================================
# 对于 $f_{i,0}$

**如果有大佬**，$f_{i,0}=f_{i-1,0}$

**否则**，$f_{i,0}=2*f_{i-1,0}$

=======================================

然后就是查找，查找的大体思路和上面是一致的。

即先判断能放 $0$ 还是 $1$，然后和 $k$ 比较，判断该位是什么。

代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll MOD=20031102; 
const ll N=73;
const ll INF=1e15;
ll n,m,cnt[N],f[N][2],a,b,k;
bool vis[N];
ll read(){
	ll x=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9') f=((bool)(c^'-')<<1)-1,c=getchar();
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return x*f;
}
ll F(ll x,bool lmt){//find 1<<
	if(x==-1) return 1;
	if(f[x][lmt]) return f[x][lmt];
	f[x][lmt]=0;
	if(lmt){
		if(b>=(1ll<<n)||(b&(1ll<<x))){
			if(!vis[x]) f[x][1]=F(x-1,1);
			f[x][1]+=F(x-1,0);
		}else f[x][1]=F(x-1,1);
	}else
		f[x][lmt]=(vis[x]?F(x-1,0):2*F(x-1,0));
	return f[x][lmt];
}
ll fans(ll x,ll lmt,ll k,ll cnt){
	if(x==-1){
		if(k==1) return 0;
		return -INF;
	}
	if(lmt){
		if(!vis[x]&&((b>=(1ll<<n))||(b&(1ll<<x)))){
			if(F(x-1,1)>=k) return (1ll<<x)+fans(x-1,1,k,cnt+1);
			return fans(x-1,0,k-F(x-1,1),cnt+1);
		}else{
			if(b>=(1ll<<n)||(b&(1ll<<x)))
				return fans(x-1,0,k,cnt+1);
			return fans(x-1,1,k,cnt+1);
		}
	}else{
		if(!vis[x]){
			if(F(x-1,0)>=k) return (1ll<<x)+fans(x-1,0,k,cnt+1);
			return fans(x-1,0,k-F(x-1,0),cnt+1);
		}else return fans(x-1,0,k,cnt+1);
	}
}
int main(){
	n=read(),m=read();
	for(ll i=0;i<n;++i) vis[i]=read();
	ll lst=n;
	for(ll i=0;i<n;++i)//战斗力取模
		if(!vis[i]) cnt[i]=max(cnt[lst]*2,1ll),lst=i;
	for(ll i=1;i<=m;++i){
		a=read(),b=read(),k=read();
		memset(f,0,sizeof(f));
		ll j=n-1;
		for(;j>=0;--j)
			if((1ll<<j)<=b) break;
		ll x=fans(j,1,k,0);
		if(k>F(j,1)||x<a) cout<<"POOR AFO!\n";
		else cout<<x%MOD<<"\n";
	}
	return 0;
}
```
