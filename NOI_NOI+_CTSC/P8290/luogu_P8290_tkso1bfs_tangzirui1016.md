本题解采用一问一答式的方式，且尽量贴近思考过程。

::::info[路径计数如何转化]
想必大家都知道，把两条的直链拼接在一起，来计数。
::::

::::info[现在有什么事情是很好解决的（程序大方向）]
注意答案要求的是差，我们并不知道最小值和最大值，所以要枚举一个（这里枚举最小值），**注意，为了不算重，我们必须保证取到这个最小值**。

现在路径上的每个点选数区间在 $[x,x+k]$。

- 如果钦点要达到上下界，需要记录一下是否取到上下界的限制，可以做，但是有更巧妙的方法。

下面说的区间的不卡界以 `[` 记录，卡界用 `(` 记录。  

:::info[容斥]
$$[x,x+k]-[x+1,x+k]=(x,x+k]$$

那我们现在只需要解决不钦定卡上下界的情况了。
:::

::::  

:::::info[$[x,x+k]$ 之间，每个点可以填的数的方案数]
对于点 $u$，在区间 $[\max(x,l_u),\min(x+k,r_u)]$。

那么 dp 应该呼之欲出了。 

::::info[转移]
设 $f_u$ 表示第一问 $g_u$ 表示第二问，所有以 $u$ 为头的链的答案。

设现在 $u$ 可以的选数区间为 $[l,r]$。

$$ans1=ans1+f_u\times f_v$$  

$$ans2=ans2+g_u\times f_{v}+g_v\times f_u$$  

$$f_u=f_u+(r-l+1)f_v$$  

$$g_u=g_u+g_v\times(r-l+1)+\frac{(l+r)(r-l+1)}{2}f_v$$

$ans1,ans2$ 的转移是拼接两条链的过程，$f_u,g_u$ 是拿 $u$ 和儿子链拼的一个过程。

至此，你可以获得 40pts。   

