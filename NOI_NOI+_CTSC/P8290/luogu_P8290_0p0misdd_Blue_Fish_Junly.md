我们先把问题转化一步：给定一棵树，树中每个点都具有两个权值 $l_i$ 和 $r_i$。

题目有两问。若一条路径上每个点都附了权值 $s$，且取路径上任意点均有 $l_i \le s_i \le r_i$，且这条路径上最大权和最小权差值 $\le k$，则称该路径满足 $k$ 条件，路径的权值为 $s_i$ 的和。 

第一问问的是：有多少条不同路径满足 $k$ 条件？

第二问问的是：满足 $k$ 条件的所有不同路径的权值之和是多少？ 

两问答案均对 $10^9+7$ 取模。

---

我们来考虑将问题限制起来，因为最大值和最小值这俩玩意本身就很难去维护。

我们枚举最小值 $L$，那么所有元素都能落在 $[L,L+K]$ 区间就可以了。

不过这个时候你无法确定最小值究竟是不是 $L$，所以我们直接一个容斥让它减去 $[L+1,L+K]$ 的可能值就能够确认 $L$ 的答案了。

于是问题立马转化为：给定你一棵树，链上所有点的值都落在某个固定的区间里的方案数和权值和分别是多少？

我们对于每个点维护两个值，可选的方案数 $c_i$ 和可选值的总和 $s_i$。

这两个值能快速求吗？其实很简单，我们去求 $[l_i,r_i]$ 与 $[L,R]$ 的交就可以了。随后我们设这个交值为 $[l',r']$，就能够立即得到可选的方案数 $c_i=r'-l'+1$，可选值的总和 $s_i=\frac{(l'+r')(r'-l'+1)}{2}$。当然如果它们的交是 $\varnothing$，我们就直接让这两个值都为 $0$ 就好了。

很容易想到，在一条链上所有点做出的方案数贡献即为可选方案数的乘积，而不同路径的权值之和即为每个点的贡献乘上其它点的可能个数，这玩意再相加。

于是可以设出来一个 dp 状态了。我们设：

- $dp_i$ 表示以 $i$ 为根的子树中以 $i$ 为一个端点的、向下延伸的所有合法链的方案数。
- $f_i$ 表示以 $i$ 为根的子树中以 $i$ 为一个端点的、向下延伸的所有合法链的权值和。

它们的初始值就是 $c_i$ 和 $s_i$。

尝试在树上跑 dp 看看这两个状态能不能合。不妨进入一个已经合并了部分儿子的情况，则需要合并父亲及已经遍历过的子树的 dp 值 $dp_u,f_u$ 与儿子的 dp 值 $dp_v,f_v$。

那么，添加的方案数就是 $dp_u \cdot dp_v$，而添加的权值和就是 $dp_u \cdot f_v + dp_v \cdot f_u$。我们不将这些计入这个点，而是记录在全局的答案中。

我们还要改变父亲的 dp 信息，如下：

新产生以 $u$ 为端点的链的方案数恰等于 $v$ 的方案数与 $u$ 自己的方案数之积，所以要做：

$$
dp_u \leftarrow dp_u + dp_v \cdot c_u
$$

新链的总权值恰等于 $u$ 的权值加上 $v$ 链自己的权值和，所以要做：
$$
f_u \leftarrow f_u + f_v \cdot c_u + dp_v \cdot s_u
$$

如果照着这个转移，单次的时间复杂度就是 $\mathcal{O}(n)$ 的。但是我们要对于每个 $l$ 执行相关操作（不然 $c$ 和 $s$ 的值都不一样），所以时间复杂度就会爆炸掉。

我们考虑从问题本质思考，你会发现 $L$ 对一个特殊答案的影响无非就是影响了下面两个值：

$$
l'=\max\{L,l_i\}, r'=\min\{R,r_i\}
$$

但是，真的每次修改 $L$ 都会影响区间 $[l'_i,r'_i]$ 吗？

