套路地，将答案转化为 $\le B$ 的答案减去 $\le A-1$ 的答案。

本文在之后将至讨论一个限制的情况。

首先考虑 $f_{i,j,l,r,0/1/2}$ 表示从第 $i$ 张纸片到第 $j$ 张，摆出了与限制第 $l$ 到 $r$ 位小于，等于，大于的方案数是多少。

每一个状态可以 $O(1)$ 转移。

注意到，若一个数的数位小于 $x$ 的数位，这个数一定更小。

在 $l$ 到 $r$ 中选出一个长为 $k$ 的数字有 $2^kC^{k}_{l-r+1}$ 种方案，因为每一个数有两种添加方案，即放开头或放结尾，选 k 个数。

若 $g(x)$ 表示 $\le x$ 的答案，$idx$ 表示一个数的数位。

$$
g(x)=f_{l,r,1,idx_x,0/1}+\sum_{k=0}^{idx_x-1}2^kC^{k}_{l-r+1}
$$

时间复杂度为 $O(n^2 \log ^2B)$。

但这样空间太大了，考虑对询问排序，一次处理所有 $l$ 相同的询问，空间复杂度变为 $O(n \log ^2B)$， 时间复杂度 $O(n^2 \log ^2B+q\log q)$。

[record](https://www.luogu.com.cn/record/272753211)

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll mod=1e9+7,N=305,M=1e5+5,K=20;
//bool star ;
ll fac[N],inv[N];
ll ksm(ll a,ll b){
	if(b==0) return 1;
	ll v=ksm(a,b/2);
	v=v*v%mod;
	if(b&1) v=v*a%mod;
	return v;
}
ll c(ll a,ll b){
	if(a<0 || b<0 || a<b) return 0;
//	printf("%d %d\n",a,b);

	return fac[a]*inv[b]%mod*inv[a-b]%mod;
}
ll a[N];ll n,A,B;
ll lim[2][N];
ll f[N][K][K][3][2];//< = >
ll idx[2];
//int idx=0;
//bool en;
void get(){
//	idx=0;
	while(A){
		lim[0][++idx[0]]=A%10;
		A/=10;
	}
	while(B){
		lim[1][++idx[1]]=B%10;
		B/=10;
	}
	for(int i=0;i<=1;i++){
		reverse(lim[i]+1,lim[i]+idx[i]+1);
//		printf("\n");
//		for(int j=1;j<=idx[i];j++){
//			printf("%d ",lim[i][j]);
//			
//		}
//		printf("\n");
	}
}
ll ans[M];
struct query{
	int l,r,id;
	bool operator < (const query &other) const{
		return l<other.l;
	}
}q[M];
int ck(int a,int b){
	if(a<b) return 0;
	if(a>b) return 2;
	return 1;
}
int main()
{
//printf("%d\n",abs(&en-&star)/1024/1024);
	fac[0]=1;
	for(int i=1;i<N;i++){
		fac[i]=fac[i-1]*i%mod;
	}
	inv[N-1]=ksm(fac[N-1],mod-2);
	for(int i=N-1;i>=1;i--){
		inv[i-1]=inv[i]*i%mod;
	}
	
	scanf("%lld%lld%lld",&n,&A,&B);
	A--;
	get();
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
	}
	
	int T;
	scanf("%d",&T);
//	printf("T=%d\n",T);
	for(int i=1;i<=T;i++){
		scanf("%d%d",&q[i].l,&q[i].r);
		q[i].id=i;
		for(int j=idx[0];j<idx[1];j++){
			ans[i]=(ans[i]+c(q[i].r-q[i].l+1,j)*ksm(2,j))%mod;
		}
	}
	sort(q+1,q+T+1);
	for(int i=1;i<=T;i++){
		if(q[i].l!=q[i-1].l){
			memset(f,0,sizeof(f));
			
			for(int fl=0;fl<=1;fl++){
				for(int j=q[i].l;j<=n;j++){
					for(int l=1;l<=idx[fl];l++){
						for(int r=l+1;r<=idx[fl];r++){
							//left
							if(a[j]>lim[fl][l]){
								for(int k=0;k<=2;k++){
									f[j][l][r][2][fl]=(f[j][l][r][2][fl]+f[j-1][l+1][r][k][fl])%mod;
								}
							}else if(a[j]==lim[fl][l]){
								for(int k=0;k<=2;k++){
									f[j][l][r][k][fl]=(f[j][l][r][k][fl]+f[j-1][l+1][r][k][fl])%mod;
								}
							}else{
								for(int k=0;k<=2;k++){
									f[j][l][r][0][fl]=(f[j][l][r][0][fl]+f[j-1][l+1][r][k][fl])%mod;
								}
							}
							//right
							f[j][l][r][2][fl]=(f[j][l][r][2][fl]+f[j-1][l][r-1][2][fl])%mod;
							f[j][l][r][0][fl]=(f[j][l][r][0][fl]+f[j-1][l][r-1][0][fl])%mod;
							f[j][l][r][ck(a[j],lim[fl][r])][fl]=(f[j][l][r][ck(a[j],lim[fl][r])][fl]+f[j-1][l][r-1][1][fl])%mod;
							//no
							for(int k=0;k<=2;k++){
								f[j][l][r][k][fl]=(f[j][l][r][k][fl]+f[j-1][l][r][k][fl])%mod;
							}
						}
					}
					for(int x=1;x<=idx[fl];x++){
						//no
						for(int k=0;k<=2;k++){
							f[j][x][x][k][fl]=(f[j-1][x][x][k][fl])%mod;
						}
						//start
						f[j][x][x][ck(a[j],lim[fl][x])][fl]=(f[j][x][x][ck(a[j],lim[fl][x])][fl]+2)%mod;
					}
				}	
			}
		}
		for(int k=0;k<=1;k++){
			ans[q[i].id]=(ans[q[i].id]+f[q[i].r][1][idx[1]][k][1]-f[q[i].r][1][idx[0]][k][0]+mod)%mod;
		
	}
	for(int i=1;i<=T;i++){
		printf("%lld\n",ans[i]);
	}
    return 0;
}
```
