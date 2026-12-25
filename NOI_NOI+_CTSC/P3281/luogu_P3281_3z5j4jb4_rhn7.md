这是一道非常恶心的数位 dp，本蒟蒻整了好久终于过了，发篇题解纪念一下。

按照数位 dp 一般套路，定义 $f_{x,lim,ld}$ 表示从低到高第 $x$ 位（$>x$ 的位确定，$\le x$ 的位不确定），确定的位是否贴着边界为 $lim$，确定的位是否都是零为 $ld$，不确定的位的子串和之和是多少。

容易发现 $f_{x,lim,ld}$ 一定从 $f_{x-1,lim\&[i=up],ld\&[i=0]}$ 转移过来，他俩相差以 $x$ 为起点的子串之和，我们把它记为 $g_{x,lim,ld}$。

$f_{x,lim,ld}\mathrel{+}=f_{x-1,lim\&[i=up],ld\&[i=0]}+g_{x,lim,ld}$

容易发现 $g_{x,lim,ld}$ 也一定从 $g_{x-1,lim\&[i=up],ld\&[i=0]}$ 转移过来，他俩相差第 $x$ 位接在开头后所产生的贡献。

$g_{x,lim,ld}\mathrel{+}=g_{x-1,lim\&[i=up],ld\&[i=0]}+\sum_{t=1}^{x-1}b^t×i×k$

这里的 $k$ 就是填数的方案数，也是所有可能的数字个数，我们把他记为 $h_{x,lim,ld}$，对于所有可能的数字个数，第 $x$ 位都会产生 $\sum_{t=1}^{x-1}b^t×i$ 的贡献。

$h$ 就很好推了：$h_{x,lim,ld}\mathrel{+}=h_{x-1,lim\&[i=up],ld\&[i=0]}$

数位 dp 用记忆化搜索实现比较方便，注意前导零时只转移 $f$，不然会产生重复计算。最终答案就是 $sum(r)-sum(l-1)$，$l-1$ 用高精减，要特判 $l=0$ 的情况，否则会被 hack，你用 $sum(r)-sum(l)+cal(l)$ 也行。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e5+5,P=20130427;
ll b,n,m,t,B[N],s[N],L[N],R[N];
struct Node{
	ll f,g,h;
} dp[N][2][2];
Node dfs(ll *p,ll x,ll lim,ll ld){
	if(!x) return {0,0,1};//x==0时默认h=1（0也是一个数），不然最后f,g,h就都是零了 
	if(dp[x][lim][ld].f!=-1) return dp[x][lim][ld];//记忆化 
	Node res={0,0,0};
	ll up=lim?p[x]:b-1;//b-1一定不要习惯的写成9 
	for(ll i=0;i<=up;i++){
		Node t=dfs(p,x-1,lim&&i==up,ld&&!i);//把[p][x-1][lim&&i==up][ld&&!i]的f,g,h都存下来 
		if(ld&&!i){(res.f+=t.f)%=P;continue;}//注意前导零时只转移f
		ll G=t.g+t.h*s[x-1]%P*i;
		(res.f+=t.f)%=P;(res.h+=t.h)%=P;(res.g+=G)%=P;//转移
	}
	(res.f+=res.g)%=P;//记得最后加上g 
	return dp[x][lim][ld]=res;
}
ll cal(ll *p,ll l){
	memset(dp,-1,sizeof(dp));//初始化成-1 
	return dfs(p,l,1,1).f;
}
int main(){
	cin>>b>>n;
	for(ll i=n;i;i--) cin>>L[i];//倒着读L和R比较方便 
	cin>>m;
	for(ll i=m;i;i--) cin>>R[i];
	L[1]--;
	for(ll i=1;i<=n;i++) if(L[i]<0) L[i]+=b,L[i+1]--;//高精减 
	B[0]=s[0]=1;
	for(ll i=1;i+5<=N;i++) B[i]=B[i-1]*b%P,s[i]=s[i-1]+B[i];//预处理b的幂，以及b的幂的前缀和 
	cout<<(cal(R,m)-cal(L,n)*(L[2]!=-1)+P)%P;//L[2]==-1时L就是-1，把sum(-1)当成0就行 
	return 0;
}
```

恭喜你喜获 50pts，因为计算过程中要枚举第 $x$ 位填的数字 $i$，所以时间复杂度是 $\Omicron(nb)$ 的，会超时，需要优化。

我们发现当 $i\in[1,up-1]$ 时，$lim$ 和 $up$ 都是零，也就是说所有的 $f$ 值都一样，所有的 $g$ 值都一样，所有的 $h$ 值也一样。$g$ 转移时的 $\sum_{t=1}^{x-1}b^t×i$ 用等差数列求和解决，剩下的直接 $×(up-1)$。$i=0,up$ 时单独处理就行。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e5+5,P=20130427;
ll b,n,m,t,B[N],s[N],L[N],R[N];
struct Node{ll f,g,h;} dp[N][2][2];
Node dfs(ll *p,ll x,ll lim,ll ld){
	if(!x) return {0,0,1};//x==0时默认h=1（0也是一个数），不然最后f,g,h就都是零了 
	if(dp[x][lim][ld].f!=-1) return dp[x][lim][ld];//记忆化 
	Node res={0,0,0};
	ll up=lim?p[x]:b-1;//b-1一定不要习惯的写成9 
	for(ll i=0;i<=up;i+=max(1ll,up)){
		Node t=dfs(p,x-1,lim&&i==up,ld&&!i);//把[p][x-1][lim&&i==up][ld&&!i]的f,g,h都存下来 
		//0和up的转移 
		if(ld&&!i){(res.f+=t.f)%=P;continue;}//注意前导零时只转移f
		(res.f+=t.f)%=P;(res.h+=t.h)%=P;
		(res.g+=t.g+t.h*s[x-1]%P*i)%=P;
	}
	Node t=dfs(p,x-1,0,0);
	if(up>1){
		//[1,up-1]的转移，注意前面要判up>1，不然会出现负数 
	    (res.g+=(up-1)*t.g+t.h*s[x-1]%P*(up*(up-1)/2%P))%=P;//up*(up-1)/2就是求1+2+...+up-1，其他都是乘up-1 
	    (res.f+=(up-1)*t.f)%=P;(res.h+=(up-1)*t.h)%=P;
	}
	(res.f+=res.g)%=P;//记得最后加上g 
	return dp[x][lim][ld]=res;
}
ll cal(ll *p,ll l){
	memset(dp,-1,sizeof(dp));//初始化成-1 
	return dfs(p,l,1,1).f;
}
int main(){
	cin>>b>>n;
	for(ll i=n;i;i--) cin>>L[i];//倒着读L和R比较方便 
	cin>>m;
	for(ll i=m;i;i--) cin>>R[i];
	L[1]--;
	for(ll i=1;i<=n;i++) if(L[i]<0) L[i]+=b,L[i+1]--;//高精减
	B[0]=s[0]=1;
	for(ll i=1;i+5<=N;i++) B[i]=B[i-1]*b%P,s[i]=(s[i-1]+B[i])%P;//预处理b的幂，以及b的幂的前缀和 
	cout<<(cal(R,m)-cal(L,n)*(L[2]!=-1)+P)%P;//L[2]==-1时L就是-1，把sum(-1)当成0就行 
	return 0;
}
```
~~如果你觉得写的好的话，点个赞再走呗~~
