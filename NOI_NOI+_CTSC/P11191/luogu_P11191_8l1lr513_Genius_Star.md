### 思路：

首先考虑求出 $dp_i$ 表示至少要使用 $[dp_i,i]$ 的命令才可以使得 $a_i$ 进行演出。

那么询问变为求 $[l,r]$ 中 $a_i \ge l$ 的个数（若有多个 $a_i$ 满足，只用计算一次）。

这是一个二维数点的问题，考虑离线后扫描线，设 $pre_i$ 表示上一个 $a_{pre_i}=a_i$，那么 $dp_i \ge dp_{pre_i}$；故在扫描时，若存在 $pre_i$，则将其的贡献删除，将 $i$ 的贡献加入；使用树状数组维护即可。

然后考虑如何求出 $dp_i$，首先容易注意到状态转移方程：

$$dp_i = \max\limits_{(i \to j) \in E} dp_j$$

朴素转移是 $O(km)$ 的，考虑优化。

注意到所有点的出边的数量之和是 $m$，考虑根号分治：

- 若 $i$ 的出边数量 $\le B$：则直接跑朴素转移。

- 否则 $i$ 的出边数量 $> B$，那么这样的点的数量不超过 $\lfloor \frac{m}{B} \rfloor$；则可以对于每个点 $u$，存一下其前驱是否是**特殊点**，每次求出 $u$ 后对这些前驱直接更新答案即可。

时间复杂度为 $O(kB + k \lfloor \frac{m}{B} \rfloor + k \log k)$，取 $B = \sqrt{m}$ 最优，为 $O(k\sqrt{m} + k \log k)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define pi pair<ll,ll>
#define pii pair<ll,pair<ll,ll>>
#define iip pair<pair<ll,ll>,ll>
#define ppii pair<pair<ll,ll>,pair<ll,ll>>
#define fi first
#define se second
#define full(l,r,x) for(auto it=l;it!=r;it++) (*it)=x
#define Full(a) memset(a,0,sizeof(a))
#define open(s1,s2) freopen(s1,"r",stdin),freopen(s2,"w",stdout);
#define For(i,l,r) for(int i=l;i<=r;i++)
#define _For(i,l,r) for(int i=r;i>=l;i--)
using namespace std;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const ll N=2e5+10;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
ll n,m,k,q,u,v,l,r,cnt,lim;
ll a[N],dp[N],pre[N],nxt[N],ans[N];
bool f[N];
vector<ll> E[N],G[N];
vector<pi> Q[N];
namespace Tree{
	ll a[N];
	void add(ll x,ll v){
		for(int i=x;i<=k;i+=lowbit(i))
		  a[i]+=v;
	}
	ll query(ll x){
		ll sum=0;
		for(int i=x;i;i-=lowbit(i))
		  sum+=a[i];
		return sum;
	}
};
void add(ll u,ll v){
	E[u].push_back(v);
} 
int main(){
	read(),n=read(),m=read(),k=read(),q=read();
	lim=sqrt(m);
	while(m--){
		u=read(),v=read();
		add(u,v);
		if(v==1)
		  f[u]=1;
	}
	for(auto v:E[1])
      dp[v]=1;
    For(u,1,n)
      if((ll)E[u].size()>lim)
        for(auto v:E[u])
          G[v].push_back(u);
    For(i,1,k){
    	a[i]=read();
    	if(f[a[i]])
    	  dp[i]=i;
    	else if((ll)E[a[i]].size()<=lim){
    		for(auto v:E[a[i]])
    		  dp[i]=max(dp[i],pre[v]);
		}
		else
		  dp[i]=nxt[a[i]];
		pre[a[i]]=dp[i];
		for(auto v:G[a[i]])
		  nxt[v]=max(nxt[v],dp[i]);
	}
	For(i,1,q){
		l=read(),r=read();
		Q[r].push_back({l,i});
	}
	For(i,1,n)
	  pre[i]=0;
	For(i,1,k){
		if(pre[a[i]]){
			Tree::add(pre[a[i]],-1);
			cnt--;
		}
		if(dp[i]){
			Tree::add(dp[i],1);
			pre[a[i]]=dp[i];
			cnt++;
		}
		for(auto t:Q[i])
		  ans[t.se]=n-1-cnt+Tree::query(t.fi-1);
	}
	For(i,1,q){
		write(ans[i]);
		putchar('\n');
	}
	return 0;
}
```
