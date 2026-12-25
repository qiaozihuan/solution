### 思路

将询问排序，发现不管怎么做操作仍然是单调的，于是 $L,R$ 的限制相当于前缀或后缀覆盖，注意到每个操作都可以写成矩乘的形式，于是可以直接把询问挂到线段树上维护矩阵即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
// #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin)),p1==p2?EOF:*p1++)
// char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[100010],ans[100010],id[100010],L,R;struct Q{char op;int v;}q[100010];
struct Matrix{
	int m[3][3];Matrix(){memset(m,0,sizeof(m));}int*operator[](int x){return m[x];}
	friend Matrix operator*(Matrix a,Matrix b){Matrix c;for(int i=0;i<3;i++) for(int j=0;j<3;j++) for(int k=0;k<3;k++) c[i][j]+=a[i][k]*b[k][j];return c;}
}M;struct seg{int l,r,flg;Matrix mi,mx,tag;}t[400010];
#define lson now<<1
#define rson now<<1|1
void build(int now,int l,int r){
	t[now]={l,r};if(l==r){t[now].mi[0][0]=t[now].mi[0][1]=a[id[l]];t[now].mi[0][2]=t[now].flg=1;t[now].mx=t[now].mi;return ;}
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);t[now].mi=t[lson].mi;t[now].mx=t[rson].mx;
}
void puttag(int now,Matrix v){t[now].mi=t[now].mi*v;t[now].mx=t[now].mx*v;t[now].tag=!t[now].flg?v:t[now].tag*v;t[now].flg=1;}
void pushdown(int now){if(!t[now].flg) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].flg=0;t[now].tag=Matrix();}
void modify(int now,int l,int r,Matrix v){
	if(l<=t[now].l&&t[now].r<=r){puttag(now,v);return ;}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);t[now].mi=t[lson].mi;t[now].mx=t[rson].mx;
}
int query(int now,int x){
	if(t[now].l==t[now].r) return t[now].mi[0][0];
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(x<=mid) return query(lson,x);else return query(rson,x);
}
int findL(int now,int v){
	if(t[now].mi[0][0]>=v) return 0;if(t[now].l==t[now].r) return t[now].l;
	pushdown(now);int mid=(t[now].l+t[now].r)>>1,res=findL(rson,v);if(!res) res=findL(lson,v);return res;
}
int findR(int now,int v){
	if(t[now].mx[0][0]<=v) return 0;if(t[now].l==t[now].r) return t[now].l;
	pushdown(now);int mid=(t[now].l+t[now].r)>>1,res=findR(lson,v);if(!res) res=findR(rson,v);return res;
}
void updL(){
	int pos=findL(1,L);
	if(pos){
		M[0][0]=M[0][1]=M[0][2]=M[1][0]=M[1][2]=M[2][1]=0;M[1][1]=M[2][2]=1;M[2][0]=L;
		modify(1,1,pos,M);
	}
}
void updR(){
	int pos=findR(1,R);
	if(pos){
		M[0][0]=M[0][1]=M[0][2]=M[1][0]=M[1][2]=M[2][1]=0;M[1][1]=M[2][2]=1;M[2][0]=R;
		modify(1,pos,m,M);
	}
}
signed main(){
	n=read();L=read();R=read();for(int i=1;i<=n;i++){cin>>q[i].op;q[i].v=read();}m=read();for(int i=1;i<=m;i++) a[i]=read(),id[i]=i;sort(id+1,id+1+m,[&](int i,int j){return a[i]<a[j];});
	build(1,1,m);for(int i=1;i<=n;i++){
		char op=q[i].op;int v=q[i].v;
		if(op=='+'){
			M[0][0]=M[1][1]=M[2][2]=1;M[0][1]=M[0][2]=M[1][0]=M[1][2]=M[2][1]=0;M[2][0]=v;
			modify(1,1,m,M);
		}else if(op=='-'){
			M[0][0]=M[1][1]=M[2][2]=1;M[0][1]=M[0][2]=M[1][0]=M[1][2]=M[2][1]=0;M[2][0]=-v;
			modify(1,1,m,M);
		}else if(op=='*'){
			M[0][0]=v;M[1][1]=M[2][2]=1;M[0][1]=M[0][2]=M[1][0]=M[1][2]=M[2][0]=M[2][1]=0;
			modify(1,1,m,M);
		}else{
			M[0][0]=M[1][1]=M[2][2]=1;M[0][1]=M[0][2]=M[1][2]=M[2][0]=M[2][1]=0;M[1][0]=v;
			modify(1,1,m,M);
		}updL();updR();
	}for(int i=1;i<=m;i++) ans[id[i]]=query(1,i);for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
