令 $f_0=0,f_1=1,f_i=f_{i-1}+f_{i-2}$，那么 $F_i=af_{i-1}+bf_{i-2}$，因为可以发现如果将转移写成矩阵，转移矩阵还是斐波那契的转移矩阵，只有初始向量变了。

现在我们将式子改写成了 $af_{i-1}+bf_{i}\equiv 0\pmod m$，而斐波那契数列循环节本身是 $O(m)$ 级别的（可见百度百科或者维基），那么如果 $m$ 是质数，问题就变得非常简单，我们只需要预处理出所有的 $\frac {f_i}{f_{i-1}}$ 并插入到 map。

但是 $m$ 是合数可能导致逆元不存在，我们希望能解决这个问题，现在我们令 $b\leftarrow -b$，将式子移项得到 $af_{i-1}\equiv bf_i\pmod m$，先令 $a,b,m$ 都除以 $\gcd(a,b,m)$ 肯定是没有问题的。

我们知道 $\gcd(x,y)=\gcd(y-x,x)$，所以 $\gcd(f_i,f_{i-1})=1$。

那么如果令 $p=\gcd(a,m),q=\gcd(b,m)$，那么同样还有 $p=\gcd(a,f_n),q=\gcd(b,f_{i-1}),p\perp q$。

我们令两边和模数同时除以 $pq$，就可以求逆了。

按照这个过程模拟并预处理一下就行了，记 $\sigma_1(m)$ 为 $m$ 的因子和，则 $O(\sigma_1(m)\log m)$ 的时间内可以解决这个问题，非常滴美味。

```cpp
#include<bits/stdc++.h>
#define int long long
#define sec second
#define fi first

using namespace std;

const int N=2e5+10;
struct node{
	int x,y,z;node(int x=0,int y=0,int z=0):x(x),y(y),z(z){;};
	bool operator <(const node t)const{return (x==t.x)?(y==t.y?z<t.z:y<t.y):x<t.x;}
};
int n,m;map < node , int > p[N];

void exgcd(int a, int b, int &x, int &y) {if(a==1){x=1,y=0;return;}exgcd(b,a%b,y,x);y-=a/b*x;}
int inv(int a, int m) {int x,y;exgcd(a,m,x,y);return (x%m+m)%m;}
inline void init(){
	for(int i=2;i<=m;++i) if(m%i==0){
		int mod=i;int x=1,y=0;
		for(int j=0;;++j){
			if(x&&y){
				int d1=__gcd(mod,x),d2=__gcd(mod,y),d=mod/d1/d2;
				int k=((y/d2)*inv((x/d1),d)%d);
				if(!p[i][node(k,d1,d2)]) p[i][node(k,d1,d2)]=j;
			}
			swap(x,y);(y+=x)%=mod;
			if(y==0&&x==1) break;
		}
	}
}

signed main(){
	cin>>n>>m;init();
	while(n--){
		int a,b;cin>>a>>b;b=(m-b)%m;
		if(!a){cout<<"0\n";continue;}
		if(!b){cout<<"1\n";continue;}
		int g=__gcd(__gcd(a,b),m),m1=m/g;a/=g,b/=g;
		int P=__gcd(a,m1),q=__gcd(b,m1),m2=m1/P/q;
		int val=(a/P)*inv((b/q),m2)%m2;
		if(p[m1].find(node(val,q,P))!=p[m1].end()) cout<<p[m1][node(val,q,P)]<<'\n';
		else cout<<"-1\n";
	}
	return 0;
}

```
