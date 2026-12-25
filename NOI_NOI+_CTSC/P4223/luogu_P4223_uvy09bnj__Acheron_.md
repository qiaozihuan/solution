感觉是无聊题。

## 思路

考虑拆每对 $(i,j),1\le i<j\le n$ 的贡献。因为 $k$ 特别大，不难考虑矩阵快速幂。记 $A_k[x][y]$ 表示经过 $k$ 此变换后，$a_i$ 被换到了 $x$ 处，$a_j$ 被换到了 $y$ 处，贡献就是 $A_k[x][y]([x<y]\oplus [a_i>a_j])$。

然而这样转移矩阵是 $n^2\times n^2$ 的，复杂度完全炸了。

考虑以下，除了 $i,j$ 两个初始位置，其它位置都是完全一样的。因为若 $a_i,a_j$ 换到了出 $i,j$ 外的位置，那么换到每个位置的概率都是均等的。

于是，考虑矩阵 $A_k[0/1/2][0/1/2]$，其中 $0$ 表示在 $i$ 处，$1$ 表示在 $j$ 处，$2$ 表示在两个之外，总共有 $9$ 种状态，两种不合法，合法的总共有 $7$ 种。

然后分讨矩阵的值。

这个部分比较无聊，想要矩阵具体值的可以看代码。

## code

```cpp
#include<bits/stdc++.h>
#define lowbit(x) (x&-x)
#define int long long
using namespace std;
const int N=5e5+5;
const int mod=1e9+7;
const int inv2=5e8+4;
int n,m,q,k,x,y,s1,s2,ans,a[N],t1[N],t2[N];
struct matrix{
	int a[7][7];//(A,B) (B,A) (A,C) (C,A) (B,C) (C,B) (C,C)
	matrix (){memset(a,0,sizeof(a));}
	matrix operator *(matrix p){
		matrix ans;
		for(int i=0;i<7;i++) for(int j=0;j<7;j++) for(int k=0;k<7;k++) ans.a[i][j]=(ans.a[i][j]+a[i][k]*p.a[k][j]%mod)%mod;
		return ans;
	}
};
matrix p,res;
matrix qpow(matrix x,int y){
	matrix ans;
	for(int i=0;i<7;i++) ans.a[i][i]=1;
	while(y){
		if(y&1) ans=ans*x;
		x=x*x;
		y>>=1;
	}
	return ans;
}
int qpow(int x,int y){
	int ans=1;
	while(y){
		if(y&1) ans=ans*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return ans;
}
void init(){
	x=(n-2)*(n-3)/2%mod;
	y=(x+n-3)%mod;
	p.a[0][0]=x,p.a[0][1]=1,p.a[0][2]=n-2,p.a[0][5]=n-2;
	p.a[1][0]=1,p.a[1][1]=x,p.a[1][3]=n-2,p.a[1][4]=n-2;
	p.a[2][0]=1,p.a[2][2]=y,p.a[2][3]=1,p.a[2][4]=1,p.a[2][6]=n-3;
	p.a[3][1]=1,p.a[3][2]=1,p.a[3][3]=y,p.a[3][5]=1,p.a[3][6]=n-3;
	p.a[4][1]=1,p.a[4][2]=1,p.a[4][4]=y,p.a[4][5]=1,p.a[4][6]=n-3;
	p.a[5][0]=1,p.a[5][3]=1,p.a[5][4]=1,p.a[5][5]=y,p.a[5][6]=n-3;
	p.a[6][2]=1,p.a[6][3]=1,p.a[6][4]=1,p.a[6][5]=1,p.a[6][6]=(1+2*(n-4)+x)%mod;
}
void modify(int *t,int k,int v){
	for(int i=k;i<=n;i+=lowbit(i)) t[i]=(t[i]+v)%mod;
}
int query(int *t,int k){
	int s=0;
	for(int i=k;i>=1;i-=lowbit(i)) s=(s+t[i])%mod;
	return s;
}
signed main(){
	scanf("%lld%lld",&n,&k);
	init();
	for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
	res=qpow(p,k);
	m=qpow(n-2,mod-2);
	for(int i=n;i>=1;i--){
		s1=(query(t1,n)-query(t1,a[i])+mod)%mod;//数量 
		s2=(query(t2,n)-query(t2,a[i])+mod)%mod;//下标和 
		ans=(ans+res.a[0][1]*s1%mod)%mod;
		ans=(ans+res.a[0][2]*m%mod*(i-1)%mod*s1%mod)%mod;
		ans=(ans+res.a[0][3]*m%mod*(n-i-1)%mod*s1%mod)%mod;
		ans=(ans+res.a[0][4]*m%mod*(s2-2*s1%mod+mod)%mod)%mod;
		ans=(ans+res.a[0][5]*m%mod*(n*s1%mod-s2+mod)%mod)%mod;
		ans=(ans+res.a[0][6]*inv2%mod*s1%mod)%mod;
		s1=query(t1,a[i]-1);
		s2=query(t2,a[i]-1);
		ans=(ans+res.a[0][0]*s1%mod)%mod;
		ans=(ans+res.a[0][2]*m%mod*(n-i-1)%mod*s1%mod)%mod;
		ans=(ans+res.a[0][3]*m%mod*(i-1)%mod*s1%mod)%mod;
		ans=(ans+res.a[0][4]*m%mod*(n*s1%mod-s2+mod)%mod)%mod;
		ans=(ans+res.a[0][5]*m%mod*(s2-2*s1%mod+mod)%mod)%mod;
		ans=(ans+res.a[0][6]*inv2%mod*s1%mod)%mod;
		modify(t1,a[i],1);
		modify(t2,a[i],i);
	}
	printf("%lld",ans);
	return 0;
}
```
