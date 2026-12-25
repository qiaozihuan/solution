首先是关于不用 chirp-Z transform 的经典做法，需要求的是个等比数列 $C$ 的多项式多点求值，由于 $n,m$ 范围都在极限的 $10^6$ 级别，所以 $O(n \log^2n)$ 且常数巨大的多项式多点求值是过不了的。观察一下 $f(c^i)=\sum\limits_{j \ge 0}^{n-1}a_jc^{ij}$ 这个形式，发现比较难搞的是 ${ij}$，最好让指数上只有与 $i$ 或 $j$ 或其线性组合相关的东西。

于是想到核心转化：$ij$=$\tbinom{i+j}{2}-\tbinom{i}{2}-\tbinom{j}{2}$

$f(c^i)=\sum\limits_{j \ge 0}^{n-1}a_jc^{\tbinom{i+j}{2}-\tbinom{i}{2}-\tbinom{j}{2}}=c^{-\tbinom{i}{2}}\sum\limits_{j \ge 0}^{n-1}a_jc^{-\tbinom{j}{2}} \times c^{\tbinom{i+j}{2}}$

这是个典型的减法卷积形式，将其中一个数列反向再启动 ntt 板子即可。注意由于 ntt 是循环卷积，即如果使用 $2^k$ 次单位根，则结果的第 $x$ 项 $=\sum\limits_{i \in Z}f(2^ki+x)$，只需要总长度为 $n+m$ 对答案是不影响的。

```cpp
#include<cstdio>
#include<cstring>
#include<algorithm> 
using namespace std;
int q[2200011],r[2200011],k1,a[2200011],b[2200011],c[2200011],c1[2200011];
const int p=998244353;
inline int add(int x,int y){return x+y>=p?x+y-p:x+y;}
inline int ksm(int x,int y){
	int k=1,l=x;
	while(y){if(y&1)k=k*1ll*l%p;l=l*1ll*l%p,y>>=1;}
	return k;
}
inline void bter(){
	for(int i=0;i<k1;i++)
		r[i]=(r[i>>1]>>1)|(i&1?k1>>1:0);}
inline void bz(int *f){
	for(int i=0,k=ksm(k1,p-2);i<k1;i++)
		f[i]=f[i]*1ll*k%p;}
inline void ntt(int *f,bool m){
	int i,j,k,l,h;
	for(i=0;i<k1;i++)
		if(i<r[i])swap(f[i],f[r[i]]);
	for(i=1;i<k1;i<<=1){
		l=ksm(m?3:332748118,(p-1)/(i<<1));
		for(j=q[0]=1;j<i;j++)q[j]=q[j-1]*1ll*l%p;
		for(j=0;j<k1;j+=i<<1)
			for(h=j;h<j+i;h++)
				k=q[h-j]*1ll*f[h+i]%p,f[h+i]=add(f[h],p-k),f[h]=add(f[h],k);}
}
inline int rd(){
	int i=0,j=1;char g=getchar();
	while(g>57||g<48)g=getchar();
	while(g>47&&g<58)i=(i<<3)+(i<<1)+g-48,g=getchar();
	return i*1ll*j;
}
int main()
{
	int i,j,k,mx,u1,u2,n=rd(),gb=rd(),m=rd(),nv=ksm(gb,p-2);
	for(i=c[0]=c1[0]=u1=u2=1;i<=n+m;i++)
		c[i]=c[i-1]*1ll*u1%p,c1[i]=c1[i-1]*1ll*u2%p,\
		u1=u1*1ll*gb%p,u2=u2*1ll*nv%p; 
	for(k1=1;k1<n<<1||k1<n+m;k1<<=1);
	for(i=0;i<n;i++)a[i]=rd()*1ll*c1[i]%p;
	for(i=0;i<n+m-2-i;i++)swap(c[i],c[n+m-2-i]);
	bter();ntt(a,1);ntt(c,1);
	for(i=0;i<k1;i++)
		a[i]=a[i]*1ll*c[i]%p;
	ntt(a,0);bz(a);
	for(i=0;i<m;i++)
		c1[i]=c1[i]*1ll*a[n+m-i-2]%p;
	for(i=0;i<m;i++)
		printf("%d ",c1[i]);
	printf("\n");
	return 0;
}
```
