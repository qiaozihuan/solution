## 题目大意

对于一个排列 $p$，一次操作定义为：

- 如果与 $p_i$ 相邻的数中存在比 $p_i$ 大的，就标记 $p_i$。

- 然后，删除被标记的数。

定义一个排列 $p$ 是好的，当且仅当对其做恰好 $k$ 次操作后 $p$ 只剩下一个元素。对好的排列计数。

## 题目分析

我们考虑枚举排列最大值的位置，这样就可以递归处理。

设 $f_{len,k}$ 表示把长度为 $len$ 的排列删到只剩 $p_i=len$，操作次数小于等于 $k$ 的排列个数。则答案为 $f_{n,k}-f_{n,k-1}$。

设 $g_{len,k,1/2}$ 表示有 $1/2$ 个端点处有比 $len$ 大的数，把 $p$ 删空，操作次数小于等于 $k$ 的排列个数。

转移十分简单，枚举 $p_i=len$ 的位置即可。

所以只用到了递归，所以感觉这题是绿题？？？

```cpp
#include<bits/stdc++.h>
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
using namespace std;
const int N =1e3+5;
int mod,n,k;
inline void add(int &a,int b){((a+=b)>=mod) and (a-=mod);}
inline int Add(int a,int b){return add(a,b),a;}
inline int mul(int a,int b){return 1LL*a*b%mod;}
inline void Mul(int &a,int b){a=mul(a,b);}
inline void red(int &a,int b){add(a,mod-b);}
inline int Red(int a,int b){return red(a,b),a;}
int C[N][N];
inline void prep(){
	C[0][0]=1;
	rep(i,1,N-5){
		C[i][0]=1;
		rep(j,1,i)C[i][j]=Add(C[i-1][j],C[i-1][j-1]);
	}
}
int f[N][15][3];
inline int solve(int len,int k,int ty){
	if(f[len][k][ty]!=-1)return f[len][k][ty];
	if(k<0)return 0;
	if(len<=0)return 1;
	int &ans=f[len][k][ty];
	ans=0; 
	if(!ty){
		rep(i,1,len)
			add(ans,mul(C[len-1][i-1],mul(solve(i-1,k,1),solve(len-i,k,1))));
		return ans;
	} 
	if(!k)return 0;
	if(ty==2){
		rep(i,2,len-1){
			int W=0;
			add(W,mul(solve(i-1,k-1,2),solve(len-i,k,2)));
			add(W,mul(Red(solve(i-1,k,2),solve(i-1,k-1,2)),solve(len-i,k-1,2)));
			add(ans,mul(C[len-1][i-1],W));
		}
		add(ans,mul(1+(len>1),solve(len-1,k,2)));
		return ans;
	}
	rep(i,1,len)add(ans,mul(C[len-1][i-1],mul(solve(i-1,k-1,2),solve(len-i,k,1))));
	return ans;
}
signed main(){
	n=read(),k=read(),mod=read(),prep();
	if(k>10)return puts("0"),0;
	memset(f,-1,sizeof(f));
	cout <<Red(solve(n,k,0),solve(n,k-1,0));
	return 0;
}
```
