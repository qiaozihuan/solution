ddp 简单题，但是特别坑，特别难调。

首先考虑弱化版，就是不考虑插入，只用输出一次答案。

显然是一个 DP。

因为规定了顺序：通常-后期-增强-通常（每段为可空），所以对于每段燃料：

$a$：一单位燃料的通常值。

$b$：一单位燃料的后期值。

$c$：一单位燃料的增强值。

$x$：燃料数量。

因为每段燃料的 $a,b,c$ 不变，因此每段燃料决策相同。

我们有 dp 方程：

$$dp_{i,j}=\max_{k≤j}dp_{i-1,k}+a_i/b_i/c_i\times x_i$$

其中，$a$ 对应 $j=1$ 和 $4$，$b$ 对应 $2$，$c$ 对应 $3$。

然后我们发现题目是动态的，如果每次都暴力 DP，肯定会寄。

于是我们用广义矩阵乘法来进行 DP 操作，然后利用平衡树来维护矩阵乘法的变化。

值得注意点是，在插入燃料时，可能要分离整段，因此与正常的文艺平衡树不太一样。

正好 $100$ 行，不愧是我。
```cpp
#include<cstdio>
#include<algorithm>
#include<cstring>
#define N 414514
#define int long long
using namespace std;
int seed,md=19260817;
void _srand(int x){seed=x;}
int _rand(){seed=((seed*7%md)+13)%md;}
int n,rt;
struct matrix{
	int m[4][4];
	matrix(){memset(m,-0x3f,sizeof(m));}
	void set(int a,int b,int c,int x){
		memset(m,-0x3f,sizeof(m));
		m[0][0]=a*x;
		m[0][1]=m[1][1]=b*x;
		m[0][2]=m[1][2]=m[2][2]=c*x;
		m[0][3]=m[1][3]=m[2][3]=m[3][3]=a*x;
	}
	matrix operator*(const matrix &a)const{
		matrix res;
		for(int i=0;i<4;i++){
			for(int j=0;j<4;j++){
				for(int k=0;k<4;k++){
					res.m[i][j]=max(res.m[i][j],m[i][k]+a.m[k][j]);
				}
			}
		}
		return res;
	}
	int ans(){
		int res=-2147483647;
		for(int i=0;i<4;i++){
			for(int j=0;j<4;j++)res=max(res,m[i][j]);
		} 
		return res;
	}
}; 
struct fhqtreap{
	int ch[N][2],rnd[N],siz[N],len[N],tot;
	int a[N],b[N],c[N];
	matrix val[N],sum[N];
	#define lc ch[x][0]
	#define rc ch[x][1]
	int newnode(int aa,int bb,int cc,int xx){
		int x=++tot;
		a[x]=aa,b[x]=bb,c[x]=cc;
		rnd[x]=_rand();
		len[x]=siz[x]=xx;
		val[x].set(aa,bb,cc,xx);
		sum[x]=val[x];
		return x;
	}
	int pushup(int x){
		val[x].set(a[x],b[x],c[x],len[x]);
		siz[x]=siz[lc]+siz[rc]+len[x];
		sum[x]=val[x];
		if(lc)sum[x]=sum[lc]*sum[x];
		if(rc)sum[x]=sum[x]*sum[rc];
		return x;
	}
	int merge(int x,int y){
		if(!x||!y)return x+y;
		if(rnd[x]<rnd[y]){rc=merge(rc,y);return pushup(x);}
		else{ch[y][0]=merge(x,ch[y][0]);return pushup(y);}
	}
	int split_k(int x,int k){
		if(k>=len[x])return x;
		int nd=newnode(a[x],b[x],c[x],len[x]-k);
		len[x]=k;
		rc=merge(nd,rc);
		return pushup(x);
	}
	void split(int p,int k,int &x,int &y){
		if(!p)return void(x=y=0);
		if(siz[ch[p][0]]>=k)split(ch[y=p][0],k,x,ch[p][0]);
		else{
			split_k(p,k-siz[ch[p][0]]);
			split(ch[x=p][1],k-siz[ch[p][0]]-len[p],ch[p][1],y);
		}
		pushup(p);
	}
}t;
signed main(){
	_srand(114514);
	scanf("%lld",&n);
	int la=0;
	for(int i=1;i<=n;i++){
		int p,a,b,c,x;
		int o,h;
		scanf("%lld%lld%lld%lld%lld",&p,&a,&b,&c,&x);
		t.split(rt,p,o,h);
		rt=t.merge(o,t.merge(t.newnode(a,b,c,x),h));
		int ans=t.sum[rt].ans();
		printf("%lld\n",ans-la);
		la=ans;
	}
	return 0;
}
```
