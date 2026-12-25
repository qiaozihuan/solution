## 题目大意
求出 $n$ 个点的曼哈顿距离最小生成树。
## 分析
发现 $1 \le n\le 2 \times 10^5$，直接完全图跑 Kruskal 必定爆炸，直觉上又告诉我们有很多边是无用的。

于是只找对答案可能有贡献的边。

将一个点作为平面直角坐标系的原点，划分 $8$ 个 $45°$ 的块。

:::info[划块原理及贪心证明]
按 $|x1-x2|+|y1-y2|$ 的曼哈顿距离性质分，很自然的按 $90°$ 分成四个块，于是每个块内去掉绝对值。

按最小生成树的性质分，对于任意三个点，他们之间的最大边一定不会在树上。

若划分 $8$ 个 $45°$ 的块，设原点为 $(x,y)$，某块内离 $(x,y)$ 最近的点为 $(x_i,x_j)$，块内其他点 $(x_j,y_j)$。对于这三个点，距离最大的边不可能是 $i$ 到 $j$，所以原点到 $j$ 的边无用。而不同块的点三条边都可能成为最大的。

于是 $8$ 个 $45°$ 的块，每个块内只需找最近的点连边。
:::

知道了每个块内只需与最近的点连边，就要开始想怎么维护。

首先，对于两点 $i,j$。若 $i$ 在右半部分某块内连向 $j$，$j$ 在左半部分某块也会连向 $i$，会有重复，不优，于是对于当前原点，只需考虑右边四个块，优化了时间，代码也更好写。

一个个块解决，设原点 $(x,y)$，某块内的点统称 $(u,v)$。

考虑斜率大于等于一，即右上，陡峭的块。

首先有以下条件。

$$
v-y \ge u-x
$$

$$
v \ge y
$$


$$
u \ge x
$$

这似乎是一个三维偏序，但将第一，三个不等式相加得到这个。

$$
v-y+u \ge u-x+x
$$

整理可得 $v \ge y$，所以只需一，三条件，二自动成立，简化成二维偏序。

于是将 $v-y \ge u-x$ 整理为 $v-u \ge y-x$，用排序解决。

再用线段树维护 $u \ge x$ 的情况。

从边长的计算可以推出线段树存储的数值。

易得此块内边长为 $u-x+v-y$，整理得 $(u+v)-x-y$。$x,y$ 已知，边长最小只需满足 $u+v$ 最小，于是线段树维护 $u \ge x$ 的 $u+v$ 的最小值。为了方便建边，线段树记录 $u+v$ 对应的编号 $i$。

实现上，排序后枚举 $i$ 为原点，使 $\forall\, 1 \le j < i,\quad y_j - x_j \ge y_i - x_i$，线段树查找 $[x_i, +\infty)$ 的最小值，加上 $-x_i-y_i$ 的边权建边。最后将 $i$ 加入线段树。

其他三个块大同小异，不会的点开下面。
:::warning[剩余的块分析]
自己拿纸画图分析，丰衣足食。

一样能转成二维偏序，只需注意右上平缓块和右下平缓块线段树维护的是 $v \ge y$ 的条件。
:::

还需注意在一条直线上的点，因原排序条件相等，还需按线段树的条件排序，保证不会漏边，具体可看代码。

