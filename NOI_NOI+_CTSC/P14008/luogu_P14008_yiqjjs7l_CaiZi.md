首先，读完题我们可以想到一个复杂度为 $O(nV)$ 的 DP，可以用动态开点线段树优化，然后你会发现这个做法 SPFA 了，没法继续优化。

所以我们需要一点注意力，设有若干个极长连续段，第 $i$ 个长度为 $x_i$，则：
$$E(\sum x_i^2)=2E(\sum \frac{x_i(x_i+1)}{2})-E(\sum x_i)$$
前面的东西为连续段个数，后面的东西为极长连续段长度和，即 $n$。

因此，答案为：
$$\sum_{i=1}^n\sum_{j=i}^n\max\{\min_{k=i}^jr_k-\max_{k=i}^jl_k+1,0\}\prod_{k=i}^j\frac{1}{r_k-l_k+1}$$
先记 $a_i=\prod_{k=1}^i(r_i-l_i+1)$，则转化为：
$$\sum_{i=1}^na_{i-1}\times\sum_{j=i}^n\max\{0,\min_{k=i}^jr_k-\max_{k=i}^jl_k+1\}\times\frac{1}{a_j}$$
先考虑 $0$ 没有对 $\min_{k=i}^jr_k-\max_{k=i}^jl_k+1$取 $\max$ 时的答案。这显然是单调栈板子，我们从右往左扫 $i$，过程中维护关于 $r_k$ 单调递减、关于 $l_k$ 单调递增的两个栈即可。栈中的每个位置都管辖其右边一段区间内的贡献，可以不重不漏的算贡献。弹栈时去除该位置管辖区间的贡献，入栈时加入位置 $i$ 管辖区间的贡献即可。需要处理 $\sum_{k=i}^n\frac{1}{a_k}$。

接下来考虑正解。当 $i$ 固定时，$\min_{k=i}^jr_k-\max_{k=i}^jl_k+1$ 是单调不递增的，因此能被 $0$ 取 $\max$ 的 $j$ 一定是一段以 $n$ 为右端点的区间。当 $j$ 固定时，$\min_{k=i}^jr_k-\max_{k=i}^jl_k+1$ 是单调不递减的，因此当 $i\gets i-1$ 后，这段区间的左端点一定左移或不变。

所以把单调栈换成单调队列，同样按照上面的方法，将队头当作栈顶，维护单调栈。然后当队尾不合法时不断弹出，同样去除这些位置管辖区间的贡献。动态维护这段区间的左端点 $u$ 即可，$u$ 的初值为 $n+1$。

时间复杂度 $O(n)$。

代码：
```cpp
#include<iostream>
#define int long long
#define mod 998244353
using namespace std;
inline int pw(int i,int j,int k=1){
	while(j){
		if(j&1){
			k=k*i%mod;
		}
		i=i*i%mod;
		j>>=1;
	}
	return k;
}
int n,l[2000002],r[2000002],a[2000002],b[2000002],t,s,q1[2000002],q2[2000002],x1=1,y1,x2=1,y2,u;
signed main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n;
	a[0]=1;
	for(int i=1;i<=n;i++){
		cin>>l[i]>>r[i];
		a[i]=a[i-1]*(r[i]-l[i]+1+mod)%mod;
	}
	b[n]=pw(a[n],mod-2);
	for(int i=n-1;i>=0;i--){
		b[i]=b[i+1]*(r[i+1]-l[i+1]+1+mod)%mod;
	}
	for(int i=n-1;i>=0;i--){
		b[i]=(b[i+1]+b[i])%mod;
	}
	u=n+1;
	for(int i=n;i>=1;i--){
		q1[x1-1]=q2[x2-1]=u;
		t=(t+b[i]-b[i+1]+mod)%mod;
		while(x1<=y1&&r[q1[y1]]>=r[i]){
			t=(t-r[q1[y1]]*(b[q1[y1]]-b[q1[y1-1]]+mod)%mod+mod)%mod;
			y1--;
		}
		t=(t+r[i]*(b[i]-b[q1[y1]]+mod)%mod+mod)%mod;
		y1++;
		q1[y1]=i;
		while(x2<=y2&&l[q2[y2]]<=l[i]){
			t=(t+l[q2[y2]]*(b[q2[y2]]-b[q2[y2-1]]+mod)%mod+mod)%mod;
			y2--;
		}
		t=(t-l[i]*(b[i]-b[q2[y2]]+mod)%mod+mod)%mod;
		y2++;
		q2[y2]=i;
		while(x1<=y1&&x2<=y2&&r[q1[x1]]-l[q2[x2]]+1<=0){
			t=(t-(r[q1[x1]]-l[q2[x2]]+1+mod)*(b[max(q1[x1],q2[x2])]-b[u]+mod)%mod+mod)%mod;
			if(q1[x1]<q2[x2]){
				u=q2[x2];
				x2++;
			}
			else{
				u=q1[x1];
				x1++;
			}
		}
		s=(s+t*a[i-1])%mod;
	}
	cout<<(2*s-n+mod)%mod;
	return 0;
}
```
