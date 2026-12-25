首先我们发现 $2$ 操作没用，我们只需要将 $s,t$ 用 $1$ 操作消完然后判断是否相等，显然可以用栈 $O(nq)$ 来做，但是还不够优秀，我们考虑使用哈希。

我们需要找到一个运算使得自己和自己运算为单位元，满足结合律但是**不满足**交换律，我们发现这和矩阵乘法很相似，我们只需要构造矩阵 $
\begin{bmatrix}
a_x & \frac{1-{a_x}^2}{b_x} \\
b_x & -a_x
\end{bmatrix}
$ 就可以满足上述性质，其中 $a,b$ 是随机的，然后利用线段树维护矩阵即可，记得加个模数哈希。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	char c=getchar();
	int ans=0,f=1;
	while(c<48||c>57) (c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
const int N=5e5+10,mod=998244353;
inline void add(int &x,int y){x=(x+y)%mod;}
struct node{
	int a[2][2];
	inline void init(){memset(a,0,sizeof(a));}
	node operator *(const node &x) const{
		node c;c.init();
		add(c.a[0][0],1ll*a[0][0]*x.a[0][0]%mod);
		add(c.a[0][1],1ll*a[0][0]*x.a[0][1]%mod);
		add(c.a[0][0],1ll*a[0][1]*x.a[1][0]%mod);
		add(c.a[0][1],1ll*a[0][1]*x.a[1][1]%mod);
		add(c.a[1][0],1ll*a[1][0]*x.a[0][0]%mod);
		add(c.a[1][1],1ll*a[1][0]*x.a[0][1]%mod);
		add(c.a[1][0],1ll*a[1][1]*x.a[1][0]%mod);
		add(c.a[1][1],1ll*a[1][1]*x.a[1][1]%mod);
		return c;
	}
	bool operator ==(const node &x) const{return (a[0][0]==x.a[0][0]&&a[0][1]==x.a[0][1]&&a[1][0]==x.a[1][0]&&a[1][1]==x.a[1][1]);}
}t[2][N<<2];
int n,m,a[N],b[N];
int ra[N],rb[N];
mt19937 randd(time(0));
#define lc k<<1
#define rc k<<1|1
void exgcd(int a,int b,int &x,int &y){if (b==0) x=1,y=0;else exgcd(b,a%b,y,x),y-=a/b*x;}
inline int inv(int a){int x,y;exgcd(a,mod,x,y);return (x%mod+mod)%mod;}
inline node get(int a,int b){node tmp={a,(1-1ll*a*a%mod+mod)*inv(b)%mod,b,mod-a};return tmp;}
void build(int k,int l,int r){
	if (l==r){t[0][k]=get(ra[a[l]],rb[a[l]]),t[1][k]=get(ra[b[l]],rb[b[l]]);return ;}
	int mid=l+r>>1;
	build(lc,l,mid),build(rc,mid+1,r);
	t[0][k]=t[0][lc]*t[0][rc],t[1][k]=t[1][lc]*t[1][rc];
}
void change(int op,int k,int l,int r,int x,node p){
	if (l==r){t[op][k]=p;return ;}
	int mid=l+r>>1;
	if (x<=mid) change(op,lc,l,mid,x,p);else change(op,rc,mid+1,r,x,p);
	t[op][k]=t[op][lc]*t[op][rc];
}
node ask(int op,int k,int l,int r,int l1,int r1){
	if (l1<=l&&r1>=r) return t[op][k];
	int mid=l+r>>1;node ans={1,0,0,1};
	if (l1<=mid) ans=ans*ask(op,lc,l,mid,l1,r1);if (r1>mid) ans=ans*ask(op,rc,mid+1,r,l1,r1);
	return ans;
}
main(){
	n=read(),m=read();
	for (int i=1;i<=n;i++) a[i]=read();
	for (int i=1;i<=n;i++) b[i]=read();
	for (int i=0;i<N;i++) ra[i]=randd()%mod,rb[i]=randd()%mod;
	build(1,1,n);
	for (int i=1;i<=n;i++) change(0,1,1,n,i,get(ra[a[i]],rb[a[i]])),change(1,1,1,n,i,get(ra[b[i]],rb[b[i]]));
	while(m--){
		int op=read();
		if (op==1){
			int l1=read(),r1=read(),l2=read(),r2=read();
			puts(ask(0,1,1,n,l1,r1)==ask(1,1,1,n,l2,r2)?"Yes":"No");
		}
		else if (op==2){
			int x=read(),y=read();
			change(0,1,1,n,x,get(ra[y],rb[y]));a[x]=y;
		}
		else{
			int x=read(),y=read();
			change(1,1,1,n,x,get(ra[y],rb[y]));b[x]=y;
		}
	}
	return 0;
}
```
