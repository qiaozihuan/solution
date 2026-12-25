二维向量的点积：$(a,b)\cdot(c,d)=ac+bd$

假设最大值为 $mx$，则 $\frac{mx}{d}=\max\{\frac{c}{d}\cdot a+b\}$。

这就是一眼凸壳了。

考虑用线段树维护凸壳。显然我们不可能动态加点，那怎么办呢？由于在一个区间内的点没加完时，这个区间一定不会询问到，所以我们可以在一个区间内所有点都加完后再构建凸壳。

至于正负号，那就把上下凸壳都建出来就行了。

时间复杂度是双 $\log$ 的。
```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
using namespace std;

const int N=8e5+5,INF=0x3f3f3f3f3f3f3f3f;
const double EPS=1e-9,inf=1e19;
struct Comp{
	int x,y;
	Comp operator +(const Comp& b)const{return {x+b.x,y+b.y};}
	Comp operator -(const Comp& b)const{return {x-b.x,y-b.y};}
	bool operator <(const Comp& b)const{
		if(x!=b.x)return x<b.x;
		return y<b.y;
	}
}st[N];
int n,T,t[2][N<<2],ans;
bool flag;
char s[5];
vector<Comp>point[N<<2],conv[2][N<<2];

int decode(int x){return x^(ans&0x7fffffff);}

int cross(Comp a,Comp b){return a.x*b.y-a.y*b.x;}

int dir(Comp a,Comp b,Comp c){return cross(b-a,c-b);}

int calc(Comp a,int x,int y){return a.x*x+a.y*y;}

void build_conv(int u){
	int tp=2,sz=point[u].size();
	sort(point[u].begin(),point[u].end());
	st[1]=point[u][0],st[2]=point[u][1];
	for(int i=2;i<sz;i++){
		Comp newp=point[u][i];
		while(tp>1&&dir(st[tp-1],st[tp],newp)<=0)tp--;
		st[++tp]=newp;
	}
	for(int i=1;i<=tp;i++)conv[0][u].push_back(st[i]);
	tp=2;
	st[1]=point[u][0],st[2]=point[u][1];
	for(int i=2;i<sz;i++){
		Comp newp=point[u][i];
		while(tp>1&&dir(st[tp-1],st[tp],newp)>=0)tp--;
		st[++tp]=newp;
	}
	for(int i=1;i<=tp;i++)conv[1][u].push_back(st[i]);
}

int ask(int u,int x,int y,int op){
	int sz=conv[op][u].size();
	int l=0,r=sz-1;
	while(l+5<=r){
		int mid=(l+r)>>1;
		if(calc(conv[op][u][mid-1],x,y)<=calc(conv[op][u][mid],x,y))l=mid-1;
		else r=mid;
	}
	int maxn=-INF;
	for(int i=l;i<=r;i++)maxn=max(maxn,calc(conv[op][u][i],x,y));
//	printf("-> %lld %lld\n",calc(conv[op][u][l],x,y),maxn);
	return maxn;
}

void mdf(int u,int l,int r,int X,Comp p){
	point[u].push_back(p);
	if(l==r){
		conv[0][u].push_back(p);
		conv[1][u].push_back(p);
		t[0][u]=t[1][u]=p.x;
		return;
	}
	int mid=(l+r)>>1;
	if(X<=mid)mdf(u<<1,l,mid,X,p);
	else mdf(u<<1|1,mid+1,r,X,p);
	if(X==r)build_conv(u);
	t[0][u]=min(t[0][u<<1],t[0][u<<1|1]);
	t[1][u]=max(t[1][u<<1],t[1][u<<1|1]);
}

int qry(int u,int l,int r,int L,int R,int x,int y,int op){
	if(L<=l&&r<=R){
//		printf("ask: %lld %lld %lld %lld\n",u,l,r,op);
		return ask(u,x,y,op);
	}
	int mid=(l+r)>>1,res=-INF;
	if(L<=mid)res=max(res,qry(u<<1,l,mid,L,R,x,y,op));
	if(R>mid)res=max(res,qry(u<<1|1,mid+1,r,L,R,x,y,op));
	return res;
}

int cmp(int op,int a,int b){
	if(op==0)return min(a,b);
	return max(a,b);
}

int qry1(int u,int l,int r,int L,int R,int op){
	if(L<=l&&r<=R)return t[op][u];
	int mid=(l+r)>>1;
	if(R<=mid)return qry1(u<<1,l,mid,L,R,op);
	else if(L>mid)return qry1(u<<1|1,mid+1,r,L,R,op);
	return cmp(op,qry1(u<<1,l,mid,L,R,op),qry1(u<<1|1,mid+1,r,L,R,op));
}

signed main(){
	memset(t[0],0x3f,sizeof t[0]);
	memset(t[1],128,sizeof t[1]);
	scanf("%lld%s",&n,s);
	flag=(s[0]!='E');
	for(int i=1;i<=n;i++){
		int x,y,l,r;
		scanf("%s%lld%lld",s,&x,&y);
		if(flag)x=decode(x),y=decode(y);
		if(s[0]=='A')mdf(1,1,n,++T,(Comp){x,y});
		else{
			scanf("%lld%lld",&l,&r);
			if(flag)l=decode(l),r=decode(r);
			if(y==0)printf("%lld\n",ans=x*qry1(1,1,n,l,r,x>0));
			else printf("%lld\n",ans=qry(1,1,n,l,r,x,y,y>0));
		}
	}
	return 0;
} 
```
