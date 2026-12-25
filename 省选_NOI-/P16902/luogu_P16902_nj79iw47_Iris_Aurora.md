> 给定数组 $B_1\sim B_n$，
>
> 你要构造数组 $A_1\sim A_n$。满足 $B_i$ 为满足以下条件的 $(l,r)$ 数量：$l\le i\le r\land A_i=\min_{j=l}^r A_j$。
>
> 要求 $A_i\in [1,n]$。
>
> $1\le n\le 5\times 10^6$。

假设 $A$ 数组已经确定，那么定义 $L_i=\max(\{j<i|A_j<A_i\}\cup\{0\})+1,R_i=\min(\{j>i|A_j<A_i\}\cup\{n+1\})-1$。

那么有 $B_i=(i-L_i+1)(R_i-i+1)$，那么可以先构造 $L_i,R_i$。

我们发现对于 $i\not=j$，$[L_i,R_i]$ 和 $[L_j,R_j]$ 只有包含（允许相等）和不交两种关系。

假设处理到位置 $i$，有 $L_i=p$，那么 $R_i-i+1=\frac{B_i}{i-p+1}\Rightarrow R_i=i+\frac{B_i}{i-p+1}-1$，所以我们只需要确定 $p$。

考虑单调栈维护，栈中维护 $(p,q)$ 表示可以尝试令 $L_i=p$，最大可行的 $R_i=q$。

设当前处理的区间为 $[l,r]$，我们处理 $L_l,R_l$，若 $B_{l}>(l-p+1)(q-l+1)$，那么这个 $p$ 一定不可行，也就是 $A_{p-1}\ge A_l$，将其弹出。

然后找到未被弹出的一组 $(p,q)$，因为保证有解，所以 $p$ 一定等于某组合法答案中的 $L_l$，$R_l$ 一定是整数，令 $L_l=p,R_l=l+\frac{B_l}{l-p+1}-1$，显然此时 $R_l\le q$。

然后把 $(l+1,R_l)$ 压入栈中，递归处理 $[l+1,R_l]$，回溯后把所有在子区间 $[l+1,R_l]$ 内压入栈的 $(p,q)$ 以及 $(l+1,R_l)$ 弹出。

然后再处理和 $[L_l,R_l]$ 不交的区间，递归处理 $[R_l+1,r]$。

最后令 $A_i=n+1-(R_i-L_i+1)$，显然是正确的因为不交的区间之间不会互相影响，而包含的区间长度小的 $A_i$ 更大，不会影响区间长度大的 $A_i$ 成为区间最小值。

时间复杂度 $\mathcal{O}(n)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 5e6 + 10;

int n,top=0;
int A[MAXN],L[MAXN],R[MAXN];
ll B[MAXN];
PII st[MAXN];

void Solve(int l,int r){
	if(l>r) return ;
	while(top&&B[l]>1ll*(l-st[top].first+1)*(st[top].second-l+1)) top--;
	L[l]=st[top].first,R[l]=l+(B[l]/(l-st[top].first+1))-1,A[l]=(n+1-(R[l]-L[l]+1));
	st[++top]={l+1,R[l]};
	Solve(l+1,R[l]);
	while(st[top].first>l) top--;
	Solve(R[l]+1,r);
}

int main(){
	freopen("array.in","r",stdin);
	freopen("array.out","w",stdout);
	scanf("%d",&n);
	FL(i,1,n) scanf("%lld",&B[i]);
	st[++top]={1,n};
	Solve(1,n);
	FL(i,1,n) printf("%d ",A[i]);
	puts("");
}
```
