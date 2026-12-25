## 分析
贡献前算，$f_i$ 为 $i$ 为当前段结尾时 $[1,i]$ 的最小代价。

有：

$$f_i=\min f_j+(n-j)\times \max_{k=i+1}^{j} a_k$$

发现每一段的最大值单调递增，只有前缀最大值有意义。

:::info[证明]

若有两端最大值是 $M_1,M_2$ 且 $M_1>M_2$，则不合并所需时间 $M_1(cnt1+cnt2)+M_2cnt2$，合并这两段所需时间 $(cnt1+cnt2)M_1$。

因此此时合并更优，得证。

:::

设前缀最大值位置和值分别是 $v_1,v_2,\dots,v_k$ 与 $p_1,p_2,\dots,p_k$。

$f_i$ 表示考虑前 $i$ 个前缀最大值，且 $i+1$ 为下一段段首的最小代价。

$$f_i=\min f_j+(n-p_{j+1}+1)\times v_i$$

设 $j$ 为最优决策点，有：

$$p_{j+1}v_i+f_i-(n+1)v_i=f_j$$

$(n+1)v_i$ 为好算的，$p_{j+1}v_i+f_i$ 似 $kx+b$ 形式，$x=v_i$，$y=f_i$，$(x,y)\larr (v_i,f_i)$。

取 $\min$，下凸包，单调队列维护斜率递增优化 dp。

## $Code$

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+5;
int n,a[N],p[N],v[N],q[N],x[N],y[N],f[N],cnt;
double eps=1e-10;
double calc(int a,int b){
	return double(y[b]-y[a])/(x[b]-x[a]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	int maxn=0;
	for(int i=1;i<=n;i++){
		maxn=max(maxn,a[i]);
		if(maxn==a[i])v[++cnt]=a[i],p[cnt]=i;
	}
	int h=1,t=0;
	q[++t]=0;
	x[0]=1,y[0]=0;
	p[cnt+1]=n;
	for(int i=1;i<=cnt;i++){
		int te=v[i];
		while(h<t&&te-calc(q[h],q[h+1])>eps)h++;
//		cout<<q[h]<<" ";
		f[i]=f[q[h]]+(n-p[q[h]+1]+1)*v[i];
		x[i]=p[i+1],y[i]=f[i];
		while(h<t&&calc(q[t-1],q[t])-calc(q[t],i)>eps)t--;
		q[++t]=i;
//		cout<<f[i]<<" ";
	}
	cout<<f[cnt];
	return 0;
}
```
