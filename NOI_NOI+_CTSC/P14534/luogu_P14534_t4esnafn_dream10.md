如果按照顺序进行 dp 那么会需要记录当前处于折线的哪个状态，还有比上一个元素大的元素个数以及比上一个元素小的元素个数，状态数很多，而且难优化。

考虑另外一种思路，从高往低加值，或者从低往高，我采用了后者，然后可以维护折线。

把 W 分成若干段

![](https://cdn.luogu.com.cn/upload/image_hosting/5lm9y1wp.png)

那么使用一个状态 $mask$ 来表示每个区域是不是有数，然后根据顺序转移就可以。具体讨论比较复杂，可以参考下面的自动机转移，系数可能有组合数系数，

![](https://cdn.luogu.com.cn/upload/image_hosting/dyhcx3f9.png)

具体做题，可以先做 30 分，再做 100 分，更加高效。

## Bonus

如果给出出现 $i$ 次的元素有 $a_i$ 种，不同的出现次数不超过 $10^6$。

这个可以用矩阵快速幂做。

## Code
::::info[Code 30]
https://www.luogu.com.cn/record/250123624
```
#include<bits/stdc++.h>
using namespace std;

int n;
const int MAXN=1000010;
const int P=1000000007;
int a[MAXN];
typedef long long ll;
ll f[1<<5],g[1<<5];
void madd(ll &x,ll y){
	x=(x+y)%P;
}
int Z(string s){
	int res=0;
	for(auto x:s)res=res*2+x-'0';
	return res;
}
int A[MAXN];
int main(){
	cin>>n;
	for(int i=1;i<=n;++i){
		cin>>A[i];
		a[A[i]]++;
	}
//	int p[100];
//	for(int i=1;i<=n;++i)p[i]=i;
//	int Ans=0;
//	do{
//		int ans=1,fl=0;
//		int ok=0;
//		int out=A[p[1]]==2&&A[p[2]]==1&&A[p[3]]==4&&A[p[4]]==3&&A[p[5]]==5;
//		for(int i=2;i<=n;++i){
////			if(A[i]==A[i-1])continue;
//			if(fl%2==0){
//				if(A[p[i]]<A[p[i-1]]){
//					ok=1;
//				}else{
//					ans&=ok;
//					ok=1;
//					if(fl==3){
//						ans=0;
//						break;
//					}
//					fl++;
//				}
//			}else{
//				if(A[p[i]]>A[p[i-1]]){
//					ok=1;
//				}else{
//					ans&=ok;
//					ok=1;
//					fl++;
//				}
//			}
////			if(out){
////				printf("? %d %d %d\n",i,ok,fl);
////			}
//		}
//		ans&=fl==3&&ok;
//		if(ans){
//			
////			for(int i=1;i<=n;++i)printf("%d ",A[p[i]]);puts("");
//		}
//		Ans+=ans;
//	}while(next_permutation(p+1,p+n+1));
//	cerr<<"Ans "<<Ans<<endl;
	f[0]=1;
	for(int i=1;i<=1000000;++i){
		if(!a[i])continue;
		memset(g,0,sizeof g);
		for(int mask=0;mask<1<<5;++mask){
			int b[5];for(int j=0;j<5;++j)b[j]=mask>>j&1;
			if(!b[1])madd(g[mask|(1<<1)],f[mask]);
			if(b[1]&&!b[2])madd(g[mask],f[mask]);
			if(!b[3])madd(g[mask|(1<<3)],f[mask]);
			if(b[3]&&!b[2])madd(g[mask],f[mask]);
			if(b[1]&&b[3]&&!b[2])madd(g[mask|(1<<2)],f[mask]);
			if(b[1])madd(g[mask|(1<<0)],f[mask]);
			if(b[3])madd(g[mask|(1<<4)],f[mask]);
		}
		memcpy(f,g,sizeof f);
//		for(int i=0;i<1<<5;++i){
//			printf("f[%d]=%d\n",i,f[i]);
//		}puts("===========");
	}
	printf("%lld\n",f[(1<<5)-1]);
	return 0;
}
/*
10
1 2 3 4 5 6 7 8 9 10
*/
```
::::
::::info[Code 100]
https://www.luogu.com.cn/record/250134354
```
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const int MAXN=1000010,P=1000000007;
void madd(ll &x,ll y){x=(x+y)%P;}
ll n,f[1<<5],g[1<<5],A[MAXN],inv[5],a[MAXN]; 
ll C(int n,int m){ll res=1;for(int i=0;i<m;++i)res=res*(n-i)%P*inv[i+1]%P;return res;}
ll CC(int n,int m){return C(n-m+m-1,m-1);} 
int main(){
	inv[1]=1;for(int i=2;i<=4;++i)inv[i]=P-(ll)inv[P%i]*(P/i)%P; 
	cin>>n;for(int i=1;i<=n;++i)cin>>A[i],a[A[i]]++;
	f[0]=1;
	for(int i=1;i<=1000000;++i){
		if(!a[i])continue;
		memset(g,0,sizeof g);
		for(int mask=0;mask<1<<5;++mask){
			int b[5];for(int j=0;j<5;++j)b[j]=mask>>j&1;
			if(!b[1]&&!b[3]){
				madd(g[mask|(1<<1)],f[mask]*CC(a[i],1));
				madd(g[mask|(1<<3)],f[mask]*CC(a[i],1));
				madd(g[mask|(1<<1)|(1<<3)],f[mask]*CC(a[i],2));
			}
			if(!b[1]&&b[3]){
				madd(g[mask],f[mask]*CC(a[i],1));
				madd(g[mask|(1<<1)],f[mask]*(CC(a[i],1)+CC(a[i],2)));
				madd(g[mask|(1<<4)],f[mask]*(CC(a[i],1)+CC(a[i],2)));
				madd(g[mask|(1<<1)|(1<<4)],f[mask]*(CC(a[i],3)+CC(a[i],2)));
			}
			if(b[1]&&!b[3]){
				madd(g[mask],f[mask]*CC(a[i],1));
				madd(g[mask|(1<<3)],f[mask]*(CC(a[i],1)+CC(a[i],2)));
				madd(g[mask|(1<<0)],f[mask]*(CC(a[i],1)+CC(a[i],2)));
				madd(g[mask|(1<<3)|(1<<0)],f[mask]*(CC(a[i],3)+CC(a[i],2)));
			}
			if(b[1]&&b[3]){
				madd(g[mask|(1<<0)],f[mask]*CC(a[i],1));
				madd(g[mask|(1<<4)],f[mask]*CC(a[i],1));
				madd(g[mask|(1<<0)|(1<<4)],f[mask]*CC(a[i],2));
				if(!b[2]){
					madd(g[mask|(1<<2)],f[mask]);
					madd(g[mask|(1<<0)|(1<<2)],f[mask]*CC(a[i],2));
					madd(g[mask|(1<<4)|(1<<2)],f[mask]*CC(a[i],2));
					madd(g[mask|(1<<0)|(1<<4)|(1<<2)],f[mask]*CC(a[i],3));
					
					madd(g[mask],f[mask]*(CC(a[i],1)+CC(a[i],1)+CC(a[i],2)));
					madd(g[mask|(1<<0)],f[mask]*(CC(a[i],2)+CC(a[i],2)+CC(a[i],3)));
					madd(g[mask|(1<<4)],f[mask]*(CC(a[i],2)+CC(a[i],2)+CC(a[i],3)));
					madd(g[mask|(1<<0)|(1<<4)],f[mask]*(CC(a[i],3)+CC(a[i],3)+CC(a[i],4)));
				}
			}
		}
		memcpy(f,g,sizeof f);
	}
	printf("%lld\n",f[(1<<5)-1]);
	return 0;
}
```
::::

## Reference

题解有整整 10 页，我只看懂了那幅自动机的图。

https://qoj.ac/download.php?type=solution&id=198


题目 dp 转移方式特殊，转移较为复杂，建议升紫。
