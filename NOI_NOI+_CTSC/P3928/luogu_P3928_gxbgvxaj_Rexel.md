**一、题意解释**：

小强有 $3$ 个数组，共有 $3$ 种**操作**：

+ 若在 $a$ 数组选数的话，则要满足 $a_i \geq $ 上一个数。
+ 若在 $b$ 数组选数的话，则要满足 $b_i \leq $ 上一个数。
+ 若在 $c$ 数组选数的话，若上一个数也是 **$c$ 数组** 中的，则要于其同号，反之 $\leq$ ,$\geq$ 都行。

**二、 DP 状态**：

设 $dp_{k,i}$ 表示在 $1 \ldots i$ 中，且选 $i$ 个数，转移方式是 $k$ 的最长波动数列。

**三、 DP 的转移**：

不难发现有 $4$ 种转移方式。
+ 在 $a$ 数组中，$dp_{1,i}=\max(dp[k,j])+1$，其中 $1 \leq k \leq 4,1  \leq j < i$ 且要满足 $val_{k,j} \leq val_{1,i}$。
+ 在 $b$ 数组中，$dp_{2,i}=\max(dp[k,j])+1$，其中 $1 \leq k \leq 4,1  \leq j < i$ 且要满足 $val_{k,j} \geq val_{1,i}$。
+ 在 $c$ 数组中，$dp_{3,i}=\max(dp[k,j])+1$，其中 $1 \leq k \leq 3,1  \leq j < i$ 且要满足 $val_{k,j} \leq val_{1,i}$。
+ 在 $c$ 数组中，$dp_{4,i}=\max(dp[k,j])+1$，其中 $1 \leq k \leq 4,k \ne 3,1 \leq j < i$ 且要满足 $val_{k,j} \geq val_{1,i}$。

**四、优化**：

按以上方法，因为时间复杂度为 $O(n^2)$，且本题 $n \leq 10^5$，所以只能收获 $60$ 分。

考虑到我们其实每一次操作都是在 $j < i, val$ 等中的条件中求最大值，所以我们理所应当的想到了线段树。

应为从左到右的顺序使得我们无须特判 $j < i$，所以我们将 $val$ 作为边界。

因为 $val \leq 10^9$ 所以我们要对其进行离散化处理。

```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int  long long
#define kg putchar(' ')
#define endl puts("")
inline int read(){
	int vis=1,ans=0;
	char x=getchar();
	while(x<'0'||x>'9'){
		if(x=='-')vis=-1;
		x=getchar();
	}
	while(x>='0'&&x<='9'){
		ans=ans*10+x-'0';
		x=getchar();
	}
	return vis*ans;
}
inline void print(int x){
	if(x<0)putchar('-'),x=-x;
	if(x>9)print(x/10);
	putchar(x%10+'0');
}
const int N=1e5+9;
int a[N],b[N],c[N];
int dp[5][N];
int n=read();
int ans=0; 
int num[3*N],size;
struct nod{
	int l,r,maxn;
}e[5][12*N];
void pushup(int k,int i){
	e[k][i].maxn=max(e[k][i<<1].maxn,e[k][i<<1|1].maxn);
}
void build(int p,int l,int r){
	for(int i=1;i<=4;i++)e[i][p].l=l,e[i][p].r=r;
	if(l==r){
		return;
	}
	int mid=(l+r)>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
	for(int i=1;i<=4;i++)pushup(i,p);
	return;
}
int qrevy(int p,int k,int l,int r){
	if(e[k][p].l>r||l>e[k][p].r)return 0;
	if(l<=e[k][p].l&&e[k][p].r<=r)return e[k][p].maxn;
	return max(qrevy(p<<1,k,l,r),qrevy(p<<1|1,k,l,r));
}
void modify(int p,int k,int x,int v){
	if(x<e[k][p].l||e[k][p].r<x)return;
	if(e[k][p].l==e[k][p].r&&e[k][p].l==x){
		e[k][p].maxn=max(e[k][p].maxn,v);
		return;
	}
	modify(p<<1,k,x,v);
	modify(p<<1|1,k,x,v);
	pushup(k,p);
}
signed main(){
	for(int i=1;i<=n;i++)num[i]=a[i]=read();
	for(int i=1;i<=n;i++)num[n+i]=b[i]=read();
	for(int i=1;i<=n;i++)num[n+n+i]=c[i]=read();
	sort(num+1,num+3*n+1);
	size=unique(num+1,num+3*n+1)-num-1;
	for(int i=1;i<=n;i++){
		a[i]=lower_bound(num+1,num+size+1,a[i])-num;
		b[i]=lower_bound(num+1,num+size+1,b[i])-num;
		c[i]=lower_bound(num+1,num+size+1,c[i])-num;
	}
	build(1,1,size);
	for(int i=1;i<=n;i++){
		int cnt=0;
		for(int k=1;k<=4;k++){
			cnt=max(cnt,qrevy(1,k,1,a[i]));
		}
		dp[1][i]=cnt+1,cnt=0;
		for(int k=1;k<=4;k++){
			cnt=max(cnt,qrevy(1,k,b[i],size));
		}
		dp[2][i]=cnt+1,cnt=0;
		for(int k=1;k<=3;k++){
			cnt=max(cnt,qrevy(1,k,1,c[i]));
		}
		dp[3][i]=cnt+1,cnt=0;
		for(int k=1;k<=4;k*=2){
			cnt=max(cnt,qrevy(1,k,c[i],size));
		}
		dp[4][i]=cnt+1,cnt=0;
		modify(1,1,a[i],dp[1][i]);
		modify(1,2,b[i],dp[2][i]);
		modify(1,3,c[i],dp[3][i]);
		modify(1,4,c[i],dp[4][i]);
	}
	for(int k=1;k<=4;k++){
		ans=max(ans,dp[k][n]);
	}
	print(ans);
	return 0;
}
```
