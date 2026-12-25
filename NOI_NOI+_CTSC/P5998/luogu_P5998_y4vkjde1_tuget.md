似乎没人写 K-D Tree 的做法，来水一篇题解。

看到题目后显然想到用一个数据结构快速找出与当前矩形有交的矩形，删除后更新当前矩形，并再一次查找，若某一次查找未找到符合要求的矩形，就 break，这么做均摊下来相当于 $O(nF(n))$，$F(n)$ 即该数据结构单次的修改和查询的复杂度。

我们考虑用 K-D Tree。我们以矩形左下角为 K-D Tree 的关键点建树，因为插入前会先删除有交的矩形，所以所有矩形不交，这么做等同于原来的对点取中位数。插入用二进制分组来优化，详见 oi-wiki。删除直接打标记即可。

为了保证复杂度，当当前子树的矩形的并被查询矩形包含时，另外写一个 clear 函数，把子树内的所有点标记为删除，然后断开父边。

一个剪枝，当一棵子树中所有点被完全删除时，把这棵子树连向父亲的边断掉。

代码:

```
#include<bits/stdc++.h>
using namespace std;
#define maxn 100005
#define ll long long
#define frp freopen
#define fio(in,out) frp(in,"r",stdin),frp(out,"w",stdout)
char B[1<<19 | 5],*P,*G;
#define gc() ((P==G && (G=(P=B)+fread(B,1,1<<19,stdin)),P==G)?EOF:*P++)
inline void bug(){cout<<endl;}
template<typename TS,typename ... T>
inline void bug(TS p,T ... x){cout<<p<<" ";bug(x...);}
template<class T=int>
inline T read()
{
	T res=0,f=1;char c;
	for(;(c=gc())<'0' || c>'9';c=='-'?f=-f:0);
	while(c>='0' && c<='9')res=(res<<3)+(res<<1)+(c^48),c=gc();
	return res*f;
}
void write(int x)
{
	if(x==0){putchar('0');return;}
	short st[15],top=0;
	do st[top++]=x%10,x/=10;while(x);
	while(top)putchar(st[--top]+'0');
}
int n,m,ls[maxn],rs[maxn],rt[32],cnt,b[maxn],lg[maxn];
bool is,del[maxn],f[maxn];
struct rect{
	int x1,x2,y1,y2,i;
	rect operator+(const rect &b)const{
		return {min(x1,b.x1),max(x2,b.x2),min(y1,b.y1),max(y2,b.y2),i};
	}
}a[maxn],c[maxn];
bool chk(rect &a,rect &b)
{
	rect c={max(a.x1,b.x1),min(a.x2,b.x2),max(a.y1,b.y1),min(a.y2,b.y2),0};
	return (c.x2-c.x1>0)&&(c.y2-c.y1>0);
}
bool cmp(rect a,rect b)
{
	if(a.x1^b.x1)return a.x1<b.x1;
	if(a.x2^b.x2)return a.x2<b.x2;
	return a.y1==b.y1?a.y2<b.y2:a.y1<b.y1;
}
bool in(rect &a, rect &b){
	return a.x1<=b.x1&&a.x2>=b.x2&&a.y1<=b.y1&&b.y2<=a.y2;
}
int build(int l,int r,int fl)
{
	int mid=l+r>>1,x;
	if(fl)nth_element(b+l,b+mid,b+r+1,[](int x,int y){return a[x].x2<a[y].x2;});
	else nth_element(b+l,b+mid,b+r+1,[](int x,int y){return a[x].y2<a[y].y2;});
	c[x=b[mid]]=a[x];
	if(l<mid)ls[x]=build(l,mid-1,1^fl);
	if(mid<r)rs[x]=build(mid+1,r,1^fl);
	if(ls[x])c[x]=c[x]+c[ls[x]];
	if(rs[x])c[x]=c[x]+c[rs[x]];
	return x;
}
void clear(int x)
{
	del[x]=1;
	if(ls[x])clear(ls[x]);
	if(rs[x])clear(rs[x]);
}
void work(int &x,int nw)
{	
	if(in(a[nw],c[x]))clear(x),x=0;
	if(del[x]==0&&chk(a[x],a[nw]))
		f[x]=del[x]=1,a[nw]=a[nw]+a[x],is=1;
	if(ls[x]&&chk(c[ls[x]],a[nw]))work(ls[x],nw);
	if(rs[x]&&chk(c[rs[x]],a[nw]))work(rs[x],nw);
	if(rs[x])f[x]&=f[rs[x]];if(ls[x])f[x]&=f[ls[x]];
	if(f[x])x=0;
}
void append(int &x)
{
	if(!x)return;
	if(!del[x])b[++cnt]=x;f[x]=0;
	append(ls[x]),append(rs[x]);
	x=0;
}
mt19937 rnd((unsigned ll)(new char));
int main()
{
	int i,j;
	//fio("ans.in","ans.out");
	m=n=read();
	for(i=1;i<=n;++i)a[i]={read(),read(),read(),read()};
	shuffle(a+1,a+n+1,rnd);
	for(i=1;i<=n;++i)a[i].i=i;
	lg[0]=-1,f[0]=1;
	for(i=1;i<=n;++i){
		is=1;lg[i]=lg[i>>1]+1;
		while(is)
			for(is=j=0;j<=lg[i];++j)work(rt[j],i);
		b[cnt=1]=i;
		for(j=0;;++j){
			if(!rt[j]){rt[j]=build(1,cnt,1);break;}
			else append(rt[j]);
		}
	}
	for(i=1;i<=n;++i)if(del[i])a[i].x1=1e9,--m;
	sort(a+1,a+n+1,cmp);
	write(m),putchar('\n');
	for(i=1;i<=m;++i)
		write(a[i].x1),putchar(' '),
		write(a[i].x2),putchar(' '),
		write(a[i].y1),putchar(' '),
		write(a[i].y2),putchar('\n');
	return 0;
}
```
