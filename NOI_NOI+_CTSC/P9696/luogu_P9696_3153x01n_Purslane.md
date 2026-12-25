# Solution

不是哥们，我想了一个小时这道题？

考虑固定 $k$ 怎么算答案。

如果调换之后和比之前大，那么 $a_{1}$ 到 $a_k$ 的与或者 $a_{k+1}$ 到 $a_n$ 的与至少有一个的某一个二进制为会从 $0$ 变成 $1$。不妨设是 $a_1$ 到 $a_k$。

发现我们一定会把这个二进制位从左到右第一个 $0$ 出现的的位置给选出来，和右边交换。也就是说，左边一共只有 $O(\log V)$ 个决策点。

考虑固定左边决策点之后（为了方便，下文设为 $p$），怎么选择右部决策点 $q$。

显然如果一个二进制位在全局与中出现，它的贡献是恒定的，可以不用管他。

1. 如果 $a_p$ 的二进制 $t$ 对应位是 $1$：
  - 如果 $a_{q}$ 是右边唯一一个对应二进制位为 $0$ 的，我们交换它可以获得 $+2^t$ 的贡献。发现这样的 $q$ 也只有 $O(\log V)$ 个，我们可以暴力检验这些的答案，后面不考虑此类贡献；
  - 如果 $a_1$ 到 $a_k$ 所有数都含有 $2^t$，那么交换的 $a_q$ 如果含有对应位会获得 $+2^t$ 的贡献。
  - 否则不产生任何影响。
2. 如果 $a_p$ 的二进制 $t$ 对应位是 $0$：
  - 如果 $a_p$ 是左边位置中唯一一个不含 $2^t$ 的位置，那么如果 $a_q$ 含有 $2^t$ 位会获得 $+2^t$ 的贡献。
  - 否则不产生任何影响。

发现固定 $p$ 的时候，$k$ 越往前移动，就越容易出现 $+2^t$ 的贡献。所以直接移动到 $p=k$。这样可以暴力枚举 $q$。

总复杂度为 $O(n \log^2 V)$。

笑点解析：我刚开始一直以为这道题是控制本质不同的二进制决策位集合个数为 $O(\log n)$，然后在 Trie 树上爆搜。但是实际上只能控制到 $O(\log^2 n)$，复杂度爆了。。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10,INF=1073741823;
int T,n,ans,a[MAXN],A[MAXN],pre[MAXN],suf[MAXN];
int vis[MAXN];
void solve(int i1,int i2) {
	ffor(i,1,n) A[i]=a[i];
	swap(A[i1],A[i2]);	
	pre[0]=suf[n+1]=INF;
	ffor(i,1,n) pre[i]=pre[i-1]&A[i];
	roff(i,n,1) suf[i]=suf[i+1]&A[i];
	ffor(k,1,n-1) ans=max(ans,pre[k]+suf[k+1]);
	return ;
}
void Solve(int i1) {
	pre[0]=INF;
	ffor(i,1,i1-1) pre[i]=pre[i-1]&a[i];
	pre[i1]=INF;
	ffor(i,i1+1,n) pre[i]=pre[i-1]&a[i];
	suf[n+1]=INF;
	roff(i,n,i1) suf[i]=suf[i+1]&a[i];
	ffor(p,i1+1,n) ans=max(ans,(a[p]&pre[i1-1])+(pre[p-1]&suf[p+1]&a[i1]));
	return ;
}
void work(void) {
	vector<int> p1,p2;	
	ffor(i,0,35) vis[i]=0;
	ffor(i,1,n) ffor(j,0,30) if(!(a[i]&(1<<j))&&!vis[j]) p1.push_back(i),vis[j]=1;
	ffor(i,0,35) vis[i]=0;	
	roff(i,n,1) ffor(j,0,30) if(!(a[i]&(1<<j))&&!vis[j]) p2.push_back(i),vis[j]=1;
	pre[0]=suf[n+1]=INF;
	ffor(i,1,n) pre[i]=pre[i-1]&a[i];
	roff(i,n,1) suf[i]=suf[i+1]&a[i];
	ffor(k,1,n-1) ans=max(ans,pre[k]+suf[k+1]);
	for(auto i1:p1) for(auto i2:p2) if(i1<i2) solve(i1,i2);
	for(auto i1:p1) if(i1<n) Solve(i1);
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) {
		cin>>n;
		ffor(i,1,n) cin>>a[i];
		ans=0,work();
		reverse(a+1,a+n+1),work();
		cout<<ans<<'\n';	
	}
	return 0;
}
```
