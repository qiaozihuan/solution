cdq 套 cdq。

前置芝士：[三维偏序](https://www.luogu.com.cn/problem/P3810)

首先你要会 cdq 分治，不会的去学。先按第一维排序，接下来对第二维进行 cdq。cdq 的关键在于左半边数对于右半边的贡献。先将左右分别排序，接下来使用双指针。每次枚举一个新的右半边的数，把左半边的指针不断右移使得第二维小于等于右边，把这些数的第三维塞进值域树状数组。然后对于这个右半边的数，所有第一维和第二维均小于等于它的数都在树状数组内了，只需一次查询前缀和即可累加答案。

反正代码挺直观的，看一下就懂了。
```cpp
#include<bits/stdc++.h>
#define int long long
#define lowbit(x) x&(-x)
using namespace std;
struct node{
	int a,b,c,cnt,ans;
}a[100010],b[100010];
bool cmp2(node x,node y){
	if(x.b!=y.b)return x.b<y.b;
	return x.c<y.c;
}
bool cmp(node x,node y){
	if(x.a!=y.a)return x.a<y.a;
	return cmp2(x,y);
}
int n,k,nn,t[200010],ans[100010];
void add(int x,int k){
	for(;x<=200000;x+=lowbit(x))t[x]+=k;
}
int ask(int x){
	int s=0;
	for(;x;x-=lowbit(x))s+=t[x];
	return s;
}
void cdq(int l,int r){
	if(l==r)return;
	int mid=(l+r)>>1;
	cdq(l,mid);cdq(mid+1,r);
	sort(a+l,a+mid+1,cmp2);sort(a+mid+1,a+r+1,cmp2);
	int i=l,j=mid+1;
	for(;j<=r;j++){
		while(i<=mid&&a[i].b<=a[j].b)add(a[i].c,a[i].cnt),i++;
		a[j].ans+=ask(a[j].c);
	}
	for(int x=l;x<i;x++)add(a[x].c,-a[x].cnt);
}
signed main()
{
	ios::sync_with_stdio(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>b[i].a>>b[i].b>>b[i].c;
	sort(b+1,b+n+1,cmp);
	int cnt=0;
	for(int i=1;i<=n;i++){
		++cnt;
		if(b[i].a!=b[i+1].a||b[i].b!=b[i+1].b||b[i].c!=b[i+1].c){
			a[++nn]=b[i];a[nn].cnt=cnt;
			cnt=0;
		}
	}
	cdq(1,nn);
	for(int i=1;i<=nn;i++)ans[a[i].ans+a[i].cnt-1]+=a[i].cnt;
	for(int i=0;i<n;i++)cout<<ans[i]<<"\n";
}
```
回归本题。多了一维，多了询问，怎么办？没事，再套一层 cdq。第三维和第四维先倒序，这样就变成普通的四维偏序了。对于询问，当成矩形一起做即可。外层 cdq 处理第二维，用 flag 记录当前矩阵是否在左半边。内层 cdq 类似三维偏序，只不过在加入矩形的时候要判一下是否不为询问，且 flag 是否为 0（不然没法偏序右半边）。查询时判一下是否为询问，且 flag 是否为 0（不然没法被左半边偏序）。

代码差不多。注意 cdq 时最好用归并排序，卡一点常数。
```cpp
#include<bits/stdc++.h>
#define lowbit(x) x&(-x)
char buf[1<<25],*p1,*p2;
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf,1,1<<20,stdin), p1 == p2) ? 0 : *p1++)
using namespace std;
struct node{
	int a,b,c,d,id;
	bool flag,type;
}a[800010];
inline bool cmp(node x,node y){
	if(x.a!=y.a)return x.a<y.a;
	if(x.b!=y.b)return x.b<y.b;
	if(x.c!=y.c)return x.c<y.c;
	return x.d<y.d;
}
inline bool cmp2(node x,node y){
	if(x.b!=y.b)return x.b<y.b;
	if(x.c!=y.c)return x.c<y.c;
	return x.d<y.d;
}
inline bool cmp3(node x,node y){
	if(x.c!=y.c)return x.c<y.c;
	return x.d<y.d;
}
int n,m,nn,t[800010],ans[400010],b[800010],tt;
inline void add(int x,int k){
	for(;x<=tt;x+=lowbit(x))t[x]+=k;
}
inline int ask(int x){
	int s=0;
	for(;x;x-=lowbit(x))s+=t[x];
	return s;
}
inline void clr(int x){
	for(;x<=tt;x+=lowbit(x))t[x]=0;
}
inline void cdq2(int l,int r){
	if(l==r)return;
	int mid=(l+r)>>1;
	cdq2(l,mid);cdq2(mid+1,r);
	int i=l,j=mid+1;
	for(;j<=r;j++){
		while(i<=mid&&a[i].c<=a[j].c){
			if(!a[i].flag&&!a[i].type)add(a[i].d,1);
			i++;
		}
		if(a[j].flag&&a[j].type)ans[a[j].id]+=ask(a[j].d);
	}
	for(int x=l;x<i;x++)if(!a[x].flag&&!a[x].type)clr(a[x].d);
	inplace_merge(a+l,a+mid+1,a+r+1,cmp3);
	//sort(a+l,a+r+1,cmp3);
}
inline int read(){
    int x=0,f=1;
    char c=gc();
    while(c<'0'||c>'9'){
    	c=gc();
	}
	while(c>='0'&&c<='9'){
    	x=x*10+c-'0';
		c=gc();
    }
    return x*f;
}
inline void write(int x){
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
inline void cdq(int l,int r){
	if(l==r)return;
	int mid=(l+r)>>1;
	cdq(l,mid);cdq(mid+1,r);
	for(int i=l;i<=mid;i++)a[i].flag=0;
	for(int i=mid+1;i<=r;i++)a[i].flag=1;
	sort(a+l,a+r+1,cmp2);
	cdq2(l,r);
}
signed main()
{
	n=read(),m=read();
	for(int i=1;i<=n;i++){
		a[i].a=read(),a[i].b=read(),a[i].c=-read(),a[i].d=read();
		b[i]=-a[i].d;a[i].type=0;
	}
	for(int i=n+1;i<=n+m;i++){
		a[i].a=read(),a[i].b=read(),a[i].c=-read(),a[i].d=read();
		b[i]=-a[i].d;a[i].type=1;a[i].id=i-n;
	}
	sort(b+1,b+n+m+1);tt=unique(b+1,b+n+m+1)-(b+1);
	for(int i=1;i<=n+m;i++)a[i].d=lower_bound(b+1,b+tt+1,-a[i].d)-b;
	sort(a+1,a+n+m+1,cmp);
	cdq(1,n+m);
	for(int i=1;i<=m;i++)write(ans[i]),puts("");
}
```
