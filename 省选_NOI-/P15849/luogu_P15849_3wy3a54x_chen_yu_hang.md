$O(n\log^2n)$，$6$ 倍常数三维偏序做法。

---
首先感觉式子里的 $\max,\min$ 太烦了，不妨设 $f_1\geq f_2\geq f_3$，那么式子就变成了：

$$f_1-f_3\leq k$$

但是 $f$ 是排序的是我们定义的，所以其实还有两个条件：

$$f_2\leq f_1\\f_3\leq f_2$$

显然可以用前缀和，定义 $s_{1/2/3,i}$ 表示位置 $i$ 的前缀有几个值为 $1/2/3$ 的数，那么区间 $[l,r]$ 的三个式子就变成了：

$$s_{1,r}-s_{1,l-1}-s_{3,r}+s_{3,l-1}\leq k\\s_{2,r}-s_{2,l-1}\leq s_{1,r}-s_{1,l-1}\\s_{3,r}-s_{3,l-1}\leq s_{2,r}-s_{2,l-1}$$

移一下项就变成了：

$$s_{1,r}-s_{3,r}-k\leq s_{1,l-1}-s_{3,l-1}\\s_{2,r}-s_{1,r}\leq s_{2,l-1}-s_{1,l-1}\\s_{3,r}-s_{2,r}\leq s_{3,l-1}-s_{2,l-1}$$

因为当 $l>r$ 时 $r-l$ 一定小于 $0$，对答案没贡献，所以不用管。

然后三维偏序直接用 CDQ 做就行了，注意 $f_1,f_2,f_3$ 的关系一共有 $6$ 种，都要枚举，所以时间复杂度是 $O(n\log^2n)$。

:::success[$\texttt{code}$]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=2e5+10,INF=0x3f3f3f3f3f3f3f3f;
ll s[3][N],t[N<<1];
ll a[N],b[N],c[N],d[N];
ll n,k,ans;
void add(ll x,ll y)
{
	x+=n+1;
	while(x<=2*n+1) t[x]=max(t[x],y),x+=x&(-x);
}
void del(ll x)
{
	x+=n+1;
	while(x<=2*n+1)
		if(t[x]==-INF) break;
		else t[x]=-INF,x+=x&(-x);
}
ll ask(ll x)
{
	x+=n+k+1,x=min(x,2*n+1);
	if(x<1) return -INF; ll res=-INF;
	while(x) res=max(res,t[x]),x-=x&(-x);
	return res;
}
bool cmp(ll x,ll y){return a[x]==a[y]?b[x]<b[y]:a[x]<a[y];}
void cdq(ll l,ll r)
{
	if(l==r) return;
	ll mid=(l+r)>>1; cdq(l,mid),cdq(mid+1,r);
	for(int i=l,j=mid+1;j<=r;j++)
	{
		while(i<=mid&&b[d[i]]<=b[d[j]]) add(c[d[i]],-d[i]),i++;
		ans=max(ans,d[j]+ask(c[d[j]]));
	}
	for(int i=l;i<=mid;i++) del(c[d[i]]);
	vector<ll> dl(mid-l+1),dr(r-mid);
	for(int i=l;i<=mid;i++) dl[i-l]=d[i];
	for(int i=mid+1;i<=r;i++) dr[i-mid-1]=d[i];
	ll li=0,ri=0;
	for(int i=l;i<=r;i++)
		if(ri>=r-mid||(li<=mid-l&&b[dl[li]]<=b[dr[ri]])) 
			d[i]=dl[li++];
		else d[i]=dr[ri++];
}
void solve(ll x,ll y,ll z)
{
	for(int i=0;i<=n;i++) 
		a[i]=s[x][i]-s[y][i],
		b[i]=s[y][i]-s[z][i],
		c[i]=s[z][i]-s[x][i];
	for(int i=0;i<=n;i++) d[i]=i;
	for(int i=1;i<=2*n+1;i++) t[i]=-INF;
	sort(d,d+1+n,cmp),cdq(0,n);
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>k; ll _;
	for(int i=1;i<=n;i++)
	{
		cin>>_;
		for(int j=0;j<3;j++)
			s[j][i]=s[j][i-1]+(_==j+1);
	}
	solve(0,1,2),solve(0,2,1),solve(1,0,2);
	solve(1,2,0),solve(2,0,1),solve(2,1,0);
	cout<<ans;
	return 0;
}
```
:::
