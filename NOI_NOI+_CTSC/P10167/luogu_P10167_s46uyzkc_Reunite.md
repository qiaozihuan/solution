考虑如果给定一个 $x$ 怎么算，设 $f_i$ 为考虑到原串第 $i$ 个位置要求 $c_{i+1}=?$ 的所有值的和，那么转移只需要找到上一个填乘号的位置 $j$：

$$f_i=\sum_{j<i} f_{j-1}\times val(j+1,i,x)$$

其中 $val$ 就是这段把 $?$ 全替换为 $x$ 的值。倒着扫 $j$ 可以做到 $n^2$，但是不够优秀。考虑一个预支贡献的经典 trick，我们在所有有效的 $f_i$ 处预先乘上 $val(i+2,n,x)$，这样在后面计算贡献的时候，只需要先减去右边后面那段的 $val$ 再除去 $10$ 的幂即可。两次前缀和优化即可做到 $O(n)$。

再考虑最开始的转移，$val$ 的值显然可以分解为一个常量加上若干 $10$ 的幂的和做为系数再乘上 $x$，那么如果 $x$ 位数不变，这一段 $val$ 就是一个固定的一次函数，所以最后的 $f_n$ 一定为关于 $x$ 的 $O(n)$ 次函数。那么我们枚举位数，取这一位前 $O(n)$ 个值计算 $f_n$ 再用前缀和插值即可，复杂度 $O(n^2\lg n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define int long long
#define mod 1000000007
using namespace std;

int n,L,R,ans;
int mi[25];
int f[3005];
int g[3005];
int w[3005];
int s1[3005];
int s2[3005];
char c[3005];
int iv[3005];
int bin[40005];
int biv[40005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline int calc(int x,int k){
	int tmp=1;
	while(k){
		if(k&1) tmp=tmp*x%mod;
		x=x*x%mod;
		k>>=1;
	}
	return tmp;
}

inline int inv(int x){return calc(x,mod-2);}

inline int work(int x){
	int xx=x,ww=0;
	while(xx) ww++,xx/=10;
	memset(f,0,sizeof(f));
	for(int i=n;i>=1;i--){
		g[i]=g[i+1],w[i]=w[i+1];
		if(c[i]=='?') (g[i]+=x%mod*bin[w[i]])%=mod,w[i]+=ww;
		else (g[i]+=(c[i]-'0')*bin[w[i]])%=mod,w[i]++;
	}
	for(int i=1;i<=n;i++){
		s1[i]=s1[i-1],s2[i]=s2[i-1];
		if(c[i+1]!='?') continue;
		f[i]=(g[1]-g[i+1]+s1[i-2]-s2[i-1]*g[i+1]%mod+mod+mod)%mod;
		f[i]=f[i]*biv[w[i+1]]%mod;
		(s1[i]+=f[i]*g[i+2])%=mod;
		(s2[i]+=f[i])%=mod;
	}
	return f[n];
}

int m;
int x[3005];
int y[3005];

inline int ins(int k){
	int l[3005],r[3005];
	l[0]=r[m+1]=1;
	for(int i=1;i<=m;i++) l[i]=l[i-1]*((k-x[i]+mod)%mod)%mod;
	for(int i=m;i>=1;i--) r[i]=r[i+1]*((k-x[i]+mod)%mod)%mod;
	int s=0;
	for(int i=1;i<=m;i++){
		int ss=y[i];
		ss=ss*l[i-1]%mod*r[i+1]%mod;
		ss=ss*iv[i-1]%mod*iv[m-i]%mod;
		if((m-i)&1) ss=mod-ss;
		(s+=ss)%=mod;
	}
	return s;
}

inline void solve(int w){
	int l=mi[w-1],rr=mi[w]-1,r=min(rr,l+n+2),s=0;
	if(L>rr||R<l) return ;
	m=r-l+1;
	for(int i=l;i<=r;i++) x[i-l+1]=i,y[i-l+1]=(s+=work(i))%=mod;
	(ans+=ins(min(rr,R))-((l>=L)?0:ins(max(l,L)-1))+mod)%=mod;

	return ;
}

signed main(){
	scanf("%s",c+1);
	n=strlen(c+1);
	c[n+1]='?';
	in(L),in(R);
	bin[0]=mi[0]=iv[0]=1;
	for(int i=1;i<=3000;i++) iv[i]=iv[i-1]*inv(i)%mod;
	for(int i=1;i<=18;i++) mi[i]=mi[i-1]*10;
	for(int i=1;i<=20*n;i++) bin[i]=bin[i-1]*10%mod;
	for(int i=0;i<=20*n;i++) biv[i]=calc(bin[i],mod-2);
	for(int i=1;i<=18;i++) solve(i);
	printf("%lld\n",ans);

	return 0;
}
```
