令 $A,B$ 表示左右两侧选取的点集。首先，$n_1,n_2$ 的限制要求你统计满足条件的两个点集选取方案，并依照两个点集的大小分类，使用隔板法求出 $|A|=s_1,|B|=s_2$ 的解。

对于这道题的二元限制，可以视作 $n$ 个点含有自环的无向图，度数为 $0$ 的点先排除在 $V$ 外。一个比较显然的结论是：当且仅当 $A,B$ 都是图的点覆盖，且 $A\cup B=V$ 时是合法的方案。

可以使用经典的 $O(2^n)$ 状压 dp 求出每个子集是否是图的点覆盖。令 $f_s$ 表示集合 $A$ 或 $B$ 点覆盖为 $s$，度数为 $0$ 的点任选的方案数。使用一次 $O(m2^m)$ FWT 即可得到答案。
```cpp
#include<cstdio>
#include<algorithm>
#define LL long long 
using namespace std;
const int N=1048601,p=1e9+7;
LL k1,a[21][N],b1[N],b2[N],c[21][21],d[21][21],f[21],g1[21],g2[21],f0[N],bk[21];
inline LL add(LL x,LL y){return x+y>=p?x+y-p:x+y;}
inline LL rd(){
	LL i=0;char g=getchar();
	while(g>57||g<48)g=getchar();
	while(g>47&&g<58)i=(i<<3)+(i<<1)+g-48,g=getchar();
	return i;
}
inline LL ksm(LL x,LL y){
	LL k=1,l=x;
	while(y){if(y&1)k=k*l%p;l=l*l%p,y>>=1;}
	return k;}
inline void fwt(LL *f,bool m){
	LL i,j,h;
	for(i=1;i<k1;i<<=1)
		for(j=0;j<k1;j+=i<<1)for(h=j;h<j+i;h++)
			f[h+i]=m?add(f[h+i],f[h]):add(f[h+i],p-f[h]);
}
int main()
{
	LL i,h,j,k,l,m,n,t=rd(),s1,s2,u,v;
	for(i=c[0][0]=1;i<=20;i++)for(j=c[i][0]=1;j<=i;j++)
		c[i][j]=add(c[i-1][j-1],c[i-1][j]);
	while(t--){
		s1=rd(),s2=rd(),n=rd(),m=rd(),k1=1<<n;
		for(i=1;i<=m;i++)
			u=rd()-1,v=rd()-1,d[u][v]=t+1,d[v][u]=t+1,bk[u]=bk[v]=t+1;
		for(i=k=l=0;i<n;i++)
			if(bk[i]!=t+1)k++;else l+=1<<i;
		for(i=0;i<n;i++)for(j=0,f[i]=0;j<=i;j++)
			if(d[i][j]==t+1)f[i]+=1<<j;
		for(i=a[0][0]=1;i<=n;i++)
			for(j=0;j<1<<i;j++)
				if(j&(1<<i-1))a[i][j]=a[i-1][j^(1<<i-1)];
				else a[i][j]=a[i-1][j]&((j&f[i-1])==f[i-1]);
		for(i=g1[0]=g2[0]=1;i<=n;i++)
			g1[i]=g1[i-1]*(s1-i)%p*ksm(i,p-2)%p,g2[i]=g2[i-1]*(s2-i)%p*ksm(i,p-2)%p;
		for(i=1,f0[0]=0;i<k1;i++){b1[i]=b2[i]=0;
			f0[i]=f0[i>>1]+(i&1);
			if(!a[n][i]||(i&l)^i)continue;
			for(j=0;j<=k;j++){
				b1[i]=add(b1[i],c[k][j]*g1[j+f0[i]-1]%p);
				b2[i]=add(b2[i],c[k][j]*g2[j+f0[i]-1]%p);}
		}fwt(b1,1);fwt(b2,1);
		for(i=0;i<k1;i++)b1[i]=b1[i]*b2[i]%p;
		fwt(b1,0);
		printf("%lld\n",b1[l]);
	}return 0;
}
```