实际上，我们发现途中只有 $4$ 个重要的断点：

- 当 $L \ge l_i-k$ 时，两个区间开始出现相交区域，其左端点为 $l_i$。
- 当 $L \ge l_i$ 时，左端点 $l'_i$ 从 $l_i$ 变为 $L$。
- 当 $L \ge r_i-k$ 时，右端点 $r'_i$ 从 $R$ 变为 $r_i$。
- 当 $L \ge r_i$ 时，两个区间的交集彻底变为 $\varnothing$。

我们看看此时 $c_i$ 和 $s_i$ 关于 $L$ 的变化：

- $c_i$ 要么是常函数，要么是一次函数，且斜率在 $[-1,1]$ 中。
- $s_i$ 是两个一次函数的积除以常数，所以是二次函数。

我们注意到 dp 过程中只有加法运算和乘法运算，这意味着问题在每一个分段区间中都是一个关于 $L$ 的多项式。

那么这个次数能达到最多多高呢？如果是方案数，每一个节点只能提供 $1$ 次，那 $n$ 个节点就 $n$ 次呗。

如果是权值和，那就是一个二次乘上一大堆一次，那 $n$ 个节点就 $n+1$ 次呗。

你还能发现，我们要求的是 $\textrm{ans}=\mathrm{solve}(L,L+k)-\mathrm{solve}(L+1,L+k)$ 关于 $L$ 的前缀和。显然，前缀和又会让答案增加一次。

既然全局答案在每一段里都是次数已知且较小的多项式，我们就不需要对段内每一个 $L$ 都跑一遍 $\mathcal{O}(n)$ 的 dp。

具体想法：
- 在一个分段区间内，如果我们能知道这个多项式在若干个点上的值，就可以用插值方法求出该区间任意一点的值。
- 确定一个 $d$ 次多项式需要 $d+1$ 个点。这里我们取稍多一些的点（比如 $n+3$ 个）来唯一确定前缀和多项式。

因此，算法变成：

- 把 $L$ 的值域切成若干段，保证段内多项式不变。
- 对每一段，先用 dp 暴力计算出前 $n+3$ 个 $L$ 的 $\textrm{ans}_L$ 并累加，得到前缀和在那些点的值。
- 如果这段的长度超过 $n+3$，则用拉格朗日插值直接算出这段末尾处的前缀和，跳过中间那些 $L$。

这样，我们就把计算量从“值域大小”降到了“每段 $n$ 次”，也就是 $\mathcal{O}(n^3)$。

此题可解。

---

本题较难，篇幅有限，其余实现问题和细节问题详见代码及注释；若遇正确性问题，请私信提出。

