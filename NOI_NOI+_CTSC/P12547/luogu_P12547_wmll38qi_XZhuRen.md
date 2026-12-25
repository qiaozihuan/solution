没脑子选手使用矩阵方法，人傻常数大。

贪心为显然，即从 $i=l\to r$，若前缀和 $sm+a_i\ge 0$ 即选择 $a_i$，并记录这一过程中最大值 $mx$，由于要求后缀和始终非负，则答案为 $2\times \sum_{i=l}^{i=r}[a_i=1]-mx$。

记录答案向量 $\begin{bmatrix}0 &sm&mx\end{bmatrix}$，则转移矩阵为：

$$\begin{bmatrix}0&0&0\\-\infty&a_i&a_i\\-\infty&-\infty&0\end{bmatrix}$$

每次修改重构矩阵即可，初始向量为 $\begin{bmatrix}0 &0&0\end{bmatrix}$。

线段树维护即可，树状数组维护区间 $1$ 个数。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf=1e9+7;
const int N=5e5+5;
const int M=2e6+5;
const int ML=3;
int a[N];
int n,q;
struct mat{
	int c[ML][ML];
	void init(){
		for(int i=0;i<ML;i++)
		for(int j=0;j<ML;j++)
			c[i][j]=-inf;
	}
	friend mat operator *(const mat &x,const mat&y){
		mat c;
		for(int i=0;i<ML;i++)
		for(int j=0;j<ML;j++){
			c.c[i][j]=-inf;
			for(int k=0;k<ML;k++)
				c.c[i][j]=max(c.c[i][j],x.c[i][k]+y.c[k][j]);
		}
		return c;
	}
};
mat getmat(int x){
	mat G;
	G.c[0][0]=0,G.c[0][1]=0,G.c[0][2]=0;
	G.c[1][0]=-inf,G.c[1][1]=x,G.c[1][2]=x;
	G.c[2][0]=-inf,G.c[2][1]=-inf,G.c[2][2]=0;
	return G;
}
namespace SGT{
#define ls (o<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
	int L[M],R[M];
	mat tr[M];
	void pushup(int o){tr[o]=tr[ls]*tr[rs];}
	void build(int o,int l,int r){
		L[o]=l,R[o]=r;
		if(l==r){tr[o]=getmat(a[l]);return;}
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(o);
	}
	void refresh(int o,int pos){
		int l=L[o],r=R[o];
		if(l==r){tr[o]=getmat(a[l]);return;}
		refresh(pos<=mid?ls:rs,pos);
		pushup(o);
	}
	mat res;
	void getans(int o,int lt,int rt){
		int l=L[o],r=R[o];
		if(l>=lt&&r<=rt)return void(res=res*tr[o]);
		if(lt<=mid)getans(ls,lt,rt);
		if(rt> mid)getans(rs,lt,rt);
	}
	int qry(int l,int r){
		res.init();
		res.c[0][0]=res.c[0][1]=res.c[0][2]=0;
		getans(1,l,r);
		return res.c[0][2];
	}
#undef ls
#undef rs
#undef mid
}
namespace BIT{
	#define lowbit(x) (x&-x)
	int bit[N];
	void add(int x,int y){for(;x<=n;x+=lowbit(x))bit[x]+=y;}
	int qry(int x){int res=0;for(;x>0;x-=lowbit(x))res+=bit[x];return res;}
	int qr(int l,int r){return qry(r)-qry(l-1);}
}
void init(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		if(a[i]==1)BIT::add(i,1);
	}
	SGT::build(1,1,n);
}
void work(){
	int x,y;
	int op;
	while(q--){
		scanf("%d%d",&op,&x);
		if(op==1){
			a[x]=-a[x];
			if(a[x]==1)BIT::add(x,1);
			else BIT::add(x,-1);
			SGT::refresh(1,x);
		}
		if(op==2){
			scanf("%d",&y);
			int Ans=2*BIT::qr(x,y)-SGT::qry(x,y);
			printf("%d\n",Ans);
		}
	}
}
int main(){
	init();
	work();
	return 0;
}
```
