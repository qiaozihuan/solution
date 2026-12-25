好恐怖。

观察 $\ominus$ 的性质：
1. $x\ominus y\le x$。
2. 若 $x\le y$，则对于任意 $z$ 有 $x\ominus z\le y\ominus z$。
3. 不支持结合律，但是 $(x\ominus y)\ominus z\le x\ominus(y\ominus z)$。证明简单，拆位分讨 $y=0/1$。
4. $x\ominus y=x\operatorname{and}(\neg y)=x-(x\operatorname{and}y)$，拆位证。
5. 如果 $x$ 的每一位都不超过 $y$ 的对应位（即存在 $t$ 使得 $x\operatorname{or}t=y$），那么对于任意 $z$ 都有 $z\ominus x\ge z\ominus y$，因为是不退位减法。
6. 以上性质对于每一位都适用。换句话说，对于任意 $i$，上面的（不）等号两边都变为二进制第 $i$ 位的值，（不）等式仍成立。原因很简单，5 条性质都可以通过拆位证明。

计算 $f(l,r)$，考虑表达式树。性质 3 说明，左旋后的值不变大，右旋后的值不变小，所以根的左子树大小为 1 最优。性质 5 和性质 6 又表明，根的右子树的值要尽量小，因此根的右儿子的右子树大小不超过 1（性质 3）。性质 2 表明，根的右儿子的左子树的值要尽量小，这与根的右子树结构相同。

因此，表达式树长成这样：\
![](https://cdn.luogu.com.cn/upload/image_hosting/xb0i7ym6.png?x-oss-process=image/resize,m_lfit,h_442,w_715)

所以 $f(l,r)$ 一定能表示成 $x\ominus(y\ominus a_?\ominus\cdots\ominus a_?)$。除 $x,y$ 以外其它 $a[l,r]$ 都在 $a_?$ 中。

又由性质 4 得出，上式为 $x-[x\operatorname{and}(y\ominus a_?\ominus\cdots\ominus a_?)]$。

根据 $\ominus$ 的意义“二进制不退位减法”，$y\ominus a_?\ominus\cdots\ominus a_?=y\ominus(a_?\operatorname{or}\cdots\operatorname{or} a_?)$ 又由性质 4 化为 $y\operatorname{and}[\neg(a_?\operatorname{or}\cdots\operatorname{or} a_?)]$。

那么 $f(l,r)=x-[x\operatorname{and}y\operatorname{and}\neg(a_?\operatorname{or}\cdots\operatorname{or} a_?)]$。

容易发现，方括号内的值较容易取到 $0$，因为它是三个数的按位与。

事实上，如果 $r-l+1\ge 27$，一定能取到最优情况 $x=\max\limits_{i=l}^r a_i$ 且 $y\operatorname{and}\neg(a_?\operatorname{or}\cdots\operatorname{or} a_?)=0$。
:::info[证明]{open}
忽略 $x=\max\limits_{i=l}^r a_i$，区间内剩余至少 26 个数。

在这些剩余的数中，定义一个数是特殊的，当且仅当它存在某一位是 1，且其它剩余的数在这一位是 0。

显然特殊的数最多 25 个（因为 $0\le a_i< 2^{25}$），不特殊的数一定存在。

$y$ 取任意一个不特殊的数，那么它取 1 的每一位，在 $a_?$ 中也存在这一位取 1 的，因此总是可以构造 $y\operatorname{and}\neg(a_?\operatorname{or}\cdots\operatorname{or} a_?)=0$。
:::

于是，先将所有区间的 $\max$ 加到答案，可以笛卡尔树，再枚举长度小于 27 的区间减去它，再暴力计算这些区间的答案。

计算区间的答案，可以枚举 $x,y$，再维护前后缀 $\operatorname{and}$ 以及 $x,y$ 之间的 $\operatorname{and}$ 以 $\mathcal O(1)$ 计算 $a_?\operatorname{or}\cdots\operatorname{or} a_?$。

时间复杂度 $\mathcal O(n\log^3 V)$，无法通过。

有结论：$x$ 一定取区间最大值或次大值。
:::info[证明]{open}
设 $mx$ 为最大值，$cmx$ 为次大值。

使用反证法，假设 $x<cmx$，即需证此时不是最优答案。

如果某个二进制位在 $x$ 中为 1 且在至少两个其它数中为 1，那么 $a_?\operatorname{or}\cdots\operatorname{or} a_?$ 在这一位上为 1，答案的这一位必然为 1。

取 $x,mx,cmx$ 的 LCP 往后一位，那么 $mx$ 在这一位为 1，$x$ 在这一位为 0，则答案在这一位为 0。

令 $y\larr x,x\larr mx$，那么答案的前面位不变，这一位变为 1，一定更优，得证。
:::
所以把枚举 $x$ 变为 $\mathcal O(1)$ 了，时间复杂度 $\mathcal O(n\log^2 V)$。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mid ((l+r)>>1)
#define bmid ((l+r+1)>>1)
#define pb push_back
#define eb emplace_back
#define mp make_pair
#define fswap(a,b) ((a)^=(b)^=(a)^=(b))
using namespace std;
using ll= long long;
#ifndef ONLINE_JUDGE
template <typename tp>
void _debug(const tp& t) {cerr<<t<<'\n';}
template <typename tp,typename... args>
void _debug(const tp& t, const args&... rest) {cerr<<t<<' ';_debug(rest...);}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
constexpr int N=200005,H=N<<2,inf=1000000000,mod=998244353;
int n,top,a[N],stk[N],lc[N],rc[N];
int ans;
void dfs(int u,int l,int r) {
	ans=(ans+(r-u+1ll)*(u-l+1)%mod*a[u])%mod;
	if(lc[u]) dfs(lc[u],l,u-1);
	if(rc[u]) dfs(rc[u],u+1,r);
}
#define fan(x) (((1<<26)-1)^x)
int pre[N],suf[N];
int f(int l,int r,int p) {
	if(!p) return 0;
	pre[l-1]=suf[r+1]=0;
	for(int i=l;i<=r;i++)
		pre[i]=pre[i-1]|a[i];
	for(int i=r;i>=l;i--)
		suf[i]=suf[i+1]|a[i];
	int ret=0,now=0;
	const int x=a[p];
	for(int q=p-1;q>=l;q--) {
		if(q+1<p) now|=a[q+1];
		const int y=a[q],z=pre[q-1]|suf[p+1]|now;
		ret=max(ret,x-(x&y&fan(z)));
	}
	now=0;
	for(int q=p+1;q<=r;q++) {
		if(p+1<q) now|=a[q-1];
		const int y=a[q],z=pre[p-1]|suf[q+1]|now;
		ret=max(ret,x-(x&y&fan(z)));
	}
	return ret;
}
int main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int i=1;i<=n;i++) {
		int k=top;
		while(k&&a[stk[k]]<a[i]) k--;
		if(k) rc[stk[k]]=i;
		if(k<top) lc[i]=stk[k+1];
		stk[++k]=i;
		top=k;
	}
	dfs(stk[1],1,n);
	a[0]=-1;
	for(int j=1;j<=n;j++)
		for(int i=max(j-27+1,1);i<=j;i++) {
			int mx=0,cmx=0;
			for(int k=i;k<=j;k++) {
				if(a[k]>a[mx]) {
					cmx=mx;
					mx=k;
				} else if(a[k]>a[cmx]) {
					cmx=k;
				}
			}
			const int now=i==j?a[i]:max(f(i,j,mx),f(i,j,cmx));
			ans=(ans-a[mx]+now+mod)%mod;
		}
	cout<<ans;
	return 0;
}
```
