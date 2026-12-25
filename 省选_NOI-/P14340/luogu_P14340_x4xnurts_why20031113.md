cdq 分治板子题。

发现能过需要满足 $S_i\geq X_j,T_i\geq Y_j,S_i+T_i\geq Z_j$，将询问离线，$op$ 记录类型，把学生的 $op$ 设为 $1$，老师的要求的 $op$ 设为 $2$，然后扔一块跑 cdq 分治就好。

```
#include<bits/stdc++.h>
#define lb(x) x&-x
using namespace std;
const int N=2e5+10;
int n,m,ans[N],b[N],siz,t[N];
struct ask{
	int a,b,c,id,op;
}a[N],c[N];
inline int in(){
	int k=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9')
	{
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9') k=(k<<3)+(k<<1)+c-'0',c=getchar();
	return k*f;
}
inline bool cmpa(ask a,ask b){
	return a.a==b.a?a.op<b.op:a.a>b.a;
}
void add(int x,int v){
	for(;x<=siz;x+=lb(x))
	t[x]+=v;
}
int query(int x){
	int res=0;
	for(;x;x-=lb(x))
	res+=t[x];
	return res;
}
void cdq(int l,int r){
	if(l==r) return;
	int mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	int j=l,now=l;
	for(int i=mid+1;i<=r;i++)
	{
		while(j<=mid&&a[j].b>=a[i].b)
		{
			if(a[j].op==1)
			add(a[j].c,1);
			c[now++]=a[j++];
		}
		if(a[i].op==2)
		ans[a[i].id]+=query(siz)-query(a[i].c-1);
		c[now++]=a[i];
	}
	for(int i=l;i<j;i++)
	if(a[i].op==1)
	add(a[i].c,-1);
	while(j<=mid)
	c[now++]=a[j++];
	for(int i=l;i<=r;i++)
	a[i]=c[i];
	return;
}
signed main(){
	// freopen("1.in","r",stdin);freopen("1.out","w",stdout);
	n=in(),m=in();
	for(int i=1;i<=n;i++)
	{
		a[i].a=in(),a[i].b=in(),a[i].c=a[i].a+a[i].b,a[i].op=1;
		b[++siz]=a[i].c;
	}
	for(int i=1;i<=m;i++)
	{
		a[i+n].a=in(),a[i+n].b=in(),a[i+n].c=in(),a[i+n].id=i,a[i+n].op=2;
		b[++siz]=a[i+n].c;
	}
	sort(b+1,b+siz+1);
	siz=unique(b+1,b+siz+1)-b-1;
	for(int i=1;i<=n+m;i++)
	a[i].c=lower_bound(b+1,b+siz+1,a[i].c)-b;
	sort(a+1,a+n+m+1,cmpa);
	cdq(1,n+m);
	for(int i=1;i<=m;i++)
	printf("%d\n",ans[i]);
	return 0;
}
///////////////////////////////////////////////////
//                      ♪♪♪                      //
///////////////////////////////////////////////////
//つ ◕_◕ つ
//༼ つ ◕_◕ ༽つ
```
