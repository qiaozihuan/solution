首先，看到环，我们第一时间想到拆环成链，看到数据范围中的 $n\le1000$ 就知道这就是为了预留出拆环成链的时间。

那现在的问题就转换成了如何快速求出一个序列的最小值。

这一眼动态规划。

我们定义状态 $dp_{ij,}$ 表示前 $i$ 个谷仓开 $j$ 个门，并且第 $i$ 个谷仓必须开门的最小花费，那么状态转移方程十分容易写出。
$$
dp_{i,k}=\min(dp_{j,k-1}+\sum_{p=j+1}^{i-1}[r_p\times (p-j)])
$$
但是这样的转移显然是 $O(n)$ 的，总时间复杂度为 $O(n^3k)$ 这显然是无法接受的，所以我们考虑优化。

我们把方程拆开。
$$
dp_{i,k}=\min(dp_{j,k-1}-j\times\sum_{p=j+1}^{i-1}r_p+\sum_{p=j+1}^{i-1}p\times r_p)
$$
然后令 $pre_{1,i}=\sum_{p=1}^i r_i\times i$，$pre_{2,i}=\sum_{p=1}^i r_i$，那么式子就写为：
$$
dp_{i,k}=\min(dp_{j,k-1}-(j\times pre_{2,i-1}-j\times pre_{2,j})+pre_{1,i-1}-pre_{1,j})
$$
我们把 $\min$ 符号去掉，然后整理一下式子。
$$
dp_{j,k-1}-pre_{1,j}+j\times pre_{2,j}=dp_{i,k}-pre_{1,i-1}+j\times pre_{2,i-1}
$$
这很显然已经满足斜率优化的模式了，所以我们维护一个下凸包，每个决策点设为 $(j,dp_{j,k-1}-pre_{1,j}+j\times pre_{2,j})$，每次转移求斜率为 $pre_{2,i-1}$ 的切线即可，时间复杂度为 $O(n^2k)$。

```c++
#include<bits/stdc++.h>
#define int long long
#define Nxt puts("")
#define Spa putchar(32)
#define Pline puts("------------------------------")
namespace FastIO{
	inline int read(int &a){
		char c=getchar();
		int f=1;
		a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		return a=a*f;
	}
	inline int read(){
		char c=getchar();
		int f=1,a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		return a*f;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		std::stack<int>st;
		do{
		   st.push(x%10);
		   x/=10;
		}while(x);
		while(!st.empty())putchar(st.top()+'0'),st.pop();
		return ;
	}
	inline void tomax(int &a,int b){
		if(a<b)a=b;
		return ;
	}
	inline void tomin(int &a,int b){
		if(a>b)a=b;
		return ;
	}
}
using namespace FastIO;
using namespace std;
const int N=1005,inf=1e18;
int n,k,tail,head,ans=inf;
int r[N],dp[15][N],pre1[N],pre2[N],x[N],y[N],q[N];
bool check(int s,int mid,int t){
	return (y[mid]-y[s])*(x[t]-x[mid])>=(y[t]-y[mid])*(x[mid]-x[s]);
}
int cal(int i,int j){
	return y[j]-pre2[i-1]*x[j]+pre1[i-1];
}
void DP(bool opt=0){
	memset(dp,0x3f,sizeof(dp));
	dp[1][1]=0;
	for(int t=2;t<=k+1;t++){
		tail=0,head=1;
		for(int i=t;i<=n+1;i++){
			x[i-1]=i-1,y[i-1]=dp[t-1][i-1]-pre1[i-1]+(i-1)*pre2[i-1];
			while(head<tail&&check(q[tail-1],q[tail],i-1))tail--;
			q[++tail]=i-1;
			while(head<tail&&cal(i,q[head])>cal(i,q[head+1]))head++;
			dp[t][i]=cal(i,q[head]);
		}
	}
	tomin(ans,dp[k+1][n+1]);
}
void move(){
	for(int i=n;i>=1;i--)swap(r[i+1],r[i]);
	r[1]=r[n+1];
	for(int i=1;i<=n;i++){
		pre1[i]=pre1[i-1]+r[i]*i;
		pre2[i]=pre2[i-1]+r[i];
	}
}
signed main(){
	read(n),read(k);
	for(int i=1;i<=n;i++)read(r[i]);
	for(int i=1;i<=n;i++){
		move();
		DP();
	}
	write(ans);
}
```
