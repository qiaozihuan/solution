# [题意](https://www.luogu.com.cn/problem/P2497)
很简单，自己看。
# 暴力
我们考虑暴力怎么打？先推式子。

由于我们知道发射的 $r_1$ 是固定的，所以可以推一下接收的 $r_2$。

因为我们的价值要最小，所以相切时最省。从而得到以下式子。

$$(x_i-x_j)^2+(r_{j,2}-r_{i,1})^2=(r_{j,2}+r_{i,1})^2$$

移项

$$(x_i-x_j)^2=4r_{j,2}r_{i,1}$$

那么

$$r_{j,2}=\frac{(x_i-x_j)^2}{4r_{i,1}}$$

由于 $val=\sqrt{r_{j,2}}$，所以 

$$val=\sqrt{\frac{(x_i-x_j)^2}{4r_{i,1}}}=\frac{x_j-x_i}{2\sqrt{r_{i,1}}}$$

那么就可以暴力的打了！！
```cpp
#include <bits/stdc++.h>
using namespace std;
const int maxn=5e5+5;
double m,dp[maxn],ans=1e9,r[maxn],x[maxn],v[maxn];
int n;
signed main() {
	scanf("%d%lf",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lf%lf%lf",&x[i],&r[i],&v[i]);
		dp[i]=1000000000;
	}
	dp[1]=0;
	if(r[1]+x[1]>=m) ans=v[1];
	else ans=1e9;
	for(int i=2;i<=n;i++){
		for(int j=1;j<i;j++){
			dp[i]=min(dp[i],(dp[j]+(x[i]-x[j])*sqrt(r[j])/(2*r[j])+v[j]));
		}
		if(r[i]+x[i]>=m) ans=min(ans,dp[i]+v[i]);
	}
	printf("%0.3lf",ans);
	return 0;
}
```
$10$ 分入手。~~好少~~
# 优化
暴力的求解看上去非常对，所以考虑优化。

我们观察到柿子可以变一下。

$$dp_i=\min_{j=1}^{i-1}(x_i\times\frac{\sqrt{r_j}}{2r_j}+dp_j+v_j-x_j\times\frac{\sqrt{r_j}}{2r_j})$$

显然可以用李超做一下。那么就可以了。
## 离散
但是，我们观察到 $x\le1\times10^{12}$ 且 $x$ 为整数。

离散化就可以解决我们的问题啦。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ls rt*2
#define rs rt*2+1
#define mid (l+r)/2
const int maxn=5e5+5;
double m,dp[maxn],ans=1e9,r[maxn],v[maxn];
int n,xx[maxn],tot,x[maxn];
struct node{
	double k,b;
	node(){}
	node(double _k,double _b){
		k=_k;
		b=_b;
	}
}c[maxn];
int s[maxn<<2];
double cnt(int l,int x){
	if(l==0) return 1e9;
	return c[l].k*xx[x]+c[l].b;
}
void modify(int rt,int l,int r,int x){
	if(l==r){
		if(cnt(s[rt],l)>cnt(x,l)){
			s[rt]=x;
		}
		return ;
	}
	if(cnt(s[rt],mid)>cnt(x,mid)){
		swap(s[rt],x);
	}
	if(cnt(s[rt],l)>cnt(x,l)) modify(ls,l,mid,x);
	else modify(rs,mid+1,r,x);
}
double query(int rt,int l,int r,int x){
	if(l==r) return cnt(s[rt],x);
	double res=cnt(s[rt],x);
	if(x<=mid) res=min(res,query(ls,l,mid,x));
	else res=min(res,query(rs,mid+1,r,x));
	return res;
}
signed main() {
	scanf("%lld%lf",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lld%lf%lf",&x[i],&r[i],&v[i]);
		xx[i]=x[i];
		dp[i]=1000000000;
	}
	sort(xx+1,xx+1+n);
	int len=unique(xx+1,xx+n+1)-xx-1;
	for(int i=1;i<=n;i++){
		x[i]=lower_bound(xx+1,xx+len+1,x[i])-xx;
	}
	dp[1]=0;
	if(r[1]+x[1]>=m) ans=v[1];
	else ans=1e9;
	c[++tot]=node(sqrt(r[1])/(2*r[1]),dp[1]+v[1]-1.0*xx[x[1]]*(sqrt(r[1])/(2*r[1])));
	modify(1,1,len,tot);
	for(int i=2;i<=n;i++){
		dp[i]=query(1,1,len,x[i]);
		c[++tot]=node(sqrt(r[i])/(2*r[i]),dp[i]+v[i]-1.0*xx[x[i]]*(sqrt(r[i])/(2*r[i])));
		modify(1,1,len,tot);
		if(xx[x[i]]+r[i]>=m) {
			ans=min(ans,dp[i]+v[i]);
		}
	}
	printf("%0.3lf",ans);
	return 0;
}
```
