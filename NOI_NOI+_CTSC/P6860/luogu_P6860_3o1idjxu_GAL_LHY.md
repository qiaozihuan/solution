#### 一些闲话

一道好玩的杜教筛练手题。但是想要转化成式子真的麻烦……~~我都不会。~~

## 算法一

直接写个暴力判断能否走满整个 $a\times b$ 的矩阵，若可以，累加（因为如果可以走满矩阵，就可以从任何一个地方起步，走到任何地方）。其中 $a,b$ 为 $1$ 的情况要减去，因为这样走不到四周的地方。时间复杂度：$O(Tn^4)$。期望得分：5 pts。
```cpp
#include<bits/stdc++.h>
#define FOR(i,u) for(ll i=G.head[u];i;i=G.nex[i])
#define lc (d<<1)
#define rc (d<<1|1)
#define ll unsigned long long
#define next(x) (x&(-x))
#define C const
using namespace std;
bool vis[1005][1005];
int dx[8]={1,1,-1,-1};
int dy[8]={1,-1,1,-1};
struct xy{
    int x,y;
}t;
int n,m,nx,ny;
bool inn(int x,int y){
    return x>=1 && y>=1 && x<=n && y<=m;
}
bool p(int a,int b){
    n=100;
    m=100;
    queue<xy>Q;
    Q.push({1,1});
    memset(vis,0,sizeof vis);
    vis[1][1]=1;
    while(Q.size()){
        t=Q.front();
        Q.pop();
        for(int i=0;i<4;i++){
            nx=dx[i]*a+t.x;
            ny=dy[i]*b+t.y;
            if(!inn(nx,ny))continue;
            if(vis[nx][ny])continue;
            vis[nx][ny]=1;
            Q.push({nx,ny});
        }
        for(int i=0;i<4;i++){
            nx=dx[i]*b+t.x;
            ny=dy[i]*a+t.y;
            if(!inn(nx,ny))continue;
            if(vis[nx][ny])continue;
            vis[nx][ny]=1;
            Q.push({nx,ny});
        }
    }
    for(int i=1;i<=a;i++){
        for(int j=1;j<=b;j++){
            if(!vis[i][j])return 0;
        }
    }
    return 1;
}//广搜
int ans;
int s(int n){
    ans=0;
    for(int a=1;a<=n;a++){
        for(int b=1;b<=n;b++){
            ans+=p(a,b);
        }
    }
    return ans-1;//解释如上
}
signed main() {
    int t,n;
    cin>>t;
    while(t--){
        cin>>n;
        cout<<s(n)<<'\n';
    }
	return 0;
}
```
## 算法二

