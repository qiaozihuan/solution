### 题意简述

有一个 $n\times m$ 的矩阵，有 $c$ 个限制，每个限制形如“第 $x$ 行/列的第 $l$ 个数到第 $r$ 个数的和为 $s$，且它们之间两两不同”，所有数都在 $1$ 到 $k$ 的范围内，每个数恰好被一个行限制和一个列限制所覆盖。求每个点只考虑它自己被覆盖的两个限制的合法取值的方案数的和。

## sol

怎么又是想到树套树没想到 CDQ。

很自然地考虑到我们可以求出每个限制可以选的数的集合。凭借直觉我们知道应该是一个区间，然后扣掉几个数。

我们令 $tot=r-l+1$ 表示这个限制所限制的数字个数。

我们先特判掉限制的 $tot\leq 2$ 的情况，这部分是好做的。

考虑 $tot=3$ 的情况。

下面定义“距离”为相邻两个数的差，“靠拢”为较小的数 $+1$，较大的数 $-1$。

![](https://cdn.luogu.com.cn/upload/image_hosting/egumbu64.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/fzmolkn6.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/wb5al9hv.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/dv175dt0.png)

于是我们只需要找到左右最小/大的位置，再判断是不是情况 4 就可以了。

至于 $tot>3$，显然可以从一个合法状况，通过重复：合法能减小的最小值 $-1$，合法能增大的最大值 $+1$。最后得到一段连续数字——一个中间点——一段连续区间的形式，转换为 $tot=3$ 的情况。

于是问题转化为，$(x_1,l_1,r_1,l_3,r_3)$ 和 $(l_2,r_2,x_2,l_4,r_4)$ 满足 $l_2\leq x_1\leq r_2$ 且 $l_1\leq x_2 \leq r_1$ 时，产生 $[l_3,r_3]\cap [l_4,r_4]$ 的贡献，求贡献和。

于是我们把 $l_1$、$r_1$、$l_2$、$r_2$ 差分掉，再跑 CDQ 即可。后面的区间交可以用 SGT 或者 BIT 维护。

代码有点难绷。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mid (l+r>>1)
//#define LOCAL
namespace prework{
	//written by hepp
}
using namespace std;
using namespace prework;
const int N=1e5+10;
int n,m,k,c,cnt,ans,t[N<<1][2];
int cal(int tot,int x){
	return x*(x+1)/2+(tot-x)*(2*k-tot+x+1)/2;
}
struct node{int a,b,l,r,tp,v;}g[N<<2];
bool cmpa(node x,node y){return x.a!=y.a?x.a<y.a:x.tp>y.tp;}
bool cmpb(node x,node y){return x.b<y.b;}
void addq(int x,int l,int r,int L,int R,int v,int op){
	if(r<l||R<L||r>k) return;
	if(!op){
		g[++cnt]={x,L-1,l,r,op,-v};
		g[++cnt]={x,R,l,r,op,v};
	}
	else{
		g[++cnt]={L,x,l,r,op,v};
		g[++cnt]={R+1,x,l,r,op,-v};
	}
}
void add(int x,int v,int tp){
	for(int i=x;i&&i<=k;i+=i&-i)
		t[i][tp]+=v;
}
int ak(int x,int tp){
	int as=0;
	for(int i=x;i;i-=i&-i)
		as+=t[i][tp];
	return as;
}
void pls(int l,int r,int v){
	add(l,-v*(l-1),0),add(r,v*r,0);
	add(l,v,1),add(r,-v,1);
}
int qry(int l,int r){
	return ak(r,0)+ak(r,1)*r-ak(l-1,0)-ak(l-1,1)*(l-1);
}
void cdq(int l,int r){
	if(l==r) return;
	int ip=l; cdq(l,mid),cdq(mid+1,r);
	fr(i,mid+1,r){
		for(;g[ip].b<=g[i].b&&ip<=mid;ip++) if(g[ip].tp)
			pls(g[ip].l,g[ip].r,g[ip].v);
		if(!g[i].tp) ans+=qry(g[i].l,g[i].r)*g[i].v;
	}
	fr(i,l,ip-1) if(g[i].tp) pls(g[i].l,g[i].r,-g[i].v);
	inplace_merge(g+l,g+mid+1,g+r+1,cmpb);
}
signed main(){
	n=read(),m=read(),k=read(),c=read();
	fr(i,1,c){
		int op=read(),x=read(),la=read(),ra=read(),sum=read();
		int l=1,r=ra-la+1,tot=r,as=0,lb,rb,ib;
		if(tot==1){addq(x,sum,sum,la,ra,1,op);continue;}
		if(tot==2){
			int lb=max(1ll,sum-k),rb=min(k,sum-1);
			addq(x,lb,rb,la,ra,1,op); if(sum&1) continue;
			if(lb<=sum/2&&sum/2<=rb) addq(x,sum/2,sum/2,la,ra,-1,op);
			continue;
		}
		while(l<=r){
			if(cal(tot,mid)>sum) l=mid+1;
			else as=mid,r=mid-1; 
		}
		int pr=as-1,sf=k-tot+as+1,ip=sum-cal(tot-1,pr);
		if(ip>=sf||pr<0) continue;
		if(!pr){
			lb=ip,ib=sf,rb=sf+1;
			addq(x,1,lb-1,la,ra,-1,op);
		}
		else if(sf>k){
			lb=pr-1,ib=pr,rb=ip;
			addq(x,rb+1,k,la,ra,-1,op);
		}
		else lb=pr,ib=ip,rb=sf;
		//转化成tot=3的情况
		addq(x,1,k,la,ra,1,op);
		if(rb-lb-1<3){
			//这里是情况4
			addq(x,lb+1,ib-1,la,ra,-1,op);
			addq(x,ib+1,rb-1,la,ra,-1,op);
		}
	}
	sort(g+1,g+cnt+1,cmpa),cdq(1,cnt);
	printf("%lld\n",ans);
	return 0;
}
```
