积性函数：$\gcd(x,y)=1$ 时 $f(xy)=f(x)f(y)$。

$f\ast g$ 指狄利克雷卷积，即 $(f\ast g)(i)=\sum_{j\mid i}f(j)g(\frac{i}{j})$。

快速求积性函数前缀和 $S(n)=\sum_{i=1}^{n}f(i)$。

构造函数 $g$，使得：

- 能快速求 $g$ 前缀和。

- 能快速求 $f\ast g$ 的前缀和。

则 $g(1)S(n)=\sum_{i=1}^{n}g(1)f(i)=\sum_{i=1}^{n}((f\ast g)(i)-\sum_{2\le j,j\mid i}f(\frac{i}{j})g(j))=\sum_{i=1}^{n}(f\ast g)(i)-\sum_{i=2}^{n}g(i)S(\lfloor\frac{n}{i}\rfloor)$。

使用整除分块计算后面的值，因为 $\lfloor\frac{\lfloor\frac{n}{x}\rfloor}{y}\rfloor=\lfloor\frac{n}{xy}\rfloor$ 所以状态数是 $O(n^{\frac{1}{2}})$，直接记忆化是 $O(n^{\frac{3}{4}})$。

使用线性筛预处理出 $n^{\frac{2}{3}}$ 内的结果，时间复杂度变为 $O(n^{\frac{2}{3}})$。

证明什么的我肯定不会关心啦。

对于本题，我们知道 $\varphi \ast 1 = id,\mu \ast 1 =\varepsilon$，显然可以快速求 $1,id,\varepsilon$ 的前缀和，于是做完了。

注：$1(x)=1,id(x)=x,\varepsilon(x)=[x=1]$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(l),pwq=(r),i=qwp;i<=pwq;i++)
#define per(i,r,l) for(int qwp=(l),pwq=(r),i=pwq;i>=qwp;i--)
#define repll(i,l,r) for(ll qwp=(l),pwq=(r),i=qwp;i<=pwq;i++)
#define perll(i,r,l) for(ll qwp=(l),pwq=(r),i=pwq;i>=qwp;i--)
#define pb push_back
#define ins insert
#define clr clear
using namespace std;
namespace ax_by_c{
typedef long long ll;
const int B=1664510;
bool mk[B+5];
int p[B+5],pc;
ll phi[B+5],mu[B+5];
void Init(int n){
    mk[1]=1;
    phi[1]=1,mu[1]=1;
    rep(i,2,n){
        if(!mk[i])p[++pc]=i,phi[i]=i-1,mu[i]=-1;
        for(int j=1;j<=pc&&i*p[j]<=n;j++){
            mk[i*p[j]]=1;
            if(i%p[j]==0){
                phi[i*p[j]]=phi[i]*p[j];
                mu[i*p[j]]=0;
                break;
            }
            else{
                phi[i*p[j]]=phi[i]*(p[j]-1);
                mu[i*p[j]]=-mu[i];
            }
        }
    }
    rep(i,1,n)phi[i]+=phi[i-1],mu[i]+=mu[i-1];
}
unordered_map<ll,ll>visphi,vismu;
ll Sphi(ll n){
    if(n<=B)return phi[n];
    if(visphi.count(n))return visphi[n];
    ll res=(ll)(n+1)*n/2;
    for(ll l=2;l<=n;l++){
        ll r=n/(n/l);
        res-=Sphi(n/l)*(r-l+1);
        l=r;
    }
    return visphi[n]=res;
}
ll Smu(ll n){
    if(n<=B)return mu[n];
    if(vismu.count(n))return vismu[n];
    ll res=1;
    for(ll l=2;l<=n;l++){
        ll r=n/(n/l);
        res-=Smu(n/l)*(r-l+1);
        l=r;
    }
    return vismu[n]=res;
}
void slv(int _csid,int _csi){
    ll n;
    scanf("%lld",&n);
    printf("%lld ",Sphi(n));
    printf("%lld\n",Smu(n));
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=0;
	// scanf("%d",&csid);
	scanf("%d",&T);
    Init(B);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
/*
g++ -std=c++17 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
