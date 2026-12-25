观察题目。我们设 $dp_i$ 为第 $i$ 辆车开始加工的时间。那么某辆车轮到某个人加工时，他必须已经做完了前面所有车的工作。设 $g_i$ 为 $\sum_{j=1}^{i} t_j$。那么则有：

$$
dp_i+g_{j-1}\times f_i\ge dp_{i-1}+g_j\times f_{i-1}
$$

也就是：

$$
dp_i=dp_{i-1}+\max\{g_j\times f_{i-1}-g_{j-1}\times f_i\}
$$

$\max$ 里的东西看起来很可以斜率优化，故考虑把 $\max$ 里的东西变换一下，把它变成一项。

$$
\begin{align*}

g_j\times f_{i-1}-g_{j-1}\times f_i&=g_{j-1}\times f_{i-1}+t_j\times f_{i-1}-g_{j-1}\times f_i\\

&=g_{j-1}\times (f_{i-1}-f_i)+t_j\times f_{i-1}\\

\end{align*}
$$

这虽然看起来还是两项，但是没关系呀，我们用分数把它强行凑成一项：

$$
\begin{align*}

g_{j-1}\times (f_{i-1}-f_i)+t_j\times f_{i-1}&=g_{j-1}\times (f_{i-1}-f_i)+t_j\times (f_{i-1}-f_i)\times \frac{f_{i-1}}{f_{i-1}-f_i}\\

&=(f_{i-1}-f_i)(g_{j-1}+t_j\times \frac{f_{i-1}}{f_{i-1}-f_i})

\end{align*}
$$

代回原式，就有：

$$
\begin{align*}

dp_i&=dp_{i-1}+\max\{g_j\times f_{i-1}-g_{j-1}\times f_i\}\\

&=dp_{i-1}+(f_{i-1}-f_i)\times \max\{g_{j-1}+t_j\times \frac{f_{i-1}}{f_{i-1}-f_i}\}

\end{align*}
$$

这样，这个我们就把它化成了斜率优化的经典形式。不用动脑子，上李超线段树即可。向线段树内插入若干条 $k=t_j,b=g_{j-1}$ 的线段，再查询 $x=\frac{f_{i-1}}{f_{i-1}-f_i}$ 时线段的最大值。

这里补充一下李超线段树的做法。容易发现这个题中，虽然插入的线段 $k$ 和 $b$ 都是整数，但是查询的横坐标 $x$ 有可能是小数。这时候不能还用整数插入线段。因为这样的话线段树里只会存储整数点较优的线段，但是它们不一定在小数坐标上最优。如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/9nkzl7vf.png)

图中的三条线段分别是 $y=-5x+15$，$y=5x$ 和 $y=8$。

容易发现，在 $x\le 1$ 时线段一最优，在 $x\ge 2$ 时线段二最优。所以线段树中只会存储这两条线段的编号。但是 $x=1.5$ 时显然线段三最优，所以直接按整数做是错的。

那么怎么办呢，我们可以直接动态开点一下，再暴力在小数范围内插入线段。也就是单位区间大小不设为 $1$，而设为 $10^{-8}$。反正是动态开点，到了空节点直接返回即可，时间复杂度 $O(n\log m)$（$m$ 为最小单位个数，大约为 $1\times 10^{16}$）。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ld long double
using namespace std;
const ll N=1e5+10,H=1e9+10;
const ll inf=1e15+10;
const ld eps=1e-8;
ll n,m,t[N],f[N];
ll dp[N];
struct sgt{
	ll cnt=0,tot=0,root=0;
	struct Line{ll k,b;}L[N]={{0,-inf}};
	struct node{ll ls,rs,num;}tr[N];
	#define ls tr[p].ls
	#define rs tr[p].rs
	#define num tr[p].num
	inline ld calc(ll p,ld x){return L[p].k*(x-H)+L[p].b;}
	inline void add(ll k,ll b){return void(L[++tot]={k,b});}
	inline void upd(ll& p,ld l,ld r,ll u){
		if(r-l<eps) return;
		if(!p) p=++cnt;
		if(!num) return void(num=u);
		ld mid=(l+r)/2;
		ll op1=calc(u,mid),op2=calc(num,mid);
		if(op1>op2) swap(u,num);
		op1=calc(u,l),op2=calc(num,l);
		if(op1>op2) upd(ls,l,mid,u);
		op1=calc(u,r),op2=calc(num,r);
		if(op1>op2) upd(rs,mid+eps,r,u);
		return;
	}
	inline ll query(ld x,ll p,ld l,ld r,ll ans){
		ld mid=(l+r)/2;
		if(calc(num,x)>calc(ans,x)) ans=num;
		if((r-l<eps)||(!p)) return ans;
		if(mid>=x) ans=query(x,ls,l,mid,ans);
		if(mid<x) ans=query(x,rs,mid+1,r,ans);
		return ans;
	}
}T;
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>t[i],t[i]+=t[i-1];
	for(int i=1;i<=m;i++) cin>>f[i];
	for(int i=1;i<=n;i++){
		T.add(t[i-1],t[i]-t[i-1]);
		T.upd(T.root,0,H*2,i);
	}
	for(int i=1;i<=m;i++){
		ll op=T.query((f[i-1]-f[i])*1.0/f[i-1]+H,T.root,0,H*2,0);
		dp[i]=dp[i-1]+t[op]*f[i-1]-t[op-1]*f[i];
	}
	cout<<dp[m]+t[n]*f[m]<<'\n';
	return 0;
}
```
:::
