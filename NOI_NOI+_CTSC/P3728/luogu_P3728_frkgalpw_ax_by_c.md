考虑子序列自动机，需要找出从超级起点出发字典序第 $k$ 小的路径，dp 求出以每个点为起点的路径条数后按位贪心即可。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define repll(i,l,r) for(ll i=(l),qwp=(r);i<=qwp;i++)
#define perll(i,r,l) for(ll i=(r),qwp=(l);i>=qwp;i--)
#define pb push_back
#define ins insert
#define clr clear
#define ers(S,X) (S).erase((S).find((X)))
#define uset unordered_set
#define umap unordered_map
#define mset multiset
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef long long ll;
typedef double db;
constexpr int intinf=1e9;
constexpr int N=1e6+5;
constexpr int M=26;
int n,k,f[N],nxt[N][M];
char a[N];
void slv(int _csid,int _csi){
    scanf("%d%d%s",&n,&k,a+1);
    f[n]=1;
    per(i,n-1,0){
        rep(j,0,25)nxt[i][j]=nxt[i+1][j];nxt[i][a[i+1]-'a']=i+1;
        f[i]=1;
        rep(j,0,25)f[i]=min(f[i]+f[nxt[i][j]],intinf);
    }
    int u=0;
    while(k){
        rep(j,0,25)if(nxt[u][j]){
            if(k>f[nxt[u][j]])k-=f[nxt[u][j]];
            else{k--,u=nxt[u][j],putchar('a'+j);break;}
        }
    }
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=-1;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	// scanf("%d",&csid);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!="")freopen((__name+".in").c_str(),"r",stdin),freopen((__name+".out").c_str(),"w",stdout);
	ax_by_c::main();
	return 0;
}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
:::
