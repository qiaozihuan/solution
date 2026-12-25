反悔贪心，虚高黑题。但尝试不借助网络流说明，希望会好理解一些。

我们从 $1$ 到 $m$ 加鼹鼠，每轮找离当前鼹鼠 $p$ 最近的洞并填上。一条鼹鼠到洞的路径一定是先跳父亲后跳儿子。我们树形 dp 维护子树内有洞的最近点，从 $p$ 开始暴力跳父亲求出离它的最近洞。填洞后更新链的 dp 信息即可。

这样无正确性。考虑最重要的反悔操作。

注意到**当一条树边被下到上，上到下各经过一次，不如都不经过**。假设边 $(u,v)$ 被两条路径 $s_1\to u\to v\to t_1,s_2\to v\to u\to t_2$ 经过，那么 $s_1\to u\to t_2,s_2\to v\to t_1$ 满足要求同时可省下 $2$ 的答案。

于是我们先设边权为 $1$，走过一条边后，把它的反向边边权设为 $-1$，走它便可以抵消代价。

**注意到一条 $-1$ 边只能用一次，但一个位置可以有多条边**。我们设 $c_i$ 为**一条边被下到上经过的次数，减去上到下经过的次数**，（人话就是）$c_i\gt0$ 时有多余的下到上边，此时上到下的边权是 $-1$。$c_i\lt0$ 时有多余的上到下边，此时下到上的边权是 $-1$。

dp 需要用到边权信息。我们在更新链的 dp 信息前更新 $c_i$ 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

using pr = pair<int,int>;

const int N = 2e5 + 5;

int n,m,tot,a[N],p[N],c[N];
pr f[N];

void psu(int i){
	f[i] = a[i] ? pr(0,i) : pr(N,0);
	if(i * 2 <= n) f[i] = min(f[i],pr(f[i * 2].first + (c[i * 2] < 0 ? -1 : 1),f[i * 2].second));
	if(i * 2 + 1 <= n) f[i] = min(f[i],pr(f[i * 2 + 1].first + (c[i * 2 + 1] < 0 ? -1 : 1),f[i * 2 + 1].second));
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i = 1;i <= n;++i) scanf("%d",a + i),f[i] = a[i] ? pr(0,i) : pr(N,0);
	for(int i = n;i >= 1;--i) psu(i);
	for(int i = 1,p;i <= m;++i){
		scanf("%d",&p);
		pr s(N,0);
		for(int j = p,t = 0;j >= 1;j /= 2)
			s = min(s,pr(f[j].first + t,j)),t += (c[j] > 0 ? -1 : 1);
		int q = f[s.second].second; --a[q];
		for(int j = q;j != s.second;j /= 2) ++c[j],psu(j);
		for(int j = p;j != s.second;j /= 2) --c[j],psu(j);
		for(int j = s.second;j >= 1;j /= 2) psu(j);
		printf("%d ",tot += s.first);
	}
	return 0;
}
```
