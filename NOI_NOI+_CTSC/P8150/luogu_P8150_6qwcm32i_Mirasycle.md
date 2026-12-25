可以发现由于交互库只能返回 $\sum a_i-\min a_i$ 的结果，最小值被减去了。所以对于区间 $[l,r]$ 其**最小值是一个隐藏信息**，不管再怎么用区间内的数去组合询问，都无法得到最小值。

将上述思想扩展至全局，全局最小值更是不可能由操作一得到。所以我们的有一次询问操作二的机会肯定是留给全局最小值的。同时可以发现，一旦我们得到了全局最小值就一定可以在 $n-1$ 次操作一之后还原整个数组。

所以现在的任务就是用 $301$ 次操作一和 $1$ 次操作二确定序列最小值的位置。

试了很久之后，想起来 [P9721 [EC Final 2022] Inversion](https://www.luogu.com.cn/problem/P9721)，那一题中是通过 $(l,r),(l,r+1),(l-1,r),(l-1,r+1)$ 四个区间的返回值异或在一起得到两个端点的大小关系，这启发我们不一定是要独立地分析每个询问的返回值，可以考虑将询问的返回值通过运算组合在一起。可以**通过类似差分/减法运算使得某个信息暴露出来**。

于是我们考虑试一下 $query(l-1,r)-query(l,r+1)$，看看能否得到 $a_{l-1}$ 和 $a_{r+1}$ 的大小关系。

设 $(l-1,r)$ 和 $(l,r+1)$ 的最小值分别为 $p,q$。如果两者返回值相等，根据元素互不相等，可以得到 $a_{l-1}=p$，$a_{r+1}=q$。如果前者返回值大，可以得出 $p=q$，$a_{l-1}>a_{r+1}$。

我们可以惊奇地发现我们基本得到了 $a_{l-1}$ 和 $a_{r+1}$ 的大小关系，虽然在有的情况不能准确得出。同时可以得到一个更有用的情况，也就是**最小值的分布位置**。第一种情况可以得到最小值在两个端点，第二种情况可以得到最小值在 $[l,r]$。这启发我们不断缩小可能区间来得到最后的最小值位置。

所以我们可以 $\operatorname{solve(l,r)}$ 来找到 $[l,r]$ 的最小值，我们把序列平均分为三段，$[l,s],[s+1,t],[t+1,r]$。然后比较 

$$L=\operatorname{query(l,t)}-\operatorname{query(l,s)}$$
$$R=\operatorname{query(s+1,r)}-\operatorname{query(s+1,t)}$$
列式子分析一下，记录中间区间的和为 $sum$，三个区间的最小值分别为 $m_1,m_2,m_3$。

- $m_1$ 为区间最小值，那么 $L=s$，$R=s+m_3-\min(m_2,m_3)$，故此时 $L\le R$。

- $m_2$ 为区间最小值，那么 $L=s-m_2+m_1$，$R=s-m_2+m_3$，故此时 $L\neq R$。

- $m_3$ 为区间最小值，同理分析可得 $L\ge R$。

我们每次根据 $L,R$ 的大小关系可以舍弃一个区间。当 $L=R$ 的时候，我们舍弃中间区间。当 $L<R$ 的时候我们舍去最右边区间。当 $L>R$ 的时候，我们舍弃最左边区间。
 

因为存在舍弃中间区间的可能，这样子可能会造成序列不连续，但是经过讨论可以发现，中间区间如果在上一步被舍弃，代表最小值不在其中，那么后面的询问带上这个区间也不会造成影响。

如果区间长度等于 $2$，可以用一次操作一和一次操作二来解决。

需要的操作 $1$ 次数大概是 $4\log_{\frac{3}{2}}10^6=136$ 次，符合题目要求。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e6+10;
typedef long long ll;
uint64_t query(int l, int r);
uint32_t get(int x);
int a[maxn],b[maxn];
vector<uint32_t > ans;
int solve(int cnt){
	if(cnt==1){ ans[a[1]-1]=get(a[1]); return a[1]; }
	if(cnt==2){
		int l=a[1],r=a[2];
		ans[l-1]=get(l),ans[r-1]=get(r);
		return ans[l-1]<ans[r-1]?l:r;
	}
	//[l,s] [s+1,t] [t+1,r]
	int s=cnt/3,t=2*cnt/3;
	ll p=query(a[1],a[t])-query(a[1],a[s]),q=query(a[s]+1,a[cnt])-query(a[t]+1,a[cnt]);
	if(p==q){
		int tot=0;
		for(int i=1;i<=s;i++) b[++tot]=a[i];
		for(int i=t+1;i<=cnt;i++) b[++tot]=a[i];
		for(int i=1;i<=tot;i++) a[i]=b[i];
		return solve(tot);
	}else if(p<q) return solve(t);
	else{
		for(int i=s+1;i<=cnt;i++) a[i-s]=a[i];
		return solve(cnt-s);
	}
}
vector<uint32_t > recover(int n){
	for(int i=1;i<=n;i++) a[i]=i; ans.resize(n);
	int p=solve(n); ll s1=0,s2;
	for(int i=p-1;i>=1;i--){
		s2=query(i,p);
		ans[i-1]=s2-s1; s1=s2;
	} s1=0;
	for(int i=p+1;i<=n;i++){
		s2=query(p,i);
		ans[i-1]=s2-s1; s1=s2;
	}
	return ans;
}
```
