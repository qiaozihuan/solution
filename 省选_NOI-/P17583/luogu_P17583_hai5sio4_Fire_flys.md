大家好，我是一个毒瘤，我最喜欢用乱七八糟的猎奇解法来不带脑子过题，于是我用 KDT 不带脑子地把这个题过掉了。

首先你必须知道这个题肯定是个 DP，然后到达一个藏宝点 $(x,y)$ 的时候，走的总步数记为 $k=x+y$，然后你发现无论如何选择 `?` 的取值，最终能否到达这个点只跟 $[1,k]$ 中 `U` 和 `R` 的个数有关。

于是我们就设 $dp_i$ 表示当前停留在第 $i$ 个宝藏那里的最大总价值，显然有：

$$
dp_i=\max(dp_j)+val_i
$$

$val_i$ 表示位于藏宝点 $i$ 的总价值，注意去重。

设 $s_{i,0/1}$ 表示到位置 $i$ 位置 `U` 和 `R` 的数量。因为只能向上走或者向右走，于是这个 $j$ 要满足的条件也很显然：


$$
x_j\le x_i，y_j\le y_i，s_{i,0}-s_{j,0}\le x_i-x_j，s_{i,1}-s_{j,1}\le y_i-y_j
$$

后面两项移项后变成：

$$
s_{i,0}-x_i\le s_{j,0}-x_j，s_{i,1}-y_i\le s_{j,1}-y_j
$$

什么意思呢？就是你从 $j$ 走到 $i$ 的时候，中间已经固定下来的 `U` 或者 `R` 的数量不能比两点坐标差要大，否则就会根据已经固定下来的操作多走导致无法到达该点。

然后我们注意到上面的限制是一个四维偏序，于是按照套路排序一维 $x$ 以后进行三维偏序后 DP，然后就会发现在第 $26$ 个点超时了。

于是我把朴素 KDT 的建树方式从替罪羊式重构换成了静态的，然后在第 $28$ 个点超时了。

显然毒瘤出题人造的阴间数据卡掉了这种直接的 KDT 维护三维偏序，那么我们进行一些小优化，比如，**把排序的第一维换成** $s_{i,0}-x_i$ 或者 $y$。

显然出题人没有料到有人就是想用 KDT 硬干这个题，于是只卡掉了按 $x$ 排序数据，于是就过了。

这个时间复杂度按理来说应该是 $O(n^\frac{5}{3})$。我也不是很清楚，但跑的还蛮快，只比树状数组慢一倍左右，应该是因为有些偏序关系被包含了于是进的子树不多吧。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=3e5+10,M=19;
ll dp[N];
struct KDT{
	int ls,rs,d[3];
	int minn[3],maxn[3];
	ll mx,val;
}t[N];
int fa[N];
inline void update(int x){
	t[x].mx=max(t[t[x].ls].mx,t[t[x].rs].mx);
	t[x].mx=max(t[x].mx,t[x].val);
	int ls=t[x].ls,rs=t[x].rs;
	for(int i=0;i<=2;i++){
		t[x].minn[i]=t[x].maxn[i]=t[x].d[i];
		if(ls){
			t[x].minn[i]=min(t[ls].minn[i],t[x].minn[i]);
			t[x].maxn[i]=max(t[ls].maxn[i],t[x].maxn[i]);
		}
		if(rs){
			t[x].minn[i]=min(t[rs].minn[i],t[x].minn[i]);
			t[x].maxn[i]=max(t[rs].maxn[i],t[x].maxn[i]);
		}
	}
}
int n,s[N][2],m,cnt,b[N],rt[M];
inline int build(int l,int r,int op){
	if(l>r)return 0;
	int mid=l+r>>1;
	nth_element(b+l,b+mid,b+r+1,[op](int x,int y){
		if(t[x].d[op]!=t[y].d[op])return t[x].d[op]<t[y].d[op];
		return x<y;
	});
	int x=b[mid];
	t[x].ls=build(l,mid-1,(op+1)%3);
	t[x].rs=build(mid+1,r,(op+1)%3);
	if(t[x].ls)fa[t[x].ls]=x;
	if(t[x].rs)fa[t[x].rs]=x;
	update(x);
	return x;
}
int px[3];
inline ll ask(int x){
	if(x==0||t[x].mx==0)return 0;
	if(t[x].maxn[0]<=px[0]&&t[x].maxn[1]<=px[1]&&t[x].minn[2]>=px[2])return t[x].mx;
	if(t[x].minn[0]>px[0]||t[x].minn[1]>px[1]||t[x].maxn[2]<px[2])return 0;
	ll res=0;
	if(t[x].d[0]<=px[0]&&t[x].d[1]<=px[1]&&t[x].d[2]>=px[2])res=t[x].val;
	int ls=t[x].ls,rs=t[x].rs;
	if(t[ls].mx<t[rs].mx)swap(ls,rs);
	if(t[ls].mx>res)res=max(res,ask(ls));
	if(t[rs].mx>res)res=max(res,ask(rs));
	return res;
}
string S;
struct node{
	int x,y;
	ll val;
}a[N],c[N];
inline bool cmp(node &x,node &y){
	if(x.x!=y.x)return x.x<y.x;
	if(x.y!=y.y)return x.y<y.y;
	return x.val<y.val;
}
inline bool cmp2(node &x,node &y){
	int tx=x.x+x.y,ty=y.x+y.y;
	int dx=s[tx][0]-x.x;
	int dy=s[ty][0]-y.x;
	if(dx!=dy)return dx>dy;
	dx=s[tx][1]-x.y;
	dy=s[ty][1]-y.y;
	if(dx!=dy)return dx>dy;
	return tx<ty;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>S;
	S=" "+S;
	for(int i=1;i<=n;i++){
		s[i][0]=s[i-1][0]+(S[i]=='R');
		s[i][1]=s[i-1][1]+(S[i]=='U');
	}
	for(int i=1;i<=m;i++)cin>>a[i].x>>a[i].y>>a[i].val;
	sort(a+1,a+1+m,cmp);
	cnt=0;
	for(int i=1;i<=m;i++){
		ll sum=0;
		int j=i;
		while(j<=m&&a[j].x==a[i].x&&a[j].y==a[i].y){
			sum+=a[j].val;
			j++;
		}
		c[++cnt]={a[i].x,a[i].y,sum};
		i=j-1;
	}
	m=cnt;
	sort(c+1,c+1+m,cmp2);
	cnt=0;
	for(int i=1;i<=m;i++){
		int tot=c[i].x+c[i].y;
		int d1=s[tot][0]-c[i].x;
		int d2=s[tot][1]-c[i].y;
		t[i].d[0]=c[i].y;
		t[i].d[1]=c[i].x;
		t[i].d[2]=d2;
		if(d1>0||d2>0)continue;
		b[++cnt]=i;
	}
	rt[0]=build(1,cnt,0);
	ll ans=0;
	for(int i=1;i<=m;i++){
		int tot=c[i].x+c[i].y;
		int d1=s[tot][0]-c[i].x;
		int d2=s[tot][1]-c[i].y;
		if(d1>0||d2>0)continue;
		px[0]=c[i].y;
		px[1]=c[i].x;
		px[2]=d2;
		dp[i]=ask(rt[0])+c[i].val;
		t[i].val=dp[i];
		for(int x=i;x;x=fa[x])t[x].mx=max(t[x].val,max(t[t[x].ls].mx,t[t[x].rs].mx));
		ans=max(ans,dp[i]);
	}
	cout<<ans<<"\n";
	return 0;
}
```

::::
