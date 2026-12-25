根据题意，很容易写出
dp
的状态。令
$f_i$
表示
$b_k$
为
$i$
时的方案数，又根据
$\forall i \in [2,k],b_i \in [b_{i-1}+1,b_{i-1} \times 2]$
的题意，很容易得到状态转移方程
$f_i=\sum\limits_{j=\lceil\frac{i}{2}\rceil}^{i-1}f_j$。观察方程，显然可以使用前缀和优化。具体地，令
$g_i=\sum\limits_{j=1}^if_j$，则有
$f_i=g_{i-1}-g_{\lceil\frac{i}{2}\rceil-1}$。到此，时间复杂度已被优化至
$O(n)$，但这空间显然是开不下的。考虑继续优化。

继续观察状态转移方程
$f_i=g_{i-1}-g_{\lceil\frac{i}{2}\rceil-1}$。不难发现，随着
$i$
的升序，$g_{i}$
完全可以只用一个变量动态更新。具体地，令
$v=g_{i-1}$，求出
$f_i$
后让
$v\gets v+f_i$
即可。

现在只需要优化
$g_{\lceil\frac{i}{2}\rceil-1}$
即可。不难发现，该状态涉及跨越不同长度的前缀和，难以用一个变量维护。怎么办？再求一次呗！当然，只有傻子才会每次重新求。注意到随
$i$
的递增，$\lceil\frac{i}{2}\rceil-1$
也是单调递增的。考虑维护一个新指针，就表示
$g_{\lceil\frac{i}{2}\rceil-1}$
的大小。不可避免地，随该指针的移动，我们还要求出
$f_{\lceil\frac{i}{2}\rceil}$
的值，怎么办？再如法炮制开一个指针呗。

注意到每次开一个新指针，对应的
$i$
都会除以
$2$，所以指针规模为
$O(\log(n))$，空间复杂度对了。再看时间复杂度，考虑计算每个指针的移动次数，发现总体规模是
$O(\sum\frac{n}{2^i})=O(n)$
的，显然正确。

做完了。~虽然但是，是次劣解。~
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 1000010
const int mod=1e9+7; 
int n,m,a[N],pos[35],now[35];
ll sum[35],ans;
ll logn_point(int x,int k){
	if(k<a[1])return 0;
	while(pos[x]<k){
		++pos[x];
		int nw=(sum[x]-logn_point(x+1,(pos[x]-1)/2))%mod;
		if(now[x]<=m&&pos[x]==a[now[x]])++nw,++now[x];
		(sum[x]+=nw)%=mod;
	}
	return sum[x];
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;for(int i=1;i<=m;i++)cin>>a[i];
	for(int i=1;i<=30;i++)pos[i]=a[1],sum[i]=1,now[i]=2;
	int nw;
	for(int i=a[1]+1;i<=n;i++){
		++pos[1];
		nw=(sum[1]-logn_point(2,(i-1)/2)+mod)%mod;
		if(now[1]<=m&&i==a[now[1]])++nw,++now[1];
		(sum[1]+=nw)%=mod;
	}
	cout<<nw;
	return 0;
}
```
