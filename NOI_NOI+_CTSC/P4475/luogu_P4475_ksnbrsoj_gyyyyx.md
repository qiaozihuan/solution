K-D Tree 入门题

首先我们知道，对于一个询问，我们要求的是 $\sum\limits_{ax_i+by_i<c}h_i$。

对于限制 $ax+by<c$，我们可以转换一下形式：$y<\frac{c-ax}{b}$，当然，这只是 $b>0$ 的情况。

显然我们要求的就是 $y=-\frac{a}{b}x+\frac{c}{b}$ 这条直线下方的点权和。

同理，其它情况也是要求一条直线某一侧的点权和。

可以建出一棵 K-D Tree，对于一个节点，若包含其子树中所有点的最小矩形的四个顶点均满足 $ax+by<c$，则说明这个矩形中所有点都是满足条件的。

维护子树的点权和即可。

由于数据随机，不用担心 K-D Tree 会被卡。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define N 50005
using namespace std;
int n,m;
struct Point{int pos[2],h;} p[N];
int ls[N],rs[N],lp[N][2],rp[N][2];LL sum[N];
int rt,x,split[20];
inline bool cmp(const Point&a,const Point&b){
	return a.pos[x]<b.pos[x];
}
inline void pushup(int k){
	for(int j(0);j<=1;++j){
		lp[k][j]=rp[k][j]=p[k].pos[j];
		if(ls[k]){
			lp[k][j]=min(lp[k][j],lp[ls[k]][j]);
			rp[k][j]=max(rp[k][j],rp[ls[k]][j]);
		}
		if(rs[k]){
			lp[k][j]=min(lp[k][j],lp[rs[k]][j]);
			rp[k][j]=max(rp[k][j],rp[rs[k]][j]);
		}
	}
	sum[k]=sum[ls[k]]+sum[rs[k]]+p[k].h;
}
int Build(int l,int r,int dep){
	if(l>r) return 0;
	if(l==r) return pushup(l),l;
	double mx(-1);
	for(int j(0);j<=1;++j){
		double ave(0),sum(0); 
		for(int i(l);i<=r;++i) ave+=p[i].pos[j];
		ave/=(r-l+1);
		for(int i(l);i<=r;++i) sum+=pow(p[i].pos[j]-ave,2); 
		if(sum>mx) mx=sum,x=j;
	}
	split[dep]=x;
	int mid(l+r>>1);
	nth_element(p+l,p+mid,p+r+1,cmp);
	ls[mid]=Build(l,mid-1,dep+1);
	rs[mid]=Build(mid+1,r,dep+1);
	return pushup(mid),mid;
}
inline bool Check(int x,int y,int a,int b,int c){return 1ll*a*x+1ll*b*y<c;}
LL Query(int k,int a,int b,int c){
	int tmp(0);
	tmp+=Check(lp[k][0],lp[k][1],a,b,c);
	tmp+=Check(lp[k][0],rp[k][1],a,b,c);
	tmp+=Check(rp[k][0],lp[k][1],a,b,c);
	tmp+=Check(rp[k][0],rp[k][1],a,b,c);
	if(!tmp) return 0;
	if(tmp==4) return sum[k];
	LL res(Check(p[k].pos[0],p[k].pos[1],a,b,c)?p[k].h:0);
	if(ls[k]) res+=Query(ls[k],a,b,c);
	if(rs[k]) res+=Query(rs[k],a,b,c);
	return res;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i(1);i<=n;++i) scanf("%d%d%d",&p[i].pos[0],&p[i].pos[1],&p[i].h);
	rt=Build(1,n,0);
	while(m--){
		int a,b,c;scanf("%d%d%d",&a,&b,&c);
		printf("%lld\n",Query(rt,a,b,c));
	}
	return 0;
}
```
