# P4455 [CQOI2018] 社交网络
## 题意
求解以 $1$ 为根节点的有向图生成外向树数量。
## 前置知识
### 矩阵与行列式
设 $\det(A)$ 表示矩阵 $A$ 的行列式。

1、若矩阵 $A$、$D$ 是方阵，则方阵 $\begin{bmatrix}A&B\\0&D\end{bmatrix}$ 的行列式为 $\det(A)\times\det(D)$。其中 $B$ 为任意方阵，$0$ 为全 $0$ 方阵。

2、方阵的两行交换，则行列式变号。

3、用矩阵的一行减去另一行的倍数，行列式不变。

4、对于上三角形矩阵 $A$，则 $\det(A)$ 为矩阵 $A$ 对角线上元素之积。

想要求解 $\det(A)$，只需用 $2$、$3$ 性质将矩阵 $A$ 转为上三角形矩阵，再套用性质 $4$ 即可。

### 基尔霍夫矩阵生成外向树数量
$$\begin{aligned}
  D_{i,j} &= \begin{cases}
    0 & i\ne j\\
    \text{连向 }i\text{ 的边权和} & i=j
  \end{cases}
  \\
  A_{i,j}&=\begin{cases}
    \text{从 }i\text{ 连向}j\text{的边权和} &i\ne j\\
    0 & i=j
  \end{cases}
\end{aligned}$$
## 题目解析
构造行列式矩阵，由于最后的行列式矩阵边长是 $n-1$ 的，所以先将 $n$ 的值减 $1$。

因为 $n$ 减 $1$ 了，所以 $u,v$ 也要减 $1$。

然后每次连边，因为是有向图，所以连一次即可。

注意这题**没有权值**，要设权值为 $1$ 进行计算。
## 代码
```cpp
#include<bits/stdc++.h>
#define ll long long 
using namespace std;
const ll mod=1e4+7;
const int N=255;
ll qpow(ll a,ll b){
    ll ans=1;
    while(b){
        if(b&1)    ans=ans*a%mod;
        a=a*a%mod,b>>=1;
    }return ans%mod;
}ll inv(ll x){return qpow(x,mod-2);}
struct node{
    int u,v,w;
    node(int _u=0,int _v=0,int _w=0){u=_u,v=_v,w=_w;}
}edge[10005];
int n,m;
ll a[N][N];
ll det(){
    ll ans=1;
    for(int i=1;i<=n;i++){//枚举列
        int now=-1;
        for(int j=i;j<=n;j++){//枚举行
            if(a[j][i]){
                now=j;
                break;
            }
        }if(now==-1)    continue;
        if(now!=i){
            for(int j=1;j<=n;j++) swap(a[now][j],a[i][j]);
            ans=-ans;
        }ll ia=inv(a[i][i]);
        for(int j=i+1;j<=n;j++){//枚举行
            ll t=a[j][i]*ia%mod;
            for(int k=1;k<=n;k++) a[j][k]=(a[j][k]-a[i][k]*t%mod+mod)%mod;
        }
    }for(int i=1;i<=n;i++) (ans*=a[i][i])%=mod;
    return (ans+mod)%mod;
}int main(){
    scanf("%d%d",&n,&m);n--;
	while(m--){
		int u,v;
		scanf("%lld%lld",&u,&v);
		u--,v--;
		(a[u][u]+=1)%=mod;
		(a[u][v]-=1)%=mod;
	}printf("%lld",det());
    return 0;
}
```
