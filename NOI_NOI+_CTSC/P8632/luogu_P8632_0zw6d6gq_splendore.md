### 思路
为方便计算，新增一个村庄，令其 $d_{n+1}=L$。

令 $f_{i,k}$ 表示在 $i$ 处建第 $k$ 个集会的最小开销，容易得到方程：

$$f_{i,k}=\min_{0\le j<i}\{ f_{j,k-1}+d_i\sum_{p=j+1}^{i}t_p-\sum_{p=j+1}^{i}d_p t_p\}$$

发现 $f$ 可以滚动，令其减少一维。

设 $st_i=\sum_{j=1}^i t_j$，$sd_i=\sum_{j=1}^i d_j t_j$，化简得：

$$f_i=\min_{0\le j<i}\{f_j+d_i(st_i-st_j)-(sd_i-sd_j)\}$$

去掉 $\min$，利用斜率优化套路化简得：

$$f_j+sd_j=d_ist_j+f_i-d_ist_i+sd_i$$

接着直接上单调队列维护即可。

代码如下：
```
#include<cstdio>
using namespace std;
typedef long long LL;
constexpr int N=100005;
LL d[N],t[N],sd[N],st[N],f[N],tmp[N];
int q[N];
inline double X(int j){return st[j];}
inline double Y(int j){return tmp[j]+sd[j];}
inline double K(int j1,int j2){return X(j1)==X(j2)?1e18:(Y(j2)-Y(j1))/(X(j2)-X(j1));}
int main(){
	int n,m;scanf("%d%d",&n,&m);
	for(int i=1;i<=n;++i)
		scanf("%lld%lld",&d[i],&t[i]);
	d[++n]=m;
	for(int i=1;i<=n;++i){
		sd[i]=sd[i-1]+d[i]*t[i];
		st[i]=st[i-1]+t[i];
		f[i]=1ll<<60;
	}
	for(int k=1;k<=4;++k){
		for(int i=1;i<=n;++i)tmp[i]=f[i],f[i]=1ll<<60;
		int l=0,r=0;
		for(int i=1;i<=n;++i){
			while(l<r&&K(q[l],q[l+1])<=d[i])++l;
			int j=q[l];
			f[i]=tmp[j]+d[i]*(st[i]-st[j])-sd[i]+sd[j];
			while(l<r&&K(q[r-1],q[r])>=K(q[r],i))--r;
			q[++r]=i;
		}
	}
	printf("%lld\n",f[n]);
	return 0;
}
```
