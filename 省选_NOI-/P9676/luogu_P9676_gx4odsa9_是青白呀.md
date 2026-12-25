性质题。

首先，需要观察到的性质是：对于一个维度，我们一旦学习之后，就不会让它再次降低到 $0$，原因是降低到 $0$ 不如不学习，一直维持初始状态。

于是可以设出 dp：设 $f_{i,j,k,1/2/3}$ 表示考虑到第 $i$ 天，这一天提升的项目编号是 $1/2/3$，另两个项目中编号较小的一个已经有 $j$ 天没提升了；另一个已经有 $k$ 天没有提升的最大熟练度和。我们枚举下一天选哪个项目，利用 $j=0,k=0$ 的状态记录另外两个项目是否被提升过，并据此求出这一天的熟练度和变化量。注意这里是不需要考虑对 $0$ 取 $\max$ 的操作的，原因是根据上面提到的性质，不合法的操作一定不优。此时复杂度 $O(n^3)$。

考虑优化。对于某个项目，假设其连续 $2x$ 天没有被提升过，则总熟练度会减少 $\frac{2x(2x+1)}{2}=2x^2+x$；若我们选择最中间的一天转为选择这个项目，设这一天原来的熟练度增加量为 $y$，则总熟练度会减少 $y+2\times \frac{x(x+1)}{2}=x^2+x+y$。联立解不等式得 $x>\sqrt y$，也即一个项目被连续 $2\sqrt y$ 天以上不提升一定是不优的。$y$ 的上界显然为 $\max a_{i,j}$，则 $j,k$ 不会超过 $2\sqrt{\max a_{i,j}}$。此时复杂度变为 $O(nV)$，可以通过。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long
#define double long double
#define qingbai 666
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=1005,M=1e6+5,S=(1<<15)+5,inf=(ll)1e18+7,mo=998244353;
const double eps=1e-8;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int T;
int n,a[N][3];
int f[2][205][205][3];
void getmax(int &x,int v){
    x=max(x,v);
}
void solve(){
    read(n);
    int maxn=0;
    rep(i,1,n){
        rep(j,0,2)
            read(a[i][j]),maxn=max(maxn,a[i][j]);
    }
    int upp=2*ceil(sqrt(maxn));
    rep(j,0,upp){
        rep(k,0,upp){
            rep(l,0,2)
                f[0][j][k][l]=-inf;
        }
    }
    f[0][0][0][1]=0;
    rep(i,0,n-1){
        int nwi=i&1;
        rep(j,0,upp){
            rep(k,0,upp){
                rep(l,0,2)
                    f[nwi^1][j][k][l]=-inf;
            }
        }
        rep(j,0,upp){
            rep(k,0,upp){
                rep(l,0,2){
                    if(f[nwi][j][k][l]<0)continue;
                    int trans[3];
                    trans[l]=(!i?0:1),trans[(l+1)%3]=j,trans[(l+2)%3]=k;
                    if(j)trans[(l+1)%3]++;
                    if(k)trans[(l+2)%3]++;//j,k 是 0 说明这个还没被选过
                    rep(x,0,2)
                        getmax(f[nwi^1][trans[(x+1)%3]][trans[(x+2)%3]][x],f[nwi][j][k][l]+a[i+1][x]-trans[(x+1)%3]-trans[(x+2)%3]);
                }
            }
        }
    }
    int ans=0;
    rep(j,0,upp){
        rep(k,0,upp){
            rep(l,0,2)
                ans=max(ans,f[n&1][j][k][l]);
        }
    }
    printf("%lld\n",ans);
}
signed main(){
    read(T);
    while(T--)
        solve();
    return 0;
}
```
