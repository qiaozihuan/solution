线性……？

考虑尽可能简化这个问题。

首先依照顺序分配的定义，要求三段都是 $1\sim n$ 的排列；然后第一段任意排列，然后二三段模 $3$ 同余的位置任意排列，问题变成一个集合划分方案计数。固定第二段的划分后第三段的划分是唯一的，所以只需要考虑第二段。

现在第一段按模 $3$ 划分出三个集合 $A_0,A_1,A_2$，要把第二段按模 $3$ 也划分成三个集合 $B_0,B_1,B_2$，使得 $A_i\cap B_i=\emptyset$。

根据 $n$ 模 $3$ 的余数分讨，下文令 $m=\lfloor\frac{n}{3}\rfloor$。

- $n\equiv 0\pmod3$，$|A_i|=|B_i|=m$。枚举 $|A_0\cap B_1|=i$，则 $|A_1\cap B_2|=i$，$|A_2\cap B_0|=i$，方案数为 $\binom{m}{i}^3$。
- $n\equiv 1\pmod3$，$|A_1|=|A_2|=|B_0|=|B_2|=m$，$|A_0|=|B_1|=m+1$。枚举 $|A_0\cap B_2|=i$，则 $|A_1\cap B_0|=i$，$|A_2\cap B_1|=i$，方案数为 $\binom{m}{i}^2\binom{m+1}{i}$。
- $n\equiv 2\pmod3$，$|A_2|=|B_1|=m$，$|A_0|=|A_1|=|B_0|=|B_2|=m+1$。枚举 $|A_0\cap B_1|=i$，则 $|A_1\cap B_2|=i$，$|A_2\cap B_0|=i$，方案数为 $\binom{m}{i}\binom{m+1}{i}^2$。

那么问题就变成求 $f(n)=\sum\limits_{i=0}^{n} \binom{n}{i}^3$，$g(n)=\sum\limits_{i=0}^{n} \binom{n}{i}^2\binom{n+1}{i}$，$h(n)=\sum\limits_{i=0}^{n} \binom{n}{i}\binom{n+1}{i}^2$。

$f(n)$ 和 $g(n)$ 分别是 A000172 和 A181067，可以在 OEIS 上找到它们的递推式。

$h(n)$ 可以高斯消元出一个递推式 $8(n+2)^2h(n) + (44+35n+7n^2)h(n+1) =(n+3)^2h(n+2)$。应该是对的，但是证明超出我能力范围了。

然后递推一下就做完了，涉及到的组合数和逆元都可以预处理，所以复杂度是线性的。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef long long ll;int read();
const int MX=1000005;
int nhi,mod,frc[MX],inv[MX],f[3][MX];
void init(int o){
    frc[0]=frc[1]=inv[0]=inv[1]=1;
    for(int i=2;i<=o;i++){
        frc[i]=frc[i-1]*i%mod;
        inv[i]=inv[i-(mod%i)]*(mod/i+1)%mod;
    }
    for(int i=2;i<=o;i++)
        inv[i]=inv[i-1]*inv[i]%mod;
} 
int inp(int i){
	return frc[i-1]*inv[i]%mod;}
int C(int i,int j){
    if(i<0 || j<0 || i<j) return 0;
    return frc[i]*(inv[j]*inv[i-j]%mod)%mod;}
signed main(){
    nhi=read();mod=read();init(MX-2);
    int xhi=nhi/3;
    //(n + 1)^2*a(n+1) = (7*n^2 + 7*n + 2)*a(n) + 8*n^2*a(n-1)
    //n2 * a(n-1) = -(n2 - 17n + 10) * a(n-2) + 48(n2 - 3n + 1) * a(n-3) + 16(n-3)(11n-36) * a(n-4) + 128(n-4)2 * a(n-5)
	//(32+32*n+8*n^2)*a[n+0] + (44+35n+7n^2)*a[n+1] =(9+6n+n^2)*a[n+2] 
    for(int x=0;x<=10;x++){
    	int cnt=0;
    	for(int o=0;o<3;o++){
		    cnt=0;for(int i=0;i<=x;i++){
				cnt=(cnt+(C(x,i)*C(x+(o>1),i)%mod)*C(x+(o>0),i))%mod;}
    		f[o][x]=cnt;
		}
	}
	for(int n=9;n+2<=xhi;n++){int lw;
		lw=( ((8+16*n+8*n*n)%mod)*f[0][n] + ((16+21*n+7*n*n)%mod)*f[0][n+1] )%mod;
		f[0][n+2]=(inp(n+2)*inp(n+2)%mod)*lw%mod;
		lw=( ((32+32*n+8*n*n)%mod)*f[2][n] + ((44+35*n+7*n*n)%mod)*f[2][n+1] )%mod; 
		f[2][n+2]=(inp(n+3)*inp(n+3)%mod)*lw%mod;
	}
	for(int n=11;n-1<=xhi;n++){
		int lw=0;
		lw=(lw-((n*n-17*n+10)%mod)*f[1][n-2])%mod;
		lw=(lw+(48*(n*n-3*n+1)%mod)*f[1][n-3])%mod;
		lw=(lw+(16*(n-3)*(11*n-36)%mod)*f[1][n-4])%mod;
		lw=(lw+(128*(n-4)*(n-4)%mod)*f[1][n-5])%mod;
		lw=((lw%mod)+mod)%mod;
		f[1][n-1]=(inp(n)*inp(n)%mod)*lw%mod;
	}
    for(int n=1;n<=nhi;n++){
	    int mul=1,cnt=0,x=n/3;
        //第二第三段模3同余位置任意排列
	    mul=(frc[x]*frc[x+((n%3)>0)]%mod)*frc[x+((n%3)>1)]%mod;
        //第一段任意排列
	    mul=(mul*mul%mod)*frc[n]%mod;
        //对第二段进行集合划分
	    int res=mul*f[n%3][x]%mod;
	    printf("%lld\n",res); 
	}
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```

::::
