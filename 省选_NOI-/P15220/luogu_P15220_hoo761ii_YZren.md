# [Macarons](https://www.luogu.com.cn/problem/P15220)

~~模拟赛这道题压哨拿下。~~

## 思路

- 注意到 $n$ 很小，可以想到使用状压处理。如果只有一列的话，答案是斐波拉契数列（可以使用打表或者推导得到）。现在定义一个状压的数组 $sum_S$ 表示只考虑一行，只在 $S$ 的二进制位一的地方放了马卡龙的方案数。计算也比较简单，口算出前八位斐波拉契数列的值，那么 $sum_S$ 就等于 $S$ 中所有连续一的长度的斐波拉契数列值相乘。

- 令 $dp_{i,S}$ 表示填满了 $i-1$ 行，最后一行的状态是 $S$ 的方案数，显然第一行的答案就是提前预处理出来的那个数组。
$$dp_{i,S}=\sum\limits_{T\in S} dp_{i-1,U\oplus T}\times sum_{S\oplus T}$$ 
就是怎么转移。

- 由于 $m$ 值很大，显然是要用矩阵优化的。其实也比较好推，但不是特别好写出来，这里就口述一下。主要有两个矩阵，一个是 $1\times (2^n-1)$ 的存第一行的 DP 值，第二个就是 $(2^n-1)\times (2^n-1)$ 的存 $sum$ 数组的值。
::::info[第二个矩阵的建立]

```cpp
f(S,0,(1<<n)-1){
		for(int T=S;;T=(T-1)&S){
			now.mat[S][((1<<n)-1)^T]=sum[S^T];
			if(!T) break;
		}
	}
```
::::

- 最后将第二个矩阵快速幂 $m$ 次方，用最下面的那行算答案即可。

::::success[Code]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
namespace quick{
#define tp template<typename Type>
	namespace in{
		inline char getc(){
			static char buf[1<<23],*p1=buf,*p2=buf;
			return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
		}
		inline int read(char *s){
			*s=getc();
			while(isspace(*s)){*s=getc();if(*s==EOF) return 0;}
			while(!isspace(*s)&&*s!=EOF){s++;*s=getc();}
			*s='\0'; return 1;
		}
		tp inline int read(Type &x){
			x=0;bool k=false;char c=getc();
			while(!isdigit(c)){k|=(c=='-');c=getc();if(c==EOF) return 0;}
			while(isdigit(c)){x=(x<<1)+(x<<3)+(c^48);c=getc();}
			x*=(k?-1:1); return 1;
		}
		template <typename Type,typename... Args>
		inline int read(Type &t,Args &...args){
			int res=0;
			res+=read(t);res+=read(args...);
			return res;
		}
	}
	using in::read;
	namespace out{
		char buf[1<<23];int p1=-1;const int p2=(1<<23)-1;
		inline void flush() {
			fwrite(buf,1,p1+1,stdout);
			p1=-1;
		}
		inline void putc(const char &c){
			if(p1==p2) flush();
			buf[++p1]=c;
		}
		inline void write(char *s){
			while(*s!='\0') putc(*s),s++;
		}
		tp inline void write(Type x){
			static char buf[30];int p=-1;
			if(x<0) {putc('-');x=-x;}
			if(x==0) putc('0');
			else for(;x;x/=10) buf[++p]=x%10+48;
			for(;p!=-1;p--) putc(buf[p]);
		}
		inline void write(char c) {putc(c);}
		template <typename Type,typename... Args>
		inline void write(Type t,Args ...args){
			write(t);write(args...);
		}
	}
	using out::write;
	using out::flush;
	tp inline Type max(const Type a,const Type b){
		if(a<b) return b;
		return a;
	}
	tp inline Type min(const Type a,const Type b){
		if(a<b) return a;
		return b;
	}
	tp inline Type abs(const Type a){
		return a>=0?a:-a;
	}
#undef tp
}
using namespace quick;
const int maxn=1e5+10,mod=1e9;
int n,m,sum[1<<8],tot[9]={1,1,2,3,5,8,13,21,34};
inline void add(int &x,int y){
	x+=y;
	if(x>=mod) x-=mod;
}
struct MAT{
	int mat[1<<8][1<<8];
	inline MAT(){
		f(i,0,(1<<n)-1) f(j,0,(1<<n)-1) mat[i][j]=0;
	}
	inline MAT operator *(MAT &x){
		MAT ans;
		f(i,0,(1<<n)-1) f(j,0,(1<<n)-1) f(k,0,(1<<n)-1) add(ans.mat[i][j],mat[i][k]*x.mat[k][j]%mod);
		return ans;
	}
	inline MAT operator ^(int y){
		MAT res,tmp=*this; f(i,0,(1<<n)-1) res.mat[i][i]=1;
		while(y){
			if(y&1) res=res*tmp;
			tmp=tmp*tmp; y>>=1;
		}
		return res;
	}
} now;
inline void work(){
//	freopen("shield.in","r",stdin);
//	freopen("shield.out","w",stdout);
	read(n,m);
	sum[0]=1;
	f(S,1,(1<<n)-1){
		int len=0; sum[S]=1;
		f(i,0,n-1){
			if((1<<i)&S) len++;
			else{
				if(len) sum[S]*=tot[len];
				len=0;
			}
		}
		if(len) sum[S]*=tot[len];
	}
	if(m==1) return write(sum[(1<<n)-1]);
	f(S,0,(1<<n)-1){
		for(int T=S;;T=(T-1)&S){
			now.mat[S][((1<<n)-1)^T]=sum[S^T];
			if(!T) break;
		}
	}
	now=now^(m-1); int ans=0;
	f(S,0,(1<<n)-1) add(ans,sum[S]*now.mat[(1<<n)-1][S]%mod);
	write(ans);	
}
signed main(){work();flush();return !!!!!("YZren");}
```
::::
