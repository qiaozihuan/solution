## 简化题目

给定序列 $A_0$，有 $q$ 次询问，每次给出两个端点 $l,r$，对 $a_l \dots a_r$ 进行 $k$ 轮冒泡排序，设排完序后的这个子段为 $A_k$，然后再给两个 $x,y$，求 $\sum\limits_{i=x}^ya^k_i$。

## 思路
### step0
将 $\sum\limits_{i=x}^ya^k_i$ 转换为 $\sum\limits_{i=l}^ya^k_i - \sum\limits_{i=l}^{x-1}a^k_i$（前缀和相减的形式）。

### step1

先考虑一个 $A$ 对其整体进行处理的情况（$l=1,r=n$），进而扩展出对 $a_l \dots a_r$ 进行冒泡排序的情况。

假设初始的序列为 $A_0=[a_1^0\dots a_n^0]$，对其进行 $k$ 次冒泡排序后为 $A_k=[a_1^k\dots a_n^k]$。  
要求的是 $\sum\limits_{i=1}^ya^k_i - \sum\limits_{i=1}^{x-1}a^k_i$，即把 $\sum\limits_{i=1}^{p}a^k_i(p \in [1,n])$ 求出来，就做完了。  
我们不想直接求出来 $A_k$，那么考虑 $\sum\limits_{i=1}^{p}a^k_i$ 如何在 $A_0$ 上找出来。

下面考虑一个结论：**$A_k$ 的区间 $[1,p]$ 的 $p$ 个数即为 $A_0$ 的区间 $[1,\min(p+k,n)]$ 中的前 $p$ 小数。**
::::info[**证明**]
有一个小结论：
> **$A_k$ 的区间 $[1,p]$ 的 $p$ 个数来源为 $A_0$ 的区间 $[1,\min(p+k,n)]$ 中的数。**

感觉很显然，$k$ 轮冒泡最多使一个数左移 $k$ 次，极端情况下，位置为 $p+k$ 的数 $k$ 轮后会来到位置 $p$。  
然后 $A_0$ 的区间 $[p+k+1,n]$ 的数就与 $A_k$ 的区间 $[1,p]$ 的数无关。

考虑**数学归纳**。

先证明 $k=1$ 时的情况。

可以钦定将 $A_0$ 复制到 $A_1$，再从 $A_1$ 上排序。

当排序时下标 $i=p-1$ 时，此时 $a^1_p$ 是 $A_1$ 的区间 $[1,p]$ 中最大的。  
然后 $a^1_p$ 和 $a^1_{p+1}$ 比较。
如果交换，那么较小数会换到 $[1,p]$ 中；如果不交换，那么较小数会保留在 $[1,p]$ 中。  
接下来的交换不会影响 $[1,p]$，故不考虑。

所以，**$A_1$ 的区间 $[1,p]$ 的 $p$ 个数来源为 $A_0$ 的区间 $[1,\min(p+1,n)]$ 中的前 $p$ 小数**。

加下来钦定 $k=k$ 时成立 ~（有点怪？）~，证明 $k=k+1$ 时成立。

已知条件：
1. $A_k$ 的区间 $[1,p]$ 的 $p$ 个数来源为 $A_0$ 的区间 $[1,\min(p+k,n)]$ 中的前 $p$ 小数。
2. $A_{k+1}$ 的区间 $[1,p]$ 的 $p$ 个数来源为 $A_k$ 的区间 $[1,\min(p+1,n)]$ 中的前 $p$ 小数。(就是将 $A_k$ 当成初始序列 $A_0$，$A_{k+1}$ 当成 $A_1$，易证。)

求：  

$A_{k+1}$ 的区间 $[1,p]$ 的 $p$ 个数来源为 $A_0$ 的区间 $[1,\min(p+k+1,n)]$ 中的前 $p$ 小数。

由已知条件①，将 $p$ 带换成 $p+1$ 得:

$A_k$ 的区间 $[1,p+1]$ 的 **$p+1$ 个数**来源为 $A_0$ 的**区间 $[1,\min(p+k+1,n)]$** 中的**前 $p+1$ 小数**。  
那么 $A_k$ 的区间 $[1,p+1]$ 的 **前 $p$ 小数**来源为 $A_0$ 的**区间 $[1,\min(p+k+1,n)]$** 中的**前 $p$ 小数**。（$*$）

将（$*$）带入已知条件②，得证。

::::

有了这个结论，便可以求出 $\sum\limits_{i=1}^{p}a^k_i$ 了。

### step2

转化后，题目就变成了处理区间前 $p$ 小数，即可以使用**主席树**做维护。

输入时建树，时间 $O(n \log N)$（$N$ 为值域）。  
将每次询问转换成前缀和相减的形式，做两次区间前 $p$ 小的和的查询，单次询问 $O(\log N)$。

总时间 $O((n+q) \log N)$。

## 代码
```cpp
#include<cstdio>
#include<iostream>
#include<algorithm>
#define ll long long
#define re register
#define endl '\n'
using namespace std ;
template<class T>inline void read(T &x){x=0;T f=1;char c=getchar();while(c<'0'||c>'9'){if (c=='-'){f=-1;}c=getchar();}while(c>='0'&&c<='9'){x=(x<<1)+(x<<3)+(c^48);c=getchar();}x*=f;}
template<class T>inline void nout(T x){if(x<0){x=-x;putchar('-');}if(x>9){nout(x/10);}putchar(x%10+'0');}
template<class T>inline void write(T x,char c){nout(x),putchar(c);}
const int N = 1e6 + 2,INF = 1e9 + 1 ;
int n,q,a[N] ;
int l,r,L,R,k ;
struct PVST {
	int idx,rt[N] ;
	struct pvst {
		int l,r,num ;
		ll sum ;
		pvst() {l = r = num = sum = 0 ;}
	}t[N * 30] ;
	#define ls(x) t[(x)].l
	#define rs(x) t[(x)].r
	#define mid ((l + r) >> 1)
	inline void update (int last,int &u,int l,int r,int x) {
		t[u = ++idx] = t[last],++t[u].num,t[u].sum += x ;
		if (l == r) return ;
		if (x <= mid) update(ls(last),ls(u),l,mid,x) ;
		else update(rs(last),rs(u),mid + 1,r,x) ;
	}
	inline ll query (int last,int u,int l,int r,int x) {
		if (l == r) return (ll)x * l ;
		int lnum = t[ls(u)].num - t[ls(last)].num ;
		ll lsum = t[ls(u)].sum - t[ls(last)].sum ;
		if (x <= lnum) return query(ls(last),ls(u),l,mid,x) ;
		else return query(rs(last),rs(u),mid + 1,r,x - lnum) + lsum ;
	}
	inline ll ask (int L,int R,int k,int p) {
		return query(rt[L - 1],rt[min(R,L + p + k - 1)],1,INF,p) ;
	}
};
PVST T ;
ll ans ;
int main () {
	//freopen("Apricot Seeds.in","r",stdin) ;
	//freopen("Apricot Seeds.out","w",stdout) ;
	read(n),read(q) ;
	for (re int i = 1 ; i <= n ; ++i) read(a[i]),T.update(T.rt[i - 1],T.rt[i],1,INF,a[i]) ;
	while (q--) {
		read(L),read(R),read(k),read(l),read(r) ;
		ans = T.ask(L,R,k,r) - T.ask(L,R,k,l - 1) ;
		write(ans,endl) ;
	}
	return 0 ;
}
```
