死因：离线询问忘记排回去。

这题是一道很有意思的线段树题。

考虑在 $a\to b$ 的任务中使用弹弓 $(x,y,t)$，则代价为：
$$
|a-x|+|b-y|+t
$$
绝对值不好维护，考虑分讨拆式子更新答案，一共是四种情况，我们以 $x\leq a,y\leq b$ 的情况为例讲讲每种情况怎么维护。

显然此时一个 $a\to b$ 的代价必然有 $a+b$，这是不受弹弓影响的，弹弓的贡献是 $-x-y+t$，接下来重点是维护对于每个任务找到满足 $x\leq a,y\leq b$ 的弹弓。

简单思考之后，我们发现一维可以用双指针维护，一维可以用线段树维护。

首先任务以 $a$ 为关键字排序，弹弓以 $x$ 为关键字排序，然后我们按顺序处理任务，同时将 $x\leq a$ 的弹弓加入线段树，位置是 $y$ 值，权值是代价，然后线段树维护区间最小值。

每次查询只需要查询当前区间的 $[1,b]$ 的最小值即可，注意特判不存在的情况。

其他情况是类似的。

时间复杂度为 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define LF long double
#define pLL pair<LL,LL>
#define pb push_back
//#define fir first
//#define sec second
using namespace std;
const LL inf=1e15;
const LL N=1e6+5;
//const LL M;
//const LL mod;
//const LF eps;
//const LL P;
vector<LL>hsh;
struct node
{
	LL x,y,t;
}a[N];
struct tree
{
	LL l,r,mn;
}t[N*4];
struct pt
{
	LL a,b,num,ans;
}b[N];
LL n,m;
void build(LL rt,LL l,LL r)
{
	t[rt]={l,r,inf};
	if(l==r)return;
	LL mid=(l+r)/2;
	build(rt*2,l,mid),build(rt*2+1,mid+1,r);
}
void ins(LL rt,LL x,LL k)
{
	if(t[rt].r<x||x<t[rt].l)return;
	t[rt].mn=min(t[rt].mn,k);
	if(t[rt].l==t[rt].r)return;
	ins(rt*2,x,k),ins(rt*2+1,x,k);
}
LL query(LL rt,LL l,LL r)
{
	if(t[rt].r<l||r<t[rt].l)return inf;
	if(l<=t[rt].l&&t[rt].r<=r)return t[rt].mn;
	return min(query(rt*2,l,r),query(rt*2+1,l,r));
}
LL find(LL x)
{
	return lower_bound(hsh.begin(),hsh.end(),x)-hsh.begin()+1;
}
int main()
{
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld%lld%lld",&a[i].x,&a[i].y,&a[i].t);
		hsh.pb(a[i].y);
	}
	for(int i=1;i<=m;i++)
	{
		scanf("%lld%lld",&b[i].a,&b[i].b);
		b[i].num=i;
		b[i].ans=fabs(b[i].a-b[i].b);
		hsh.pb(b[i].b);
	}
	sort(hsh.begin(),hsh.end());
	hsh.erase(unique(hsh.begin(),hsh.end()),hsh.end());
	sort(a+1,a+n+1,[](node x,node y){return x.x<y.x;});
	sort(b+1,b+m+1,[](pt x,pt y){return x.a<y.a;});
	build(1,1,hsh.size());
	LL t=1;
	for(int i=1;i<=m;i++)
	{
		while(a[t].x<=b[i].a&&t<=n)ins(1,find(a[t].y),-a[t].x-a[t].y+a[t].t),t++;
		LL gt=query(1,1,find(b[i].b));
		if(gt==inf)continue;
		b[i].ans=min(b[i].ans,b[i].a+b[i].b+gt);
	}
	build(1,1,hsh.size());
	t=1;
	for(int i=1;i<=m;i++)
	{
		while(a[t].x<=b[i].a&&t<=n)ins(1,find(a[t].y),-a[t].x+a[t].y+a[t].t),t++;
		LL gt=query(1,find(b[i].b),hsh.size());
		if(gt==inf)continue;	
		b[i].ans=min(b[i].ans,b[i].a-b[i].b+gt);
	}
	build(1,1,hsh.size());
	t=n;
	for(int i=m;i>=1;i--)
	{
		while(a[t].x>=b[i].a&&t)ins(1,find(a[t].y),a[t].x-a[t].y+a[t].t),t--;
		LL gt=query(1,1,find(b[i].b));
		if(gt==inf)continue;
		b[i].ans=min(b[i].ans,-b[i].a+b[i].b+gt);
	}
	build(1,1,hsh.size());
	t=n;
	for(int i=m;i>=1;i--)
	{
		while(a[t].x>=b[i].a&&t)ins(1,find(a[t].y),a[t].x+a[t].y+a[t].t),t--;
		LL gt=query(1,find(b[i].b),hsh.size());
		if(gt==inf)continue;
		b[i].ans=min(b[i].ans,-b[i].a-b[i].b+gt);
	}
	sort(b+1,b+m+1,[](pt x,pt y){return x.num<y.num;});
	for(int i=1;i<=m;i++)
	{ 
		printf("%lld\n",b[i].ans);
	}
	return 0;
}
//RP++
```
