主要难点在于算生成树边权和。

看到 `gcd` 很容易想到我们可以反演，设 $f_i$ 表示 `gcd` 为 $i$ 的倍数（包含 $i$）的生成树权值之和，那么我们就可以在 $V\ln V$ 的时间内完成反演。

考虑怎么算这个东西，这里有一个算权值和的 trick，因为我们一般用行列式算的是生成树权值之积，所以我们考虑将原来矩阵内的数换成一个一次函数，也就是 $(ax+b)$，每次乘法都是一次函数相乘并且舍去二次项。这时我们将每条边的权值设为 $(wx+1)$，那么最后一次项的系数就是最后的答案。

这里重新定义一下基本运算：

加：两个元素分别加。

减：两个元素分别减。

乘：我们省去了二次项，所以是 $(a,b)\times (a',b')=(ab'+a'b,bb')$。

除：转化一下成为要找到 $(x,y)$ 使得 $(a,b)=(a',b')\times(x,y)$。推一下就成为了 $(x,y)=(\frac{a}{b'}+\frac{a'b}{b'^2},\frac{b}{b'})$。

由于模数是质数，所以我们可以直接求逆元。

时间复杂度是 $O(V\ln V+Vn^3)$，实际上当边的个数小于 $n-1$ 时我们不用去 $n^3$ 算，所以是跑不满的，稳过。


```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1005,mod=998244353,V=152505;
int n,m;
struct edge{
	int u,v,w;
}e[Maxn];
vector<edge>p[V+5];
inline int ksm(int a,int k){
	int res=1;for(;k;k>>=1,a=1ll*a*a%mod)if(k&1)res=1ll*res*a%mod;
	return res;
}
int inv;
struct node{
	int a,b;
	inline node operator+(const node&p)const{return {(a+p.a)%mod,(b+p.b)%mod};}
	inline node operator-(const node&p)const{return {(a-p.a+mod)%mod,(b-p.b+mod)%mod};}
	inline node operator*(const node&p)const{return {(1ll*a*p.b+1ll*b*p.a)%mod,1ll*b*p.b%mod};}
	inline node operator/(const node&p)const{return {(1ll*a*inv-1ll*p.a*b%mod*inv%mod*inv%mod+mod)%mod,1ll*b*inv%mod};}
}a[33][33];
inline void add(int u,int v,int w){
	a[u][v]=a[u][v]-(node){w,1};a[v][v]=a[v][v]+(node){w,1};
}
inline int calc(int id){
	if(p[id].size()<n-1)return 0;
	memset(a,0,sizeof a);
	for(edge tmp:p[id])add(tmp.u,tmp.v,tmp.w),add(tmp.v,tmp.u,tmp.w);
	node ans={0,1};
	for(int i=2;i<=n;i++){
		int now=0;
		for(int j=i;j<=n;j++)if(a[j][i].b)now=j;
		if(!now)return 0;
		if(i!=now){
			swap(a[i],a[now]);ans.a=-ans.a;ans.b=-ans.b;
		}
		inv=ksm(a[i][i].b,mod-2);
		for(int j=i+1;j<=n;j++){
			node d=a[j][i]/a[i][i];
			for(int k=i;k<=n;k++)a[j][k]=a[j][k]-d*a[i][k];
		}
	}ans.a=(ans.a+mod)%mod;ans.b=(ans.b%mod+mod)%mod;
	for(int i=2;i<=n;i++)ans=ans*a[i][i];
	return ans.a;
}
int f[V];
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	n=read();m=read();
	for(int i=1;i<=m;i++){
		e[i]={read(),read(),read()};
		for(int j=1;j*j<=e[i].w;j++){
			if(e[i].w%j)continue;
			p[j].push_back(e[i]);
			if(j*j!=e[i].w)p[e[i].w/j].push_back(e[i]);
		}
	}int ans=0;
	for(int i=V;i;i--){
		f[i]=calc(i);
		for(int j=i*2;j<=V;j+=i)f[i]=(f[i]-f[j]+mod)%mod;
		ans=(ans+1ll*i*f[i])%mod;
	}printf("%d\n",ans);
	return 0;
}


```
