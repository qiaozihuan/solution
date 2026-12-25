## Analysis

对于任意一个宝石，以它的探测位置为圆心，探测位置到实际位置的距离为半径可以绘制出一个半圆，由题意可知，半圆内部（不含边上）不得有其它任何宝石。对于一个未知的点，我们希望其它未知点对它影响最小，于是我们把它们都放到已知点上，显然这一定是一种合理配置，那么接下来我们可以转化为一个未知点和所有已知点的问题。

:::info[为什么这样不会让上一个未知点的探测锁到当前点？]

假设会，那么显然问题是我们宝石位置离地面太近了导致的，我们直接把这个未知点拉到最深处，如果这时候还能被锁到就是无解的，但题目保证有解，所以不可能有这种情况。
:::

其实并非是所有已知点，观察发现，不是相邻的（取探测位置相邻）两个已知点，不可能跨过相邻的来给当前未知点做贡献，否则它们的探测会锁到相邻的已知点。所以就转化成两个已知点夹一个未知点。

考虑先计算未知点的探测点离两个已知点的最小距离 $d$。如果宝石超出 $d$ 的距离就会导致探测锁到已知点。于是我们希望将宝石放到 $(x,-d)$ 上（$x$ 为当前探测点）。但是这可能被两个已知点的半圆中的一个覆盖了（不可能是被两个都覆盖是因为这样就直接无解了，不合题意），那我们就只能把它放到该已知点的半圆和当前这个半径为 $d$ 的半圆的交点上（如果没有交点就是包含了，依旧是无解）。直接把圆的解析式列出来联立解方程即可。

扫一遍所有点是 $O(n)$ 的，如果提前预处理每个点左右的相邻已知点可以做到 $O(1)$ 每个点，这里懒了直接用 set 就多一个 $\log$。记得在处理的时候特判左右没有已知点的情况。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ld long double
const ld eps=1e-7;
set<pair<int,int>> st;
ld x[100010],y[100010],nx[100010];
ld r[100010];
int pf[100010];
bool vis[100010];
ld dist(ld xa,ld ya,ld xb,ld yb)
{
	return sqrtl((xa-xb)*(xa-xb)+(ya-yb)*(ya-yb));
}
pair<ld,ld> its(ld x1,ld r1,ld x2,ld r2)
{
	ld retx,rety;
	retx=(r1*r1-r2*r2-x1*x1+x2*x2)/(2*(x2-x1));
	rety=-sqrtl(r1*r1-(retx-x1)*(retx-x1));
	return {retx,rety};
}
int main()
{
	int n,k;
	cin>>n>>k;
	for(int i=1;i<=k;i++)
	{
		int xx,yy,f;
		cin>>xx>>yy>>f;
		x[f]=xx;y[f]=yy;
		vis[f]=1;
	}
	for(int i=1;i<=n;i++)
	{
		int xx,f;
		cin>>xx>>f;
		pf[i]=f;
		nx[f]=xx;
		if(vis[f]) st.insert({nx[f],f}),r[f]=dist(nx[f],0,x[f],y[f]);
	}
	st.insert({-1e9,0});
	st.insert({1e9,n+1});
	r[0]=r[n+1]=1;
	x[0]=nx[0]=-1e9;x[n+1]=nx[n+1]=1e9;
	y[0]=-1;y[n+1]=-1;
	for(int i=1;i<=n;i++)
	{
		int f=pf[i];
		if(vis[f]) continue;
		int s=prev(st.upper_bound({nx[f],0}))->second,t=st.upper_bound({nx[f],0})->second;
		ld mnd=min(dist(nx[f],0,x[s],y[s]),dist(nx[f],0,x[t],y[t])),px,py;
		r[f]=mnd;
		if(dist(nx[f],-mnd,nx[s],0)<r[s]+eps)
		{
			tie(px,py)=its(nx[s],r[s],nx[f],mnd);
		}
		else if(dist(nx[f],-mnd,nx[t],0)<r[t]+eps)
		{
			tie(px,py)=its(nx[t],r[t],nx[f],mnd);
		}
		else px=nx[f],py=-mnd;
		x[f]=px;y[f]=py;
	}
	for(int i=1;i<=n;i++)
	if(!vis[i])	cout<<fixed<<setprecision(6)<<i<<' '<<y[i]<<'\n';
}
