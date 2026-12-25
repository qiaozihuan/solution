一个有意思的 trick 值得积累。

设 $x_i=a_i-1$，则 $\prod\limits_{i=l}^r a_i=\prod\limits_{i=l}^r (x_i+1)$。

因为 $x_i$ 为偶数，所以答案式子中项数不超过 $19$。

放到线段树上维护，设 $f_i$ 表示选择 $i$ 个 $x$ 的答案。

- 合并两个区间。

$f_{rt,i}=\sum\limits_{j=0}^i f_{rt\times 2,j}\times f_{rt\times 2+1,i-j}$。

- 一个区间的数集体增加 $k$。

思考一下 $f_{rt,j}$ 能对 $f_{rt,i}(j\leq i)$ 产生什么贡献。

设区间长度为 $3$，$i=2,j=1$。

$(x_1+k)(x_2+k)+(x_2+k)(x_3+k)+(x_1+k)(x_3+k)=(x_1+x_2)\times k+(x_2+x_3)\times k+(x_1+x_3)\times k+3\times k^2$。

考虑组合意义，每一个 $j$ 能从区间长度减 $j$ 个数中选 $i-j$ 个数，这样就能对 $i$ 产生贡献。

设区间长度为 $len$。

$f_i=\sum\limits_{j=0}^i f_j\times C_{len-j}^{i-j}\times k^{i-j}$。

需要预处理组合数和 $k^{i-j}$。

将 int 改为 unsigned 可以减少取模次数。

```cpp
#include <bits/stdc++.h>
#define int unsigned int
using namespace std;
const int N=2e5+5;
const int M=20;
const int mod=(1<<20)-1;
int n,q,a[N],opt,l,r,x;
int c[N][22],ksm[(1<<20)+5][20];
struct node{
	int f[20],tag;
}tree[N<<2];
void down(int rt,int d,int l,int r){
	tree[rt].tag+=d;
	d&=mod;
	tree[rt].f[0]=1;
	for(int i=19;i>=1;i--){
		int tot=0;
		for(int j=0;j<=min(i,r-l+1);j++){
			tot+=c[r-l+1-j][i-j]*tree[rt].f[j]*ksm[d][i-j];
		}
		tree[rt].f[i]=tot;
	}
}
void pushdown(int rt,int l,int r){
	if(tree[rt].tag){
		int mid=l+r>>1;
		down(rt*2,tree[rt].tag,l,mid);
		down(rt*2+1,tree[rt].tag,mid+1,r);
		tree[rt].tag=0;
	}
}
void pushup(int *a,int b[],int c[]){
	for(int i=0;i<=19;i++){
		a[i]=0;
		for(int j=0;j<=i;j++){
			a[i]+=b[j]*c[i-j];
		}
	}
}
void update(int rt,int l,int r,int x,int y,int d){
	if(x<=l&&r<=y){
		down(rt,d,l,r);
		return;
	}
	pushdown(rt,l,r);
	int mid=l+r>>1;
	if(x<=mid)update(rt*2,l,mid,x,y,d);
	if(y>mid)update(rt*2+1,mid+1,r,x,y,d);
	pushup(tree[rt].f,tree[rt*2].f,tree[rt*2+1].f);
}
int query(int rt,int l,int r,int x,int y){
	if(x<=l&&r<=y){
		int res=0;
		for(int i=0;i<=19;i++)res+=tree[rt].f[i];
		return res;
	}
	int mid=l+r>>1,res=1;
	pushdown(rt,l,r);
	if(x<=mid)res*=query(rt*2,l,mid,x,y);
	if(y>mid)res*=query(rt*2+1,mid+1,r,x,y);
	return res;
}
void build(int rt,int l,int r){
	if(l==r){
		tree[rt].f[0]=1;
		tree[rt].f[1]=a[l];
		return;
	}
	int mid=l+r>>1;
	build(rt*2,l,mid);
	build(rt*2+1,mid+1,r);
	pushup(tree[rt].f,tree[rt*2].f,tree[rt*2+1].f);
}
inline int read(){
	int n=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		n=(n<<3)+(n<<1)+(c^48);
		c=getchar();
	}
	return n*f;
}     
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)write(x/10);
	putchar((x%10)^48);
	return;
}
signed main(){
	n=read(),q=read();
	c[0][0]=1;
	for(int i=1;i<=n;i++){
		c[i][0]=1;
		for(int j=1;j<=min(i,M);j++){
			c[i][j]=(c[i-1][j]+c[i-1][j-1]);
		}
	}
	for(int i=0;i<=mod;i++){
		ksm[i][0]=1;
		for(int j=1;j<=19;j++){
			ksm[i][j]=ksm[i][j-1]*i;
		}
	}
	for(int i=1;i<=n;i++)a[i]=read()-1;
	build(1,1,n);
	while(q--){
		opt=read(),l=read(),r=read();
		if(opt==1){
			x=read();
			update(1,1,n,l,r,x);
		}else{
			write(query(1,1,n,l,r)&mod);
			puts("");
		}
	}
	return 0;
}
```
