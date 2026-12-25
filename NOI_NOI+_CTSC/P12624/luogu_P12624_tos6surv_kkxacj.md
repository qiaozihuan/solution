~~人类大战入机！~~

#### 思路

先看交换会交换哪一个，定义 $b_i$ 表示这一位的贡献，对于 $h_i\le a_i$，$b_i = -k\times\left(a_i-h_i\right)$，否则就是 $b_i = h_i-a_i$，在没交换前就是求所有区间 $b_i$ 的和 $\ge 0$ 的个数。

显然的，$h_i \le a_i$ 是不会交换的，交换一个 $h_i-a_i$ 的，那么这一位的贡献会变成 $b_i-h_i+a_i-k\times\left(h_i-a_i\right)$，归纳一下其实就是选一个 $h_i > a_i$ 的点，将其贡献减去 $\left(k+1\right)\times\left(h_i-a_i\right)$，然后没有其它任何限制，所以肯定是 $h_i-a_i$ 越大越好。

区间计数，然后还跟最大值有关系，直接考虑上笛卡尔树分治，找到区间最大值的位置，假设是 $mid$，然后跑小的区间即可，具体的，我们可以前缀和将区间贡献转化为 $sum_r-sum_{l-1}$，然后离散化后用树状数组存 $sum_i$，一个小细节是对于解决区间 $l,r$，我们需要存 $l-1,r$ 之前的 $sum_i$，然后求 $sum_r-sum_{l-1} \ge  \left(k+1\right)\times\left(h_{mid}-a_{mid}\right)$ 根据你枚举的啥去求即可，具体实现见代码。

关于笛卡尔树分治时间复杂度证明，可以参考启发式合并，每一个点枚举一次，它所在区间大小一定会翻倍，所以是 $n\log$ 的，此题套上数据结构，复杂度 $n\log^2$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],top,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++top]=48+x%10;while(top) pc(stk[top--]);}
}
using namespace IO;
const int N = 2e5+10;
int n,k,h[N],a[N],b[N],sum[N],S[N],st[N][20],lg[N],ans,mid,o;
int c[N],T[N],cnt;
inline void add(int x,int y){ while(x <= cnt) c[x] += y,x += x&-x; }
inline int query(int x){ int ans = 0; while(x) ans += c[x],x -= x&-x; return ans; }
inline int Max(int x,int y)
{
	if(b[x] > b[y]) return x;
	return y;
}
inline int calc(int l,int r)
{
	int k = lg[r-l+1];
	return Max(st[l][k],st[r-(1<<k)+1][k]);
}
void solve(int l,int r)//解决(l,r)这段区间，仅有(l-1,r)的sum_i计入了贡献 
{
	if(l > r)
	{
		add(S[l-1],-1);//根据定义，我们需要撤销掉(l-1)处的贡献 
		return;
	}
	int mid = calc(l,r);
	//sum_r-sum_l>=(k+1)*(h_mid-a_mid)即可
	if(mid-l <= r-mid)
	{
		//枚举sum_l+(k+1)*(h_mid-a_mid) <= sum_r，二分 
		for(int i = l-1;i < mid;i++) add(S[i],-1);//mid别删 
		for(int i = l;i <= mid;i++)
		{
			o = lower_bound(T+1,T+1+cnt,sum[i-1]+(k+1)*(h[mid]-a[mid]))-T-1;
			ans += query(cnt)-query(o);
		}
		solve(mid+1,r);
		for(int i = l-1;i < mid;i++) add(S[i],1);
		solve(l,mid-1);
	}
	else
	{
		//枚举sum_l <= sum_r-(k+1)*(h_mid-a_mid)二分 
		for(int i = mid;i <= r;i++) add(S[i],-1);
		for(int i = mid;i <= r;i++)
		{
			o = lower_bound(T+1,T+1+cnt,sum[i]-(k+1)*(h[mid]-a[mid])+1)-T-1;
			ans += query(o);
		}
		solve(l,mid-1);
		for(int i = mid;i <= r;i++) add(S[i],1);
		solve(mid+1,r);
	}
}
signed main()
{
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	read(n),read(k);
	for(int i = 1;i <= n;i++) read(h[i]);
	for(int i = 1;i <= n;i++) read(a[i]);
	for(int i = 1;i <= n;i++)
	{ sum[i] = sum[i-1];
		if(h[i] <= a[i]) sum[i] -= k*(a[i]-h[i]),st[i][0] = i,b[i] = 0;
		else sum[i] += h[i]-a[i],st[i][0] = i,b[i] = h[i]-a[i];
	}
	for(int i = 1;i <= n;i++) h[i] = max(h[i],a[i]);//一个小处理，选了这里说明就是不用改变 
	for(int i = 0;i <= n;i++) T[++cnt] = sum[i]; T[++cnt] = 1e15;
	sort(T+1,T+1+cnt); cnt = unique(T+1,T+1+cnt)-T-1;
	for(int i = 0;i <= n;i++) S[i] = lower_bound(T+1,T+1+cnt,sum[i])-T,add(S[i],1);
	for(int i = 2;i <= n;i++) lg[i] = lg[i/2]+1;
	for(int i = 1;i <= lg[n];i++)
		for(int j = 1;j+(1<<i)-1 <= n;j++)
			st[j][i] = Max(st[j][i-1],st[j+(1<<(i-1))][i-1]);
	solve(1,n); 
	print(ans); flush();
	return 0;
}
```
