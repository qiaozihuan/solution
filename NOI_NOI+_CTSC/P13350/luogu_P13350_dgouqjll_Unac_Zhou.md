奶龙题。考虑计算方案数。（颠倒原父子关系）先处理所有子树内的方案数。

需要处理每个点的全局方案数。容斥掉非法状态倒推，记录此时字数外的方案数。

对于当前子节点，枚举可能的基因匹配，去掉两个子节点当前状态方案数乘积。

对于再往下的子节点，考虑做个类似懒标记，基因匹配的时候对一棵子树下传匹配系数乘另一棵子树大小。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e5+10,P=1e9+7;
ll f[N][3],t[N][3],x[N],y[N],X[3],Y[3]; 
ll d[3][3][3],g[2][2]={{1,2},{0,0}};
ll k[N],n,T,a,b; bitset<N> vs;
void e(ll &x,ll y){x=(x+y)%P;}
void E(ll &x,ll y){x=x*y%P;}
ll s(ll u)
{return (f[u][0]+f[u][1]+f[u][2])%P;}
void dfs(ll u){
	if(!x[u]){//ret
		f[u][1]=2*a*b%P;
		f[u][0]=b*b%P,f[u][2]=a*a%P;
	}else{
		dfs(x[u]),dfs(y[u]);
		for(ll i=0;i<3;i++)
		for(ll j=0;j<3;j++)
		for(ll k=0;k<3;k++){
			ll h=f[x[u]][i]*f[y[u]][j];
			e(f[u][k],h%P*d[i][j][k]);
		}
	}
	k[u]^=T; if(k[u]&2) return;
	for(ll j=0;j<2;j++) f[u][g[k[u]][j]]=0;
}
void dp(ll u,ll h){
	ll A=s(u),B=P-2,v=1; while(B)//D
	{if(B&1) E(v,A);E(A,A),B>>=1;}
	for(ll i=0;i<3;i++) E(f[u][i],v);
	if(!x[u]) return;
	for(ll i=0;i<3;i++)
	X[i]=f[x[u]][i],Y[i]=f[y[u]][i];
	ll _x=h*s(y[u])*4%P,_y=h*s(x[u])*4%P;
	for(ll i=0;i<3;i++)
	E(f[x[u]][i],_x),E(f[y[u]][i],_y);
	if(!(k[u]&2)) for(ll j=0;j<2;j++)
	t[u][g[k[u]][j]]=h;
	for(ll i=0;i<3;i++)
	for(ll j=0;j<3;j++)
	for(ll k=0;k<3;k++){
		ll T=t[u][k]; ll h=T*d[i][j][k]%P;
		ll H=(P-h*X[i]%P*Y[j]%P)%P;
		e(f[x[u]][i],H),e(t[x[u]][i],h*Y[j]);
		e(f[y[u]][j],H),e(t[y[u]][j],h*X[i]);
	}
	dp(x[u],_x),dp(y[u],_y);
}
int main(){
	scanf("%lld%lld",&n,&T);
	scanf("%lld%lld",&a,&b),b-=a;
	for(ll i=0;i<3;i++)
	for(ll j=0;j<3;j++)
	for(ll u=0;u<2;u++)
	for(ll v=0;v<2;v++)
	d[i][j][(i+u>>1)+(j+v>>1)]++;
	for(ll i=1;i<=n;i++){
		scanf("%lld",&k[i]);
		scanf("%lld%lld",&x[i],&y[i]);
		vs[x[i]]=vs[y[i]]=1;
	}
	for(ll i=1;i<=n;i++)
	if(!vs[i]) dfs(i),dp(i,1);
	for(ll i=1;i<=n;i++){
		for(ll j=2;j>=0;j--)
		printf("%lld ",f[i][j]);
		printf("\n");
	}
	return 0;
}
:::
:::info[花絮]
糖丸了，想了一整天。2026 年 bad beginning.

和去年最后一天和我自习的人比效率，惨败！写了0道OI和0页whk。
