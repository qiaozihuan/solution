考虑状压。

$dp_{i,s}$ 表示某一列的第 i 行，状态为 S 的方案数。

我们的操作是，在 S 的状态下，去填 $1\times1$ 或 $2\times1$ 是的矩形。

为了方便理解，先立个棍图,以 $S=(01011000)_{2}$。


:::info[图例]
![图例](https://cdn.luogu.com.cn/upload/image_hosting/gr1mhhwj.png)
:::

红色区域就是 $1$，也就是前一列，填了 $1\times2$ 的矩形所导致的。

举两个例子来分类讨论。
:::info[讨论]
讨论 $1$ :目光看向 $3$ 和 $7$。
>$3$ 的前面有障碍 $2$ ,啥也填不了,那就只能继承前行的方案数。\
>$7$ 的前面的前面有障碍 $5$ ,只能填 $1\times1$ ,和继承没区别。\
> 综上所述,当前面两格内有 $1$ ,就直接继承。

讨论 $2$ :目光看向 $8$。
>既然 $1\times1$ 和 $2\times1$ 矩形都可以填,那就合并呗。\
>综上所述,当前面两格没有 $1$ ,就加上前两格方案。
```
	for(int i=0;i<=(1<<n)-1;++i){
		f[0][i]=f[1][i]=1;
		for(int j=2;j<=n;++j){
			if((i>>(j-1))&1||(i>>(j-2))&1){
				f[j][i]=f[j-1][i];
			}else{
				f[j][i]=(f[j-1][i]+f[j-2][i])%Mod;
			}
		}	
	}
```
:::
直接做是 $O(m2^{2n})$，显然无法通过，考虑矩阵加速。

矩阵 $A_{i,j}$ 的转移系数是 $f_{n,i|j}$，这里 $i$ 和 $j$ 不能有重，因为同一块地不能同时放两块。
:::info[初始化]
```
state.n=state.m=(1<<n);
for(int i=0;i<=(1<<n)-1;++i){
	for(int j=0;j<=(1<<n)-1;++j){
		if(i&j)continue;
		state.a[i][j]=f[n][i|j];		
	}
}
```
:::
对矩阵 $A$ 做快速幂 $m$ 后, $A_{0,0}$ 即为答案，输出即可。
:::info[tip]  
在写矩阵乘法的时候，注意把中间项放在中间，这样可以显著优化时间。
  如过你 $TLE70pts$ ,那大概率是这个问题。
```
	Matrix operator*(const Matrix& b){
		Matrix c;
		c.n=n,c.m=b.m;
		c.clear();
		for(int i=0;i<=n-1;++i){
			for(int j=0;j<=m-1;++j){
				for(int k=0;k<=b.m-1;++k){
					c.a[i][k]+=a[i][j]*b.a[j][k];//中间项 j
					c.a[i][k]%=Mod;
				}
			}
		}
		return c;
	}
```
:::
:::success[AC code]
```
#include<bits/stdc++.h>
#define Mod 1000000000
#define ll long long
#define N 9

const ll INF=1e18;
using namespace std;
ll read(){
	ll x=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}
	return x*f;
}
ll n,m;
ll f[N][1<<N];
struct Matrix{
	ll n,m,a[1<<N][1<<N];
	Matrix operator*(const Matrix& b){
		Matrix c;
		c.n=n,c.m=b.m;
		c.clear();
		for(int i=0;i<=n-1;++i){
			for(int j=0;j<=m-1;++j){
				for(int k=0;k<=b.m-1;++k){
					c.a[i][k]+=a[i][j]*b.a[j][k];
					c.a[i][k]%=Mod;
				}
			}
		}
		return c;
	}
	void clear(){
		for(int i=0;i<=n-1;++i){
			for(int j=0;j<=m-1;++j){
				a[i][j]=0;
			}
		}
	}
	void stand(){
		for(int i=0;i<=n-1;++i)
			a[i][i]=1;
	}
	void print(){
		cout<<"Matrix:\n";
		cout<<"n,m: "<<n<<" "<<m<<"\n";
		for(int i=0;i<=n-1;++i,cout<<"\n")
			for(int j=0;j<=m-1;++j,cout<<" ")
				cout<<a[i][j];
		cout<<"Print_end\n";
	}
}state;
Matrix ksm(Matrix a,ll b){
	Matrix res;res.n=res.m=(1<<n);
	res.clear(),res.stand();
	for(;b;b>>=1,a=a*a)if(b&1)res=res*a;
	return res;
}
int main(){
	n=read(),m=read();
	for(int i=0;i<=(1<<n)-1;++i){
		f[0][i]=f[1][i]=1;
		for(int j=2;j<=n;++j){
			if((i>>(j-1))&1||(i>>(j-2))&1){
				f[j][i]=f[j-1][i];
			}else{
				f[j][i]=(f[j-1][i]+f[j-2][i])%Mod;
			}
		}	
	}
	state.n=state.m=(1<<n);
	for(int i=0;i<=(1<<n)-1;++i){
		for(int j=0;j<=(1<<n)-1;++j){
			if(i&j)continue;
			state.a[i][j]=f[n][i|j];		
		}
	}
	cout<<ksm(state,m).a[0][0]<<"\n";
	return 0;
}
:::
```