我们打一个表，~~通过 [oeis](https://oeis.org/)~~ 发现 
$$ans(n)=(\sum_{i=1}^n \varphi(2i))-1$$ 
转化为递推式得：
$$ans(n)=ans(n-1) + \varphi(2n)$$
。线性筛后打表求答案即可。时间复杂度：$O(\max n)$。期望得分：35 pts。
```cpp
#include <bits/stdc++.h>
#define ll unsigned long long
using namespace std;
const ll N=200010;
ll phi[N],p[N],ans[N],cnt,xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx;
bool vis[N];
void getphi(ll n){
	phi[1]=1;
	for(ll i=2;i<=n;i++){
		if(!vis[i]){
			p[cnt++]=i;
			phi[i]=i-1;
		}
		for(ll j=0;i*p[j]<=n;j++){
			xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=i*p[j];
			vis[xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx]=1;
			if(i%p[j]==0){
				phi[xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx]=p[j]*phi[i];
				break;
			}else phi[xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx]=(p[j]-1)*phi[i];
		}
	}
    n>>=1;
    ans[0]=1LL<<64;
    ans[0]--;
    for(ll i=1;i<=n;i++)
        ans[i]=ans[i-1]+phi[2*i];
}
ll t,n;
int main() {
    getphi(2e5);
    cin>>t;
    while(t--){
        cin>>n;
        cout<<ans[n]<<'\n';
    }
	return 0;
}
```
## 算法三

由于数据很大，我们需要性能高过线性筛的算法，很容易想到杜教筛。考虑变形：由欧拉函数的性质可知：
$$\begin{aligned}\sum_{i=1}^n\varphi(2i)&=\sum_{i=1}^{n}(2-1)\times\varphi(i)[gcd(i,2)==1]+\sum_{i=1}^n2\times\varphi(i)[gcd(i,2)==2]\\&=\sum_{i=1}^{n}\varphi(i)[gcd(i,2)==1]+2\times\sum_{i=1}^n\varphi(i)[gcd(i,2)==2]\\&=\sum_{i=1}^{n}\varphi(i)+\sum_{i=1}^n\varphi(i)[gcd(i,2)==2]\end{aligned}$$
设 $k=\frac{i}{2}$，代入得：
$$\begin{aligned}\sum_{i=1}^n\varphi(2i)&=\sum_{i=1}^{n}\varphi(i)+\sum_{k=1}^{\lfloor \frac{n}{2} \rfloor}\varphi(2k)[gcd(2k,2)==2]\\&=\sum_{i=1}^{n}\varphi(i)+\sum_{k=1}^{\lfloor \frac{n}{2} \rfloor}\varphi(2k)\end{aligned}$$
设 $s(n)=\sum_{i=1}^n\varphi(2i)$，代入得：
$$\begin{aligned}s(n)&=\sum_{i=1}^{n}\varphi(i)+\sum_{k=1}^{\lfloor \frac{n}{2} \rfloor}\varphi(2k)\\&=\sum_{i=1}^{n}\varphi(i)+s(\lfloor \frac{n}{2} \rfloor)\end{aligned}$$
。答案为：$s(n)-1$。很显然前面的可以用杜教筛求，后面的递归求即可。（注意线性筛阈值尽量调高，否则容易超时！）
```cpp
#include<bits/stdc++.h>
#define ll unsigned long long//自然溢出
#define Code return
#define by 0
#define LHY ;
using namespace std;
void read(ll &x) {
	x=0;
	char y=getchar();
	bool flag=0;
	while(y<'0' || y>'9') {
		if(y=='-')flag=1;
		y=getchar();
	}
	while((y>='0' && y<='9')) {
		x=(x<<1)+(x<<3)+(y-'0');
		y=getchar();
	}
	if(flag)x=-x;
}
void write(ll x) {
	if(x<0) {
		putchar('-');
		x=-x;
	}
	if(x<10)putchar(x+'0');
	else {
		write(x/10);
		putchar(x%10+'0');
	}
}
ll n;
unordered_map<ll,ll>s1,s2;
const ll N=7000010;
ll phi1[N],phi2[N],p[N>>1],cnt,xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx,le;
bool vis[N];
void get(ll n){
    if(n>7000000)n=7e6;
	for(ll i=le;i<=n;i++){
		if(!vis[i]){
			p[cnt++]=i;
			phi1[i]=i-1;
		}
		for(ll j=0;i*p[j]<=n;j++){
			xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=i*p[j];
			vis[xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx]=1;
			if(i%p[j]==0){
				phi1[xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx]=p[j]*phi1[i];
				break;
			}
            phi1[xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx]=(p[j]-1)*phi1[i];
		}
	}
    for(int i=le;i<=n;i++)phi2[i]=phi2[i-1]+phi1[i];
    le=n+1;
}//线性筛，小的直接求
ll phi(ll n){
    if(n<=7000000)return phi2[n];//阈值可以调大，复杂度更低
    if(s1.count(n))return s1[n];//记忆化
    if(n&1)s1[n]=n*(n+1>>1);
    else s1[n]=(n>>1)*(n+1);
    for(ll l=2,r;l<=n;l=r+1){
        r=n/(n/l);//整除分块
        s1[n]-=phi(n/l)*(r-l+1);
    }
    return s1[n];
}//杜教筛，大的分块求
ll s(ll n){
    if(n==1)return 1;
    if(s2.count(n))return s2[n];//记忆化
    s2[n]=phi(n)+s(n>>1);//递归求 ans。
    return s2[n];
}
signed main() {
	phi2[1]=phi1[1]=1;
    le=2;
    ll t;
    read(t);
    while(t--){
        read(n);
        get(n<<1);//预处理
        write(s(n)-1);
        putchar('\n');
    }
	Code by LHY;
}
```
完结撒花！