最后加上离散化就行了。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n,b[400005],cnt,s[1600005],X[200005],Y[200005],f[200005],u,m;
ll k;
unordered_map<int,int> d;
vector<int> v;
struct qq{
	int x,y;
	ll i;
}a[200005],l[800005];
bool cmp(qq a,qq b){
	return a.i<b.i;
}
int fd(int x){
	if(f[x]==x)return x;
	else return f[x]=fd(f[x]);
}
bool cmp1(qq a,qq b){
	if(a.y-a.x!=b.y-b.x)return a.y-a.x>b.y-b.x;
	else return a.x>b.x;
}
bool cmp2(qq a,qq b){
	if(a.y-a.x!=b.y-b.x)return a.y-a.x<b.y-b.x;
	else return a.y>b.y;
}
bool cmp3(qq a,qq b){
	if(a.x+a.y!=b.x+b.y)return a.x+a.y>b.x+b.y;
	else return a.y<b.y;
}
bool cmp4(qq a,qq b){
	if(a.x+a.y!=b.x+b.y)return a.x+a.y<b.x+b.y;
	else return a.x>b.x;
}
int aa(int p,int u,int v){
	if(u==-1)return v;
	else if(v==-1)return u;
	else if(p<=2){
		if(X[u]+Y[u]<X[v]+Y[v])return u;
		else return v;
	}
	else{
		if(X[u]-Y[u]<X[v]-Y[v])return u;
		else return v;
	}
}
void upd(int p,int x,int l,int r,int q,int i){
	if(r<q||l>q)return ;
	if(l==r&&l==q){
		if(s[x]==-1)s[x]=i;
		else if(p<=2&&X[s[x]]+Y[s[x]]>X[i]+Y[i])s[x]=i;
		else if(p>=3&&X[s[x]]-Y[s[x]]>X[i]-Y[i])s[x]=i;
		return ;
	}
	int m=(l+r)/2;
	upd(p,x*2,l,m,q,i);
	upd(p,x*2+1,m+1,r,q,i);
	s[x]=aa(p,s[x*2],s[x*2+1]);
	return ;
}
int ans(int p,int x,int l,int r,int q,int w){
	if(r<q||l>w)return -1;
	if(l>=q&&r<=w)return s[x];
	int m=(l+r)/2;
	return aa(p,ans(p,x*2,l,m,q,w),ans(p,x*2+1,m+1,r,q,w));
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].y;
		X[i]=a[i].x;
		Y[i]=a[i].y;
		a[i].i=i;
		b[i]=a[i].x;
		b[i+n]=a[i].y;
		f[i]=i;
	}
	sort(b+1,b+2*n+1);
	b[0]=-1;
	for(int i=1;i<=2*n;i++){
		if(b[i]!=b[i-1]){
			cnt++;
			d[b[i]]=cnt;
		}
	}
	sort(a+1,a+n+1,cmp1);
	for(int i=1;i<=4*cnt;i++)s[i]=-1;
	for(int i=1;i<=n;i++){
		u=ans(1,1,1,cnt,d[a[i].x],cnt);
		if(u!=-1){
			m++;
			l[m]={a[i].i,u,X[u]+Y[u]-a[i].x-a[i].y};
		}
		upd(1,1,1,cnt,d[a[i].x],a[i].i);
	}
	sort(a+1,a+n+1,cmp2);
	for(int i=1;i<=4*cnt;i++)s[i]=-1;
	for(int i=1;i<=n;i++){
		u=ans(2,1,1,cnt,d[a[i].y],cnt);
		if(u!=-1){
			m++;
			l[m]={a[i].i,u,X[u]+Y[u]-a[i].x-a[i].y};
		}
		upd(2,1,1,cnt,d[a[i].y],a[i].i);
	}
	sort(a+1,a+n+1,cmp3);
	for(int i=1;i<=4*cnt;i++)s[i]=-1;
	for(int i=1;i<=n;i++){
		u=ans(3,1,1,cnt,1,d[a[i].y]);
		if(u!=-1){
			m++;
			l[m]={a[i].i,u,a[i].y-a[i].x+X[u]-Y[u]};
		}
		upd(3,1,1,cnt,d[a[i].y],a[i].i);
	}
	sort(a+1,a+n+1,cmp4);
	for(int i=1;i<=4*cnt;i++)s[i]=-1;
	for(int i=1;i<=n;i++){
		u=ans(4,1,1,cnt,d[a[i].x],cnt);
		if(u!=-1){
			m++;
			l[m]={a[i].i,u,a[i].y-a[i].x+X[u]-Y[u]};
		}
		upd(4,1,1,cnt,d[a[i].x],a[i].i);
	}
	sort(l+1,l+m+1,cmp);
	for(int i=1;i<=m;i++){
		if(fd(l[i].x)!=fd(l[i].y)){
			k=k+l[i].i;
			v.push_back(i);
			f[fd(l[i].y)]=fd(l[i].x);
		}
	}
	cout<<k<<"\n";
	for(int i=0;i<v.size();i++){
		cout<<l[v[i]].x<<" "<<l[v[i]].y<<"\n";
	}
	return 0;
}
```
