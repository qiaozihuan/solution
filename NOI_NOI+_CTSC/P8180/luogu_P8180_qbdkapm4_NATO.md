很好的一道计数题，但有人场上因为循坏边界而写挂了。

### 思路浅析：

（下默认 $l$ 数组均自增 $1$，$r$ 数组均自减 $1$。）

考虑题目中未打乱的一个 $[l_i,r_i]$ 的意义即为 $a_i$ 是区间 $[l_i,r_i]$ 的最小值。

对于每个数都求出这样一个东西让我们想到了笛卡尔树。

但是 $l,r$ 被分别重排过，似乎我们并不能得到重排前的笛卡尔树，该怎么办呢？

我们在这里断言：重排前的笛卡尔树有且仅有一种形态！

下面笔者将通过唯一构造出该笛卡尔树证明这一结论。

考虑强行构造笛卡尔树。

如果我们能够不断地找到一个区间的最小值，我们就构造出了笛卡尔树。

我们先考虑如何找到全局最小值。

考虑如何用我们得到的信息表示“全局最小值”这一条件。

考虑在全局最小值左边的那些数的 $r$ 都必然 $<$ 全局最小值的位置（下设为 $x$），即对 $r$ 做前缀和（下设为 $sr$）有 $sr_{x-1}=x-1$。

同理可知对 $l$ 做后缀和（下设为 $sl$）后有 $sl_{x+1}=n-x$。

考虑 $sr_{x-1}=x-1$ 和 $sl_{x+1}=n-x$ 的意义，容易发现一个位置 $i$ 满足 $sr_{i-1}=i-1$ 则该位置必然是一个前缀最小值（考虑它左边的那些数的 $r$ 都被它“拦”下来了），同理可得满足 $sl_{i+1}=n-i$ 的位置 $i$ 必然是一个后缀最小值。

既是前缀最小值又是后缀最小值，这显然只有最小值才可能满足的条件！

冷静下来考虑，既是前缀最小值又是后缀最小值说明它必然是最后一个前缀最小值！

所以我们只要找到最后一个满足 $sr_{i-1}=i-1$ 的 $i$ 即可，$l$ 毛用没有。

考虑一般化上述解法建笛卡尔树。

考虑我们需要快速求出区间 $[l,r]$ 的最小值位置，考虑由于我们是分治到这个位置的，所以 $l-1$ 必然是当前节点笛卡尔树的祖先，左边的 $r$ 都被“拦下来了”，所以 $sr_{i-1}-sr_{l-1}$ 必然只包含了区间 $[l,i-1]$ 的 $r$。

条件即可写为满足 $sr_{i-1}-sr_{l-1}=(i-1)-(l-1)$ 的最大 $<r$ 的 $i$。

套路地，将 $i-1$ 和 $l-1$ 分置两边，化为 $sr_{i-1}-(i-1)=sr_{l-1}-(l-1)$。

开桶存 $sr_{i}-i$ 相同的值，用 $sr_{l-1}-(l-1)$ 的那个桶二分找到最大 $<r$ 的 $i$ 即可 $O(\log n)$ 找到一个区间的最小值位置。

由是则可以 $O(n\log n)$ 递归建笛卡尔树矣。

上述过程显然是唯一确定地还原了重排前的笛卡尔树。

求一颗笛卡尔树对应的排列数是典，考虑子树 DP 合并左右儿子：

$dp_i=dp_{ls_i}\times dp_{rs_i}\times C_{sz_{ls_i}+sz_{rs_i}}^{sz_{ls_i}}$

组合意义过于显然，懒得讲了。

于是我们只使用 $r$ 以 $O(n\log n)$ 解决了此题。

#### 参考代码：

在此对煞笔出题人开闹餐 $128$ MB 空间卡递归栈空间的行为表示强烈抗议！

代码使用了 `queue` 代替递归实现。


```cpp
#include<bits/stdc++.h>
#define ll int
using namespace std;
const int MOD=998244353,MAXN=1000000;
int n,r[1000005];
int sr[1000005];
vector<int>c[2000005];
ll dp[1000005];
ll f[1000005],inv[1000005];
ll C(ll n,ll m)
{
	return f[n]*1ll*inv[m]%MOD*1ll*inv[n-m]%MOD;
}
ll ls[1000005],rs[1000005];
ll lv;
ll qpow(ll a,ll b)
{
	ll res=1;
	while(b)
	{
		if(b&1)res=res*1ll*a%MOD;
		a=a*1ll*a%MOD;b>>=1;
	}
	return res;
}
struct px
{
	ll l,r,where;
}a[1000005];
ll cot;
queue<px>k;
#define ls(id) ls[id]
#define rs(id) rs[id]
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	ll cs;
	for(ll i=1;i<=n;++i)cin>>cs;
	for(ll i=1;i<=n;++i)cin>>r[i],--r[i],++sr[r[i]];
	for(ll i=1;i<=n;++i)sr[i]+=sr[i-1];
	f[0]=1;
	for(ll i=1;i<=n;++i)f[i]=f[i-1]*1ll*i%MOD;
	inv[n]=qpow(f[n],MOD-2);
	for(ll i=n-1;i>=0;--i)inv[i]=inv[i+1]*1ll*(i+1)%MOD;
	ll mw=0;
	for(ll i=n-1;i>=0;--i)
		if(sr[i]==i)
		{
			mw=i+1;break;
		}
	for(ll i=0;i<n;++i)
	c[sr[i]-i+MAXN].emplace_back(i);
	k.push((px){1,n,mw});
	while(!k.empty())
	{
		px now=k.front();k.pop();
		ll where=now.where,l=now.l,r=now.r;
		if(l==r)
		{
			dp[where]=1;continue;
		}
		a[++cot]=now;
		if(where!=l)
		{
			lv=MAXN+sr[l-1]-(l-1);
			ll lid=lower_bound(c[lv].begin(),c[lv].end(),where-1)-c[lv].begin();
			--lid;lid=c[lv][lid]+1;
			ls[where]=lid;
			if(l!=where-1)
			k.push((px){l,where-1,lid});
			else dp[l]=1;
		}
		if(where!=r)
		{
			lv=MAXN+sr[where]-where;
			ll rid=lower_bound(c[lv].begin(),c[lv].end(),r)-c[lv].begin();
			--rid;rid=c[lv][rid]+1;
			rs[where]=rid;
			if(where+1!=r)
			k.push((px){where+1,r,rid});
			else dp[r]=1;
		}
	}
	for(ll i=cot;i;--i)
	{
		ll where=a[i].where,l=a[i].l,r=a[i].r;
		if(ls(where)&&rs(where))
		{
			ll lsz=(where-1)-l+1,rsz=r-where;
			dp[where]=dp[ls(where)]*1ll*dp[rs(where)]%MOD*C(lsz+rsz,lsz)%MOD;
		}
		else if(ls(where))dp[where]=dp[ls(where)];
		else dp[where]=dp[rs(where)];
	}
	cout<<dp[mw];
}//考虑可否建出笛卡尔树？（如何还原 l,r？） 
//若能则转化为放球问题
//建树过程证明考虑前缀最小值和后缀最小值有且仅有一个交？
```