```cpp line-numbers
#include<bits/stdc++.h>
#define mu(a,b) ((1ll*(a)*(b))%p)
#define pl(a,b) ((a+b)%p)
#define mi(a,b) (((a-(b))%p+p)%p)
#define inv(a) (slow_power(a,p-2))
#define pii pair<int,int>
#define F first
#define S second
#define p 1000000007
#define N 205
using namespace std;
int n,k,L[N],R[N],dp[N],f[N],fr,to,maxcut,ans1,ans2;
int fact[N<<1],inv_fact[N<<1];
vector<int> vec[N];
vector<int> cut; // 即表示断点
vector<int> px,py1,py2; // 都表示坐标 
using namespace std;
inline int slow_power(int a,int b) {
	int res=1;
	while(b) {
		if(b&1) res=mu(res,a);
		a=mu(a,a),b>>=1;
	}
	return res;
}
inline int construct(vector<int>& x,vector<int>& y,int nowx) { // 拉格朗日插值法在横坐标为连续整数时有一种特殊的 O(n) 解决技巧 
    int m=y.size();
    vector<int> pre(m),suf(m);
    pre[0]=1;
    for(int i=1; i<m; i++) pre[i]=mu(pre[i-1],mi(nowx,i));
    suf[m-1]=1;
    for(int i=m-2; i>=0; i--) suf[i]=mu(suf[i+1],mi(nowx,i+2));
    int ans=0;
    for(int i=0; i<m; i++) {
       int term=mu(y[i],mu(pre[i],suf[i]));
       term=mu(term,mu(inv_fact[i],inv_fact[m-1-i]));
       if((m-1-i)&1) term=mi(0,term);
        ans=pl(ans,term);
    }
    return ans;
}
int cnt1,cnt2;
inline void dfs(int x,int fa,int le,int ri){ // 计算 dp 数组 
	int lp=max(le,L[x]),rp=min(ri,R[x]);
	int c; long long s;
	if(lp<=rp){ c=rp+1-lp; s=(1ll*(lp+rp)*c)/2; s%=p; }
	else c=0,s=0;
	dp[x]=c,f[x]=s;
	cnt1=pl(cnt1,c);
	cnt2=pl(cnt2,s);
	for(int i=0; i<vec[x].size(); i++){
		int y=vec[x][i];
		if(y==fa) continue;
		dfs(y,x,le,ri);
		cnt1=pl(cnt1,mu(dp[x],dp[y])); // 给大答案直接加上 
		cnt2=pl(cnt2,pl(mu(dp[x],f[y]),mu(dp[y],f[x]))); 
		dp[x]=pl(dp[x],mu(dp[y],c)); // 贡献给这个点为顶点的树链 
		f[x]=pl(f[x],pl(mu(f[y],c),mu(dp[y],s)));
	}
	return;
}
inline pii solve(int le,int ri){
	cnt1=0,cnt2=0;
	dfs(1,0,le,ri);
	return (pii){cnt1,cnt2};
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	fact[0]=1;
	for(int i=1; i<(N<<1); i++) fact[i]=mu(fact[i-1],i);
	inv_fact[409]=slow_power(fact[409],p-2);
	for(int i=(N<<1)-2; i>=0; i--) inv_fact[i]=mu(inv_fact[i+1],i+1);
	cin>>n>>k;
	for(int i=1; i<=n; i++) cin>>L[i]>>R[i],maxcut=max(maxcut,R[i]); // 断点只能出现在 l,r,l-k 和 r-k，其中上界就是 r。
	for(int i=1; i<n; i++) {
		cin>>fr>>to;
		vec[fr].push_back(to);
		vec[to].push_back(fr);
	}
	cut.push_back(maxcut+1);
	cut.push_back(0);
	for(int i=1; i<=n; i++) {
		if(L[i]>k) cut.push_back(L[i]-k); // 断点类型 1：区间的交开始出现
		cut.push_back(L[i]); // 断点类型 2：左端点变为 L
		if(R[i]>k) cut.push_back(R[i]-k); // 断点类型 3：右端点变为 R
		cut.push_back(R[i]); // 断点类型 4：区间的交变为滚木
	}
	sort(cut.begin(),cut.end());
	cut.erase(unique(cut.begin(),cut.end()),cut.end());
	for(int i=0; i+1<cut.size(); i++) {
		int st=cut[i],ed=cut[i+1]-1;
		px.clear();
		py1.clear();
		py2.clear();
		for(int j=0; j<=n+2; j++) {
			int L=st+j;
			if(L>ed) break;
			pii A=solve(L,L+k),B=solve(L+1,L+k);
			int add1=mi(A.first,B.first),add2=mi(A.second,B.second);
			ans1=pl(ans1,add1);
			ans2=pl(ans2,add2);
			px.push_back(L-st+1);
			py1.push_back(ans1);
			py2.push_back(ans2);
		}
		if(st+n+2<ed) { // 差值以计算 ed 答案 
			ans1=construct(px,py1,ed-st+1);
			ans2=construct(px,py2,ed-st+1);
		}
	}
	cout<<ans1<<"\n"<<ans2;
	return 0;
}
```