:::success[Code] 
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=205;
const ll mod=1e9+7,_2=500000004;
vector<int>e[N];
int n,k,l[N],r[N],L,R,maxn; 
ll f[N],g[N],ans1,ans2,res1,res2;
ll quick_pow(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}
void dfs(int u,int fa){
	ll p=max(L,l[u]),q=min(R,r[u]);
	ll _f=0,_g=0;
	if(p<=q) _f=(q-p+1)%mod,_g=(p+q)*_f%mod*_2%mod;
	f[u]=_f,g[u]=_g;
	ans1=(ans1+_f)%mod;
	ans2=(ans2+_g)%mod;
	for(int v:e[u]){
		if(v!=fa){
			dfs(v,u);
			ans1=(ans1+f[u]*f[v])%mod;	
			ans2=(ans2+g[u]*f[v]%mod+g[v]*f[u])%mod;
			g[u]=(g[u]+g[v]*_f%mod+_g*f[v])%mod;
			f[u]=(f[u]+_f*f[v])%mod;
		}
	}
}
pair<ll,ll> solve(int x,int y){
	if(x>y) return {0,0};
	memset(f,0,sizeof(f)),memset(g,0,sizeof(g));
	L=x,R=y,ans1=ans2=0;
	dfs(1,0);
	return {ans1,ans2};
}
int main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++) cin>>l[i]>>r[i],maxn=max(maxn,r[i]); 
	for(int i=1,x,y;i<n;i++){
		cin>>x>>y;
		e[x].push_back(y);
		e[y].push_back(x);
	}
	for(int x=1;x<=maxn;x++){
		pair<ll,ll>u=solve(x,min(x+k,maxn)),v=solve(x+1,min(x+k,maxn));
		res1=((res1+u.first-v.first)%mod+mod)%mod;
		res2=((res2+u.second-v.second)%mod+mod)%mod;
	}
	cout<<res1<<'\n'<<res2<<'\n';
	return 0;
}
```
:::

::::

:::::  

::::info[如何优化]
显然枚举最小值的话复杂度会炸。

~~题都放在这里了，那不是拉格朗日插值优化吗？~~

其实能够用拉格朗日插值优化的题需要满足一些性质：

- DP 可以写成多项式的形式，且多项式的次数并不是很大。
- DP 的结构完全固定，**状态数、转移步数**不随自变量变化，转移仅包含加法、乘法、数乘，没有随自变量变化的分支。

那我们来考察这个题目的 DP，首先它只有**转移**的时候只有加乘运算，但是一个数**每个点可以填的数的方案数在变**。   

:::info[考察多项式及其次数]
我们发现多项式会发生变化。

![](https://cdn.luogu.com.cn/upload/image_hosting/u8zpxjdo.png)

对于单个点他有三种情况（准确来说有五种）。

1. Part1，一次函数，二次函数。
2. Part2，常数函数，一次函数。
3. Part3，一次函数，二次函数。

所以我们要给 $x$ 分段（在同一段中这个点的多项式或者说函数相同）。

将所有的点分的段点记录下来，排序，那么现在每一段之间的每个点的多项式都是固定的。

那么根据上面的推导，对于 $x$ 固定的情况，整棵树的多项式第一问就是 $n$ 个一次函数相乘，多个连续 $x$ 求和后该 $x$ 的段内是 $n+1$ 次的（下面会说）。

第二问不妨考虑单点对答案的贡献，那么就是 $\sum_{u} \frac{(L_u+R_u)(R_u-L_u+1)}{2} \sum_{\text{所有经过}u\text{的路径}}\prod_{v\in \text{路径}}(R_v-L_v+1)$。
那么最多是 $2$ 次乘 $n-1$ 次的，所以是 $n+1$ 次的，这是对于枚举的一个最小值而言的。

然后我们要求的是和，所以这个应用到 $\sum_{i=1}^{n}i^k$ 这个是 $n+1$ 次的，所以每个多项式固定段内和的次数是 $n+1+1=n+2$ 次的，所以每一段内取连续的 $n+3$ 个点，然后拉格朗日插值。

注意最后别忘了容斥。时间复杂度为：单次树形 DP 是 $O(n)$ 乘每次取 $n+3$ 个点拉格朗日插值 $O(n)$ 乘段数 $O(n)$ 即为 $O(n^3)$。
:::

::::

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=205;
const ll mod=1e9+7,_2=500000004;
vector<int>e[N];
int n,k,l[N],r[N],L,R,maxn,sr[N<<2],tot; 
ll f[N],g[N],ans1,ans2,res1,res2;
ll s1[N],s2[N],per[N],suf[N],inv[N];
void upd(ll &x,ll y){
	x=(x+y)%mod;
	if(x<0) x+=mod;
}
ll quick_pow(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}
void dfs(int u,int fa){
	ll p=max(L,l[u]),q=min(R,r[u]);
	ll _f=0,_g=0;
	if(p<=q) _f=(q-p+1)%mod,_g=(p+q)*_f%mod*_2%mod;
	f[u]=_f,g[u]=_g;
	ans1=(ans1+_f)%mod;
	ans2=(ans2+_g)%mod;
	for(int v:e[u]){
		if(v!=fa){
			dfs(v,u);
			upd(ans1,f[u]*f[v]);
			upd(ans2,(g[u]*f[v]+g[v]*f[u])%mod);
			upd(g[u],(g[v]*_f+_g*f[v])%mod);
			upd(f[u],_f*f[v]);
		}
	}
}
pair<ll,ll> solve(ll op,int x,int y){
	if(x>y) return {0,0};
	for(int i=1;i<=n;i++) f[i]=g[i]=0;
	L=x,R=y,ans1=ans2=0;
	dfs(1,0);
	return {op*ans1,op*ans2};
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>k;
	inv[0]=inv[1]=1;
	for(int i=2;i<=n+3;i++) inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	for(int i=2;i<=n+3;i++) inv[i]=inv[i-1]*inv[i]%mod;
	for(int i=1;i<=n;i++){
		cin>>l[i]>>r[i],maxn=max(maxn,r[i]); 
		sr[++tot]=l[i]-k,sr[++tot]=l[i],sr[++tot]=r[i]-k,sr[++tot]=r[i];
	}
	for(int i=1,x,y;i<n;i++){
		cin>>x>>y;
		e[x].push_back(y);
		e[y].push_back(x);
	}
	sr[++tot]=1;
	sr[++tot]=maxn+1;
	sort(sr+1,sr+tot+1);
	tot=unique(sr+1,sr+tot+1)-sr-1;
	for(int i=1;i<tot;i++){
		if(sr[i+1]-sr[i]<=n+3){
			for(int x=sr[i];x<sr[i+1];x++){
				pair<ll,ll>u=solve(1,x,x+k);
				upd(res1,u.first);
				upd(res2,u.second);
			}
		}
		else{
			s1[0]=s2[0]=0,per[0]=suf[n+4]=1;
			for(int x=sr[i];x<sr[i]+n+3;x++){
				pair<ll,ll>u=solve(1,x,x+k);
				s1[x-sr[i]+1]=(s1[x-sr[i]]+u.first)%mod;
				s2[x-sr[i]+1]=(s2[x-sr[i]]+u.second)%mod;
			} 
			int X=sr[i+1]-sr[i];
			for(int i=1;i<=n+3;i++) per[i]=(per[i-1]*(X-i))%mod;
			for(int i=n+3;i>=1;i--) suf[i]=(suf[i+1]*(X-i))%mod;
			for(int i=1;i<=n+3;i++){
				ll y=per[i-1]%mod*suf[i+1]%mod*(n-3-i&1?-1:1)*inv[i-1]%mod*inv[n+3-i]%mod;
				upd(res1,s1[i]*y);
				upd(res2,s2[i]*y);
			}
		}
	}
	for(int i=1;i<tot;i++){
		if(sr[i+1]-sr[i]<=n+3){
			for(int x=sr[i];x<sr[i+1];x++){
				pair<ll,ll>u=solve(-1,x+1,x+k);
				upd(res1,u.first);
				upd(res2,u.second);
			}
		}
		else{
			s1[0]=s2[0]=0,per[0]=suf[n+4]=1;
			for(int x=sr[i];x<sr[i]+n+3;x++){
				pair<ll,ll>u=solve(-1,x+1,x+k);
				s1[x-sr[i]+1]=(s1[x-sr[i]]+u.first)%mod;
				s2[x-sr[i]+1]=(s2[x-sr[i]]+u.second)%mod;
			} 
			int X=sr[i+1]-sr[i];
			for(int i=1;i<=n+3;i++) per[i]=(per[i-1]*(X-i))%mod;
			for(int i=n+3;i>=1;i--) suf[i]=(suf[i+1]*(X-i))%mod;
			for(int i=1;i<=n+3;i++){
				ll y=per[i-1]%mod*suf[i+1]%mod*(n+3-i&1?-1:1)*inv[i-1]%mod*inv[n+3-i]%mod;
				upd(res1,s1[i]*y);
				upd(res2,s2[i]*y);
			}
		}
	}
	cout<<res1<<'\n'<<res2;
	return 0;
}
```
::::
