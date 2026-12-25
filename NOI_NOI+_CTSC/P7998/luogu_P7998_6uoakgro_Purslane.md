# Solution

首先我们要理解这一类交互模型，也就是**交互库自适应**。也就是说，你要的答案会**根据你的询问而改变**，从而卡掉一些复杂度不能保证的做法。说白了，交互库是一个丧心病狂的 Hacker。它会**引导你的交互代码进行最多次的操作**。

对于本题，很容易发现，如果 $n$ 越大，我们的代价和就会越大。

假设当前你已经确定了 $q$ 所在的范围是 $[1,n]$，你询问了 $(l,r)$。交互库会想办法让你的询问区间缩短最小。如何实现？很显然，交互库可以返回“这个数比 $l$ 大”或者“这个数比 $r$ 小”。这样可以让你的下一个区间的长度为 $\max\{r-1,n-l\}$。

因此，我们可以得到一个 DP，记录 $dp_n$ 为长度为 $n$ 的区间，保证能确定唯一值的代价的最小值。得到：

$$dp_n = \min_{1 \le l \le r \le n}\{\frac{1}{r-l+1} + dp_{\max\{r-1,n-l\}}\}$$

这个是不好处理的。考虑如果 $\max\{r-1,n-l \} \le m$，得到 $r \le m+1$，$l \ge n-m$。因此 $r-l+1 \le 2m-n+2$，而且必须有 $r=m+1$，$l=n-m$。因此，得到：

$$dp_n = \min_{\lceil \frac{n-1}{2} \rceil \le m \le n-1} \{ \frac{1}{2m-n+2} + dp_m\}$$

其中 $dp_1=0$。

很容易发现，由于 $f(x) = \dfrac{1}{2x-n+2}$ 在 $x>0$ 时二阶导大于零，所以该 DP 具有决策单调性。可以使用二分栈在 $O(n \log n)$ 复杂度内完成，顺带记录一下最优转移。

然后根据最优转移模拟即可。跑~的~飞~快~。

打表？不可能的！

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,ori[MAXN];
long double dp[MAXN];
struct Node {int l,r,ori;};
int tot; Node st[MAXN];
long double f(int x,int v) {return dp[x]+1.0/(2*x+2-v);}
int bfind(int l,int r,int x,int y) {
	int ans=r+1;
	while(l<=r) {
		int mid=l+r>>1;
		if(f(x,mid)>f(y,mid)) ans=mid,r=mid-1;
		else l=mid+1;
	}
	return ans;
}
int find_bl(int l,int r,int v) {
	int ans=-1;
	while(l<=r) {
		int mid=l+r>>1;
		if(st[mid].l<=v) ans=mid,l=mid+1;
		else r=mid-1;
	}
	return ans;
}
int solve(int l,int r) {
	if(l==r) return l;
	int R=l+ori[r-l+1],L=r-ori[r-l+1];
	cout<<"? "<<L<<' '<<R<<endl; cout.flush();
	int u,v; cin>>u>>v;
	if(v==0) return solve(u+1,r);
	if(v==1) return u;
	if(v==2) return solve(l,u-1);
}
int main() {
	cin>>n;
	st[++tot]={min(n,2),min(n,3),1};
	ffor(i,2,n) {
		int pos=find_bl(1,tot,i);
		dp[i]=f(st[pos].ori,i),ori[i]=st[pos].ori;
		int R=min(n,2*i+1);
		while(tot) {
			int r=st[tot].r,l=max(i+1,st[tot].l);
			int lst=bfind(l,r,st[tot].ori,i);
			if(lst>st[tot].r) {
				if(lst<=R) st[++tot]={lst,R,i};	
				break ;
			}
			else if(lst!=st[tot].l) {
				st[tot].r=lst-1;
				st[++tot].l=lst,st[tot].r=R,st[tot].ori=i;
			}
			else tot--;
		}
	}
	int ans=solve(1,n);
	cout<<"! "<<ans<<endl; cout.flush();
	return 0;
}
```
