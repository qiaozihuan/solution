# 题目大意
在一个平面内有 $n$ 个白点和 $n$ 个黑点，还有一个距离 $D$，有几种建边方式，设两个点分别为 $p,q$。

- 两个点的颜色相同，则可以建 $p\rightarrow q$ **或者** $q\rightarrow p$。
- 连个点的颜色若不同，若 $p$ 是白点，$q$ 是黑点，那么当这两个点的曼哈顿距离大于 $D$，则可以建 $p\rightarrow q$ 的边，否则可以建 $q\rightarrow p$ 的边。

然后你要求任意三个各不相同的点 $p,q,r$，有 $p\rightarrow q,q\rightarrow r,r\rightarrow p$，且这三个点中存在至少一个白点，至少一个黑点的最小数量和最大数量。

# 做法

首先我们肯定要得到每一个点到所有与它异色的点的距离小于 $D$ 的数量（后面简称**异色近邻数**），不妨想到了扫描线。

但是曼哈顿距离中距离小于等于 $D$ 的格子构成的矩形是斜着的，不方便扫描线，因此我们先转成切比雪夫距离，然后就好去扫描线加树状数组统计数量。

考虑如何计算最终的贡献。

我们先找到任意两个同色点 $u,v$，其中 $s_u$ 表示点 $u$ 的异色近邻数，$s_v$ 表示点 $v$ 的异色近邻数。

首先我们发现，如果一个异色点与 $u,v$ 都近邻，那么他们仨肯定无法构成美丽三角形，因为要么同时指向这个异色点，要么异色点同时指向这两个点。

记 $c$ 为与 $u,v$ 都近邻的点的数量，那么与 $u$ 近邻但不与 $v$ 近邻的数量为 $s_u-c$，与 $v$ 近邻但不与 $u$ 近邻的数量为 $s_v-c$，因为同色之间的边的方向可以随便选，则最小数量的贡献就是 $\min(s_u-c,s_v-c)$，最大数量的贡献就是 $\max(s_u-c,s_v-c)$。

然后发现 $c$ 并不是特别好求，那么换一个角度，求每个异色点 $z$，同时与哪几个同色点近邻，这不正好是 $s_z$。

那么我们把原来的 $c$ 都移出来，然后单独减去不合法的贡献，对于每一个异色点 $z$，在 $s_z$ 个同色点中，任意选出两个点 $u,v$，就是不合法的数量，也就是 $\binom{s_z}{2}$。

把 $c$ 移出来后，原来的式子就变成 $\min(s_u,s_v)-c$，$\max(s_u,s_v)-c$，已经考虑完了 $c$ 的贡献，那么前面的贡献只需要先按照 $s$ 排个序，就可以把 $\min$ 和 $\max$ 拆掉，然后线性扫一遍贡献即可。

具体实现的细节参考一下代码。

:::success[cpp]
```
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using pii=pair<ll,ll>;
const ll N=2e5+10;
struct node{ll x,y,id,o;}p[N],q[N<<2],g[N];
ll n,D,tr[N],sum[N],a[N],b[N],c[N],sm[N];
void add(ll x,ll k){
	while(x<=n) tr[x]+=k,x+=(x&(-x));
}
ll query(ll x){
	ll res=0;
	while(x) res+=tr[x],x-=(x&(-x));
	return res; 
}
bool cmp(node a,node b){
	return a.x<b.x;
}
bool cmp1(node a,node b){
	return sum[a.id]<sum[b.id];
}
void solve(){
	n<<=1;
	for(ll i=1;i<=n+1;i++) tr[i]=sum[i]=0;
	ll ln=0,lq=0;
	for(ll i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		ll x=a[i]+b[i],y=a[i]-b[i];
		p[i]={x,y,i,i>n/2},c[++ln]=p[i].y;
		q[++lq]={x-D-1,y-D-1,i,1};
		q[++lq]={x-D-1,y+D,i,-1};
		q[++lq]={x+D,y-D-1,i,-1};
		q[++lq]={x+D,y+D,i,1};
		g[i]={a[i],b[i],i,i>n/2};
	}
	sort(c+1,c+1+n);
	ln=unique(c+1,c+1+n)-c-1;
	sort(p+1,p+1+n,cmp);
	sort(q+1,q+1+lq,cmp);
	ll j=1;
	for(ll i=1;i<=n;i++){
		while(j<=lq&&q[j].x<p[i].x){
			if(q[j].id<=n/2) 
				sum[q[j].id]+=q[j].o*query(upper_bound(c+1,c+1+ln,q[j].y)-c);
			j++;
		}
		if(p[i].o) add(upper_bound(c+1,c+1+ln,p[i].y)-c,1);
	}
	while(j<=lq){
		if(q[j].id<=n/2) 
			sum[q[j].id]+=q[j].o*query(upper_bound(c+1,c+1+ln,q[j].y)-c);
		j++;
	}
	for(ll i=1;i<=n+1;i++) tr[i]=0;
	j=1;
	for(ll i=1;i<=n;i++){
		while(j<=lq&&q[j].x<p[i].x){
			if(q[j].id>n/2) 
				sum[q[j].id]+=q[j].o*query(upper_bound(c+1,c+1+ln,q[j].y)-c);
			j++;
		}
		if(!p[i].o) add(upper_bound(c+1,c+1+ln,p[i].y)-c,1);
	}
	while(j<=lq){
		if(q[j].id>n/2) 
			sum[q[j].id]+=q[j].o*query(upper_bound(c+1,c+1+ln,q[j].y)-c);
		j++;
	}
	sort(g+1,g+1+n,cmp1);
	for(ll i=1;i<=n;i++) sm[i]=sm[i-1]+g[i].o;
	ll mi=0,mx=0;
	for(ll i=1;i<=n;i++){
		if(!g[i].o){
			mi+=sum[g[i].id]*(n-i-(sm[n]-sm[i]));
			mx+=sum[g[i].id]*(i-sm[i]-1);
		}else{
			mi+=sum[g[i].id]*(sm[n]-sm[i]);
			mx+=sum[g[i].id]*(sm[i]-1);
		}
	}
	for(ll i=1;i<=n;i++){
		mi-=sum[i]*(sum[i]-1)/2;
		mx-=sum[i]*(sum[i]-1)/2;
	}
	cout<<mi<<" "<<mx<<"\n";
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	while(cin>>n>>D) solve();
	return 0;
}
```
:::
