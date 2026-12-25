首先，每次通过通道时间 $+1$ 很烦，考虑将每条通道的时间减去下标，就把通过通道的时间去掉了。

先不考虑复杂度，只考虑单次询问怎么走，容易想到单次询问时能不回溯就不回溯，必须回溯再回溯这样显然不劣。那么对于每个通道，相当于是一个以二元组为参数和返回值的分段函数，所以想到用数据结构维护分段函数的复合。

具体的，记第一种分段函数为 $(x,y,v)$ 表示时间 $x$ 出发，时间 $y$ 结束，所需要的操作次数 $v$ ，三元组对三元组的合并就是 $(x_1,y_1,v_1)+(x_2,y_2,v_2)=(x_1,y_2,v_1+v_2+\max(0,y_1-x_2))$ ，但是实际上，题目给的是一个时间区间，而不是一个点，所以考虑一个区间二元组对三元组的合并为 $(l,r)+(x,y,v)=(\min(r,\max(l,x)),y,v+\max(0,l-x))$，这里合并后的三元组的起点需要满足在闭区间 $[l,r]$ 中，而若 $x$ 本身在区间 $[l,r]$ 中那么此时令起点尽可能的大，又不会因 $x$ 产生额外贡献，也就是取 $x$ 为起点最优。还有一种情况是二元组对二元组的合并，有三种情况，第一种两区间有交，那么直接就是两个区间的交；第二种情况，区间无交，第一个区间在下方，此时令三元组起点为 $r_1$，终点为 $l_2$ 不劣，产生的操纵次数为 $0$；第三种情况，区间无交，第一个区间在第二个区间上方，此时仍令起点为 $r_1$，终点为 $l_2$，但会新增操作次数 $r_1-l_2$。


查询的时候，起点时间，终点时间被确定，只需要在答案前后分别加上一个时间二元组 $(b,b)$ 和 $(d,d)$ 即可，对于反向的查询，可以将整个数组反过来再做一遍。

一个细节，似乎有 $n=1$ 的点。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define maxn 300005
#define ll long long
#define frp freopen
#define fio(in,out) frp(in,"r",stdin),frp(out,"w",stdout)
inline void bug(){cout<<endl;}
template<typename TS,typename ... T>
inline void bug(TS p,T ... x){cout<<p<<" ";bug(x...);}
template<class T=int>
inline T read()
{
	T res=0,f=1;char c;
	for(;(c=getchar())<'0' || c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9')res=(res<<3)+(res<<1)+(c^48),c=getchar();
	return res*f;
}
const int inf=1e9;
int n,m;
struct ques{int op,a,b,c,d;}q[maxn];
ll ans[maxn];
struct dat
{
	int x,y;ll v;
	dat(int x=-inf,int y=inf,ll v=-1):x(x),y(y),v(v){}
	dat operator+(const dat &b)const{
		if(~v){
			//三元组+三元组 
			if(~b.v)return dat(x,b.y,max(0,y-b.x)+v+b.v);
			//三元组+二元组 
			return dat(x,min(max(y,b.x),b.y),v+max(0,y-b.y));
		}
		//二元组+三元组 
		else if(~b.v)return dat(min(max(x,b.x),y),b.y,b.v+max(0,x-b.x));
		//二元组+二元组 
		else {
			//有交，取并
			if(max(x,b.x)<=min(y,b.y))return dat(max(x,b.x),min(y,b.y),-1);
			//无交，二元变三元 
			if(x>b.y)return dat(x,b.y,x-b.y);
			return dat(y,b.x,0);
		}
	}
}a[maxn],tr[maxn<<2];
void build(int l,int r,int o){
	if(l>r)return;
	if(l==r){tr[o]=dat(a[l].x-l,a[l].y-l-1);return;}
	int mid=l+r>>1;
	build(l,mid,o<<1),build(mid+1,r,o<<1|1);
	tr[o]=tr[o<<1]+tr[o<<1|1];
}
void modify(int l,int r,int o,int i,dat v){
	if(l>r)return;
	if(l==r){tr[o]=dat(v.x-l,v.y-l-1);return;}
	int mid=l+r>>1;
	if(i<=mid)modify(l,mid,o<<1,i,v);
	else modify(mid+1,r,o<<1|1,i,v);
	tr[o]=tr[o<<1]+tr[o<<1|1];
}
dat query(int l,int r,int o,int L,int R){
	if(L>R||l>r)return dat();
	if(L<=l&&r<=R)return tr[o];
	int mid=l+r>>1;dat ret;
	if(L<=mid)ret=query(l,mid,o<<1,L,R);
	if(mid<R)ret=ret+query(mid+1,r,o<<1|1,L,R);
	return ret;
}
void solve()
{
	int i;
	reverse(a+1,a+n);
	for(i=1;i<=m;++i){
		if(q[i].op==1)q[i].a=n-q[i].a;
		else q[i].a=n-q[i].a+1,q[i].c=n-q[i].c+1;
	}
	build(1,n-1,1);
	for(i=1;i<=m;++i)
	{
		if(q[i].op==1)modify(1,n-1,1,q[i].a,dat(q[i].b,q[i].c));
		else if(q[i].a<q[i].c){
			dat res=dat(q[i].b-q[i].a,q[i].b-q[i].a)+query(1,n-1,1,q[i].a,q[i].c-1);
			res=res+dat(q[i].d-q[i].c,q[i].d-q[i].c);
			ans[i]=res.v;//bug("!",i,ans[i]);
		}
	}
}
int main()
{
	int i;
	fio("timeleap.in","timeleap.out");
	n=read(),m=read();
	for(i=1;i<n;++i)a[i].x=read(),a[i].y=read(),a[i].v=-1;
	for(i=1;i<=m;++i){
		q[i].op=read(),q[i].a=read(),q[i].b=read(),q[i].c=read();
		if(q[i].op^1){
			q[i].d=read();
			if(q[i].a==q[i].c)ans[i]=max(0,q[i].b-q[i].d);
		}
	}
	solve(),solve();
	for(i=1;i<=m;++i)if(q[i].op^1)printf("%lld\n",ans[i]);
	return 0;
}
```
