> 有长度为 $L$ 的一维空间，和长度为 $a_1\sim a_n$ 的物品。
>
> 现按照编号**从小到大**的顺序依次将物品放入空间中，对于第 $i$ 个物品：
>
> - 如果当前空间存在一段长度 $\ge a_i$ 的连续区间，则你**必须**将其放入一段长度 $\ge a_i$ 的连续区间中，并将长度为 $L'$ 的连续段分割为 $x,L'-a_i-x(x\in [0,L'-a_i])$ 两个新连续区间。
> - 否则跳过第 $i$ 个物品。
>
> 问按照编号**从小到大**的顺序考虑完所有物品后，所有被放入空间的物品的长度之和的可能值，从小到大输出。
>
> $n\le 14,L,a_i\le 10^{16}$。

发现 $n\le 14$，考虑状压，令 $sum_S=\sum_{i\in S}a_i$。

我们可以枚举被放入空间的物品集合 $S$，看是否存在一种方案满足恰好放入 $S$ 中所有物品，此时补集 $U/S$ 一定不能被放入。

发现我们每放入一个物品，就会把区间分成两个子区间，而我们只关心当前区间的长度 $len$，和要放入这个区间的物品集合 $S$，一定不能放入的物品集合 $T$，于是我们定义 dp 状态，$f_{i,len,S,T}=0/1$ 表示只考虑 $i\sim n$，当前区间长度为 $len$，两个物品集合分别为 $S,T$ 是否可行，枚举 $len,S$ 的分割递归下去。

但我们发现 $len$ 的值域很大，所以考虑把 $len$ 作为 $f$ 值，状态变为 $f_{i,S,T}=len$，发现合法的 $len$ 对于 $(i,S,T)$ 是连续的（这个显然，如果 $len$ 合法，那么对于 $len'\ge sum_S$，我们选择一些空区间累计减去 $len-len'$ 的长度，显然依旧合法），$len$ 最小为 $sum_S$，是左闭右开区间，所以我们令 $len\in [sum_S,f_{i,S,T})$。

考虑具体递归，处理当前物品 $i$：

- 若 $i\in T$，那么 $f_{i,S,T}=f_{i+1,S,T/\{i\}}$。
- 若 $i\in S$，那么枚举 $S/\{i\}$ 的分割 $S',S''$：$f_{i,S,T}=\max\{f_{i+1,S',T}+f_{i+1,S'',T}\}+a_i$。
- 否则 $f_{i,S,T}=\min(a_i,f_{i+1,S,T})$（取 $\min$ 是因为 $a_i$ 不能被放入）。

对于 $dfs(i,S,T)$，对 $S$ 枚举子集是 $\mathrm{O}(2^{|S|})$ 的。

于是总枚举次数是 $\sum_{S,T\sube [n]\land S\cap T=\varnothing}2^{|S|}$，也就是对于物品 $i$，有 $4$ 种状态，属于 $S$ 第一个子集/第二个子集，属于 $T$ 或者都不属于，时间复杂度为 $\mathcal{O}(4^n)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define lowbit(x) ((x)&(-x))
using namespace std;
const int MAXN = 14 + 5;
const int MR = (1<<14) + 5;
const ll inf = 1e18;

ll L;
int n,U;
ll a[MAXN],sum[MR];
int lg[MR];
unordered_map<int,ll>f[MAXN][MR];
vector<ll>Ans;

ll dfs(int i,int S,int T){
	if(i>n) return inf;
	if(((T>>i-1)&1)&&a[i]<=sum[S]) return -inf;
	if(f[i][S].count(T)) return f[i][S][T];
	if((T>>i-1)&1) return f[i][S][T]=min(a[i],dfs(i+1,S,T^(1<<i-1)));
	else if((S>>i-1)&1){
		ll mx=-inf;
		for(int nS=(S^(1<<i-1));;nS=(nS-1)&(S^(1<<i-1))){
			mx=max(mx,dfs(i+1,nS,T)+dfs(i+1,(S^(1<<i-1))^nS,T));
			if(!nS) break;
		}
		return f[i][S][T]=a[i]+mx;
	}
	else return f[i][S][T]=dfs(i+1,S,T);
}

int main(){
	scanf("%lld%d",&L,&n),U=(1<<n)-1;
	FL(i,1,n) scanf("%lld",&a[i]);
	lg[0]=-1;
	FL(i,1,U) lg[i]=lg[i>>1]+1;
	sum[0]=0;
	FL(S,1,U) sum[S]=sum[S^lowbit(S)]+a[lg[lowbit(S)]+1];
	FL(S,0,U)
		if(sum[S]<=L&&L<dfs(1,S,U^S))
			Ans.push_back(sum[S]);
	sort(Ans.begin(),Ans.end());
	Ans.erase(unique(Ans.begin(),Ans.end()),Ans.end());
	printf("%d\n",(int)Ans.size());
	for(ll i:Ans) printf("%lld ",i);
	puts("");
}
```
