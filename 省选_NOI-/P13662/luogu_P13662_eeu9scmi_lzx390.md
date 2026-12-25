本篇主要讲官解省略的具体计算 $\operatorname{mex}$ 以及合法排列数的部分。

先看 $a$ 与 $b$ 说了什么。对于 $b$ 有如果 $b_i  \ne  b_{i+1}$ 时，则 $q$ 中的 $b_i$ 的位置确定为 $i$，且 $\forall x \in [b_i+1,b_{i+1}-1]$，有 $q$ 中 $x$ 的位置在 $[1,i-1]$ 中。$a$ 同理。
     
因为 $p$ 是排列，则没有出现在区间 $[l,r]$ 中的最小数即 $\operatorname{mex}_{l,r} \in [1,l-1]\cup[r+1,n]$ 中出现且是这两个区间的最小值。又由 $a$ 和 $b$ 定义为前/后缀最小值知道要求的 $\operatorname{mex}$ 就是 $\min(a_{l-1},b_{r+1})$，那么答案只跟 $a$，$b$ 有关，意思就是每种排列的 $\operatorname{mex}$ 之和都一样。
   
   
   
考虑如何计算所有区间 $\operatorname{mex}$ 之和。显然如果有 $[i,j]\subset[l,r]$，则 $\operatorname{mex}_{i,j}\leq \operatorname{mex}_{l,r}$。如果现在我们已知 $a_i=1 , a_{i+1}=0 , a_{i+2}=2$，且只考虑了 $0,1,2$ 要新加入 $a_{i+3}=3$，那么加入 $3$ 会使所有包含 $[i,i+3]$ 的区间的 $\operatorname{mex}$ 变成 $4$，贡献就是 $i \times (n-(i+3)+1)$。

那么算 $\operatorname{mex}$ 的思路就清晰了。我们只考虑 $q$ 中位置已经确定的点 $x$ 维护 $l$，$r$ 分别表示已经出现过的最左和最右位置。$\forall i \in [0,n-1]$，我们都 $ans+l\times(n-r+1)$。

有一个小小的证明要补充一下，就是位置不确定的 $x$ 一定不会使 $l$ 和 $r$ 改变，同时 $x$ 的位置一定是 $[l,r]$ 中任选一个。上文提到 $\forall x \in [b_i+1,b_{i+1}-1]$，有 $q$ 中 $x$ 的位置在 $[1,i]$ 中，再加上 $a$ 的限制 $x$ 的位置在 $[j,n]$ 中，且   $\max(a_i,b_j)$ 一定是在 $x$ 出现前最后一个出现的位置已知的数，意思就是 $x$ 可能的位置区间就是比他小的数组成的区间 $[i,j]$。  

那么统计合法排列方案数也很清晰了，每出现一个 $x$ 的位置不固定时，就给方案数 $sum\times(r-l+1-i)$  （已经放了的数不算），最后的答案就是 $ans\times sum$。
- - -
**code**
``` cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e6+5;
const ll md=998244353;
ll ans;
int l[N],r[N],T,a[N],b[N],n,p[N],cnt;
int main(){
	scanf("%lld",&T);
	while(T--){
		int cnt=0;
		scanf("%d",&n);a[0]=b[0]=a[n+1]=b[n+1]=1e8;
		for(int i=1;i<=n;i++) {scanf("%d",&a[i]);l[i-1]=1;r[i-1]=n;}
		for(int i=1;i<=n;i++) scanf("%d",&b[i]);
		for(int i=n-1;i>=0;i--)
			if(a[i]!=a[i+1]){
				l[a[i+1]]=r[a[i+1]]=i+1;
				if(i) for(int j=a[i+1]+1;j<a[i];j++) l[j]=i+1;
			}
		for(int i=2;i<=n+1;i++)
			if(b[i]!=b[i-1]){
				l[b[i-1]]=r[b[i-1]]=i-1;
				if(i<=n) for(int j=b[i-1]+1;j<b[i];j++) if(r[j]==n) r[j]=i-1;
			}
		int lmin=n+1,rmax=0;ll sum=1;
		for(int i=0;i<n;i++){
			if(l[i]==r[i]){
				lmin=min(lmin,l[i]),rmax=max(rmax,r[i]);
				p[++cnt]=l[i];
			}
			else sum=sum*(1ll*(rmax-lmin+1-i))%md;
			ans=(ans+1ll*(1ll*lmin*(n-rmax+1)%md))%md;
		}
		printf("%lld\n",ans*sum%md);ans=cnt=0;
		for(int i=0;i<n;i++) l[i]=r[i]=0;
	}
	return 0;
}
```
完结撒花awa
