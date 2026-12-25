~~疑似目前场切过最牛的题~~

我们考虑最后得到的 $D$ 会是什么样子，拆一下每一项 $a_i$ 的系数，不难发现如果 $a_i$ 最后只会出现在 $D$ 中的某一项内，并且如果最初位置与最终位置奇偶性相同则为 $1$，否则为 $-1$。并且如果 $a_i$ 最终移动到了 $j$ ，那么 $[i,j]$ 的所有数最终也会在 $j$ 中。

也就是说，我们可以将序列划分为若干段，然后每一段中所有 $a_i$ 聚集到中间某个位置，这个位置的值也是根据这个区间唯一确定的。

我们设计 dp，$f_i$ 表示前 $i$ 位的答案，然后枚举每一个区间拼上去进行转移。我们考虑一个区间的贡献是什么，首先这个区间中除了 $a_i$ 最终聚集的位置，其他位置都是 $0$，所以贡献就是其他位置的和(积)，在减掉(乘以)可能为最终聚集位置的最小值(倒数和)。我们只要找到哪些位置可能成为最终的聚集位置即可。

首先因为 $a_i\geq 0$，所以我们对奇偶性有要求，简单判断 $a_i$ 奇数位和偶数位的和的大小关系即可。然后还要求聚集位置是可以通过某个过程取到的，也就是说从两边向中间缩，中间每一步都 $\geq0$。不难证明符合以上条件的都能取到。

这样朴素实现是 $O(n^3)$ 的。考虑预处理所有信息，最小值，乘积之类不用多说，两边向中间能缩到的位置可以直接预处理从每个位置开始向左向右最多能缩到哪里，即可做到 $O(n^2)$。

然后仅仅这样写的话会发现只能过第一小问和特殊性质 B，这是因为如果某一段 $a_i$ 的奇数和与偶数和相等，那么他算在左边那一段算了一次，右边那一段算了一次，单独成一段又算了一次会算重。我们考虑强行令他归到左边那一段，这样我们就限制从左向右缩区间时必须严格大于 $0$，从右向左允许等于 $0$。还有一些小 corner case。最左边一段 0 没法归到左边那一段，那就放在第一段处理。最终 $D$ 全是 0 的也没有统计到，特判一下。

代码，写的比较丑：


```cpp
#include<bits/stdc++.h>
#define ll long long
#define p 1000000007ll
#define N 5009
#define INF 0x3f3f3f3f3f3f3f3fll
using namespace std;
ll f[N],g[N],mn[N][N][2],sm[N][2],B[N],C[N][N],a[N],b[N],c[N],inv[N],s[N][2];
int n,l[N],r[N];
ll qpow(ll x,ll y){
	if(!y)return 1ll;
	ll tmp=qpow(x,y>>1);
	if(y&1)return tmp*tmp%p*x%p;
	else return tmp*tmp%p;
}
void solve(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],s[i][i&1]=s[i-1][i&1]+a[i],s[i][(i&1)^1]=s[i-1][(i&1)^1];
	for(int i=1;i<=n;i++)cin>>b[i],B[i]=B[i-1]+b[i];
	for(int i=1;i<=n;i++)cin>>c[i],inv[i]=qpow(c[i],p-2),sm[i][i&1]=sm[i-1][i&1]+inv[i],sm[i][(i&1)^1]=sm[i-1][(i&1)^1];
	for(int i=1;i<=n;i++){
		f[i]=-INF,g[i]=0;
		for(int j=0;j<=n;j++)mn[i][j][0]=mn[i][j][1]=INF,C[i][j]=1;
	}g[0]=1;f[0]=0;
	for(int i=1;i<=n;i++){
		int x=i;ll sum=a[i];
		while(x<n){
			sum=a[x+1]-sum;
			if(sum<0||(sum==0&&i!=1))break;
			++x;
		}l[i]=x;
	}
	for(int j=1;j<=n;j++){
		int y=j;ll sum=a[j];
		while(y){
			sum=a[y-1]-sum;
			if(sum<0)break;
			--y;
		}r[j]=y;
	}
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++){
			C[i][j]=C[i][j-1]*c[j]%p;
			if(j&1)mn[i][j][1]=min(mn[i][j-1][1],b[j]),mn[i][j][0]=mn[i][j-1][0];
			else mn[i][j][0]=min(mn[i][j-1][0],b[j]),mn[i][j][1]=mn[i][j-1][1];
		}
	}
	for(int j=1;j<=n;j++){
		for(int i=1;i<=j;i++){
			int x=min(l[i],j),y=max(i,r[j]);
			ll sum[2]={s[j][0]-s[i-1][0],s[j][1]-s[i-1][1]},bb[3]={mn[y][x][0],mn[y][x][1],B[j]-B[i-1]},cc[3]={(sm[max(y-1,x)][0]-sm[y-1][0])%p,(sm[max(y-1,x)][1]-sm[y-1][1])%p,C[i][j]};
			if(sum[0]<sum[1])f[j]=max(f[i-1]+bb[2]-bb[1],f[j]),g[j]=(g[j]+g[i-1]*cc[2]%p*cc[1])%p;
			else if(sum[0]>sum[1])f[j]=max(f[i-1]+bb[2]-bb[0],f[j]),g[j]=(g[j]+g[i-1]*cc[2]%p*cc[0])%p;
			else if(i==1&&j==n&&y<=x)f[n]=max(f[n],bb[2]),g[n]=(g[n]+cc[2])%p;
		}
	}
	cout<<f[n]<<" "<<g[n]<<"\n";
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	int CC,T;cin>>CC>>T;while(T--)solve();
	return 0;
}
```
