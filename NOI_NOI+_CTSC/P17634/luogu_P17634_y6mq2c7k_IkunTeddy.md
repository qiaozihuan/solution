考虑列出暴力方程，设 $w(j,i)=\max\limits_{k=j}^{i}a_k-\min\limits_{k=j}^{i}a_k$。那么有 $f_{i}=\min\limits_{j=0}^{i-k}\max(f_{j},w(j+1,i))$。

首先显然有 $w(j-1,i)\ge w(j,i)$，所以对于两个转移点 $j_1<j_2$ 满足 $f_{j_1}\ge f_{j_2}$，则一定有 $\max(f_{j_1},w(j_1+1,i))\ge \max(f_{j_2},w(j_2+1,i))$，所以 $j_1$ 一定不优的。所以可能的转移点就是一段前缀的后缀最小值，可以用单调栈维护。

现在的 $f$ 是一个递增函数，$w$ 是一个递减函数，所以只有这两个函数交点前后两个转移点是有用的，所以我们直接二分出最后一个位置 $j$ 满足 $f_j\le w(j+1,i)$，和第一个位置 $j$ 满足 $f_j>w(j+1,i)$。

区间最值查询直接用 ST 表即可。

时间复杂度 $O(n\log n)$。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
//
const int maxn=1e6+10;
const int INF=0x3f3f3f3f;
int n,k;
int a[maxn],f[maxn];
int stk[maxn],top;
int Log[maxn];
int stmn[20][maxn],stmx[20][maxn];
inline int askmin(int l,int r){
	int k=Log[r-l+1];
	return min(stmn[k][r],stmn[k][l+(1<<k)-1]);
}
inline int askmax(int l,int r){
	int k=Log[r-l+1];
	return max(stmx[k][r],stmx[k][l+(1<<k)-1]);
}
int main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=2;i<=n;i++)Log[i]=Log[i>>1]+1;
	for(int i=1;i<=n;i++){
		if(i>k)a[i]^=f[i-1];
		stmn[0][i]=stmx[0][i]=a[i];
		for(int k=1;(1<<k)<=i;k++)stmn[k][i]=min(stmn[k-1][i],stmn[k-1][i-(1<<k-1)]),stmx[k][i]=max(stmx[k-1][i],stmx[k-1][i-(1<<k-1)]);
		f[i]=INF;
		if(i-k<0){continue ;}
		while(top&&f[i-k]<=f[stk[top]])top--;
		stk[++top]=i-k;
		int l=1,r=top,ans=0;
		while(l<=r){
			int mid=(l+r)>>1;
			if(f[stk[mid]]<=askmax(stk[mid]+1,i)-askmin(stk[mid]+1,i))ans=mid,l=mid+1;
			else r=mid-1;
		}
		if(ans)f[i]=min(f[i],askmax(stk[ans]+1,i)-askmin(stk[ans]+1,i));
		if(ans!=top)f[i]=min(f[i],f[stk[ans+1]]);
	}
	for(int i=1;i<k;i++)f[i]=0;
	for(int i=1;i<=n;i++)cout<<f[i]<<'\n';
	
	return 0;
}
```
