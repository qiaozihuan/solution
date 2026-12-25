和 [P17197](https://www.luogu.com.cn/problem/P17197) 相同，一个位置被删除的轮次就是他在大根笛卡尔树上面的高度。  
特别的，整个笛卡尔树的左链和右链都不会被删除。

于是直接仿照对笛卡尔树进行计数。

定义 $f_{l,r,h}$ 为满足区间 $[l,r]$ 限制，高度为 $h$ 的笛卡尔树数量。   

先不考虑 $a$ 的限制，转移可以先枚举根的位置 $i$，然后枚举左右的高度，得到 $f_{l,r,h}=\sum_{i=l}^r \sum_{\max(x,y)+1=h} f_{l,i-1,x}f_{i+1,r,y}\binom{r-l}{i-l}$。

为了方便转移，认为 $f_{i,i-1,0}=1$。

如果 $l=1 \lor r=n$，此时的根在左右链上，要求 $a_i=0 \lor a_i =-1$。  
否则要求 $a_i=h \lor a_i =-1$。

此时就是一个时间 $O(n^5)$ 空间 $O(n^3)$ 的 dp。

但是最后一层是好优化的，钦定一个最大值，分为 $x=h-1\land y \leq x-1$ 和 $x<h-1 \land y=h-1$，用前缀和优化即可做到时间 $O(n^4)$。

代码很短。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N=105,P=1e9+7;
int T,n;
int a[N];
int c[N][N];
int s1[N],s2[N];
#define typ (l==1||r==n)
void dp(int l,int r,int i,int *L,int *R,int *F){
	int mx=max(i-l,r-i);
	rep(h,0,mx) s1[h]=s2[h]=0;
	s1[0]=0,s2[0]=R[0];
	rep(h,1,mx) s1[h]=(s1[h-1]+L[h-1])%P;
	rep(h,1,mx) s2[h]=(s2[h-1]+R[h])%P;
	rep(h,1,mx+1) if(!typ&&(a[i]==h||a[i]==-1)||typ&&a[i]<=0) F[h]=(F[h]+(1ll*L[h-1]*s2[h-1]%P+1ll*s1[h-1]*R[h-1]%P)%P*c[r-l][i-l]%P)%P;
}
int f[N][N][N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n;
		rep(i,1,n) cin>>a[i];
		rep(i,0,n) c[i][0]=1;
		rep(i,1,n) rep(j,1,i) c[i][j]=(c[i-1][j-1]+c[i-1][j])%P;
		rep(l,1,n) rep(r,l-1,n) rep(h,0,n) f[l][r][h]=0;
		rep(i,1,n+1) f[i][i-1][0]=1;
		rep(len,1,n) rep(r,len,n){
			int l=r-len+1;
			rep(i,l,r) dp(l,r,i,f[l][i-1],f[i+1][r],f[l][r]);
		}
		long long ans=0;
		rep(i,0,n) ans=(ans+f[1][n][i])%P;
		cout<<ans<<'\n';
	}
	return 0;
}
```
