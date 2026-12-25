笑话之不知道维护的是边双但是就是做出来了。

## 思路：
首先我们发现，加入边以后能变成环，要求 $u$ 和 $v$ 之间原本联通，这是充要。然后这个联盟的节点数就是 $u$ 到 $v$ 链上加上环啊什么的所有的点个数。

这个很容易想到形成环以后把环缩成一个点。发现用 LCT 之后这里只要拿并查集暴力把 splay 树上的点缩起来就可以了，因为每个点最多被缩起来 $1$ 次（并查集的根除外）。

然后每次访问父亲时就访问它父亲所在的并查集的父亲就好了，代码还好。
## 代码：

```cpp
#include<cstdio>
#include<algorithm>
using namespace std;
#define N 200005
inline int read(){
	int a=0,f=1;
	char c=getchar();
	while(c>'9'||c<'0'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		a=a*10+c-'0'; 
		c=getchar();
	}
	return a*f;
}
void wr(int x){
	if(x==0)return;
	wr(x/10);
	putchar(x%10+'0');
}
void pr(int x){
	if(x<0)putchar('-'),x=-x;
	if(x==0)
		putchar('0'),putchar('\n');
	else
		wr(x),putchar('\n');
}
int n,m,q;
struct node{
	int c[2],fa,s,w,tag;
}tr[N];
int f[N];
void pj1(int u){
	if(!u)return;
	swap(tr[u].c[0],tr[u].c[1]);
	tr[u].tag^=1;
}
int find(int x){
	if(f[x]==x)return x;
	return f[x]=find(f[x]);
}
int gf(int u){//get father(真正的)
	return tr[u].fa=find(tr[u].fa);
}
void pj(int u){
	if(tr[u].tag==0)return;
	int ls=tr[u].c[0],rs=tr[u].c[1];
	pj1(ls),pj1(rs);
	tr[u].tag=0;
}
void push(int u){
	int ls=tr[u].c[0],rs=tr[u].c[1];
	tr[u].s=tr[ls].s+tr[rs].s+tr[u].w;
}
bool pd(int u){
	int fa=gf(u);
	return !(tr[fa].c[0]==u||tr[fa].c[1]==u);
}
bool get(int u){
	return tr[gf(u)].c[1]==u;
}
void zg(int u){
	int fa=gf(u),ga=gf(fa);
	pj(fa),pj(u);
	bool k1=get(u),k2=get(fa);
	if(!pd(fa))tr[ga].c[k2]=u;
	tr[u].fa=ga,tr[fa].fa=u;
	tr[fa].c[k1]=tr[u].c[k1^1];
	tr[tr[fa].c[k1]].fa=fa;
	tr[u].c[k1^1]=fa;
	push(fa),push(u);
}
void splay(int u){
	int fa=gf(u);
	while(!pd(u)){
		if(!pd(fa))
			zg(get(u)==get(fa)?fa:u);
		zg(u),fa=gf(u);
	}
}
int as(int u){//·µ»ØsplayËùÔÚroot
	int la=0;
	while(u){
		splay(u),pj(u);
		tr[u].c[1]=la,push(u);
		la=u,u=gf(u);
	}
	return la;
}
void sr(int u){
	int k=as(u);
	splay(u);
	pj1(u);
}
int findrt(int u){
	int k=as(u);
	splay(u),pj(u);
	while(tr[u].c[0])
		u=tr[u].c[0],pj(u);
	splay(u);
	return u;
}
void cl(int u){//暴力加进并查集
	pj(u);
	int ls=tr[u].c[0],rs=tr[u].c[1];
	if(ls)f[ls]=f[u],cl(ls);
	if(rs)f[rs]=f[u],cl(rs);//小细节就是不能在前面不判lsrs有没有直接f[v]=f[u],会把0附上导致死循环
	tr[u].s=tr[ls].s+tr[rs].s+tr[u].w,tr[u].w=tr[u].s;
	tr[u].c[0]=tr[u].c[1]=0,tr[ls].s=tr[rs].s=0,tr[ls].fa=tr[rs].fa=0;//删掉这些点
}
int un(int u,int v){
	int k1=find(u),k2=find(v);
	sr(k1);
	if(findrt(k2)!=k1){//不连通
		tr[k1].fa=k2;
		return -1;
	}
	int k=as(k2);
	cl(k);
	return k;
}
int main(){
//	freopen("1.in","r",stdin);
//	 freopen("1.out","w",stdout);
	n=read(),m=read(),q=read();
	for(int i=1;i<=n;i++)f[i]=i,tr[i].w=tr[i].s=1;
	for(int i=1;i<=m;i++){
		int u=read(),v=read();
		int k=un(u,v);
	}
	for(int i=1;i<=q;i++){
		int u=read(),v=read();
		int k=un(u,v);
		if(k==-1){
			printf("No\n");
			continue;
		}
		pr(tr[k].w);
	}
	return 0;
}
```
