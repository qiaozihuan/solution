### 题意：

用点或环覆盖整个图，求最小代价。

### 思路：

先用 Floyd 求出 $W_{i,j}$ 表示 $i \to j$ 的最短路。

我们需要使得任意一点都在至少一个环中，注意到仅当所有点的出度和入度都大于等于 $1$ 时，所有点都会在环上。

那么考虑拆点，将 $i$ 拆为 $(i,i+n)$；对于 $i \to j+n$ 的边权为 $W_{i,j}$；对于 $i \to i+n$ 的边权为 $a_i$。

那么就相当于求二分图最小权完美匹配，将边权转为负数，然后跑 KM 即可。

时间复杂度为 $O(N^3)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define full(l,r,x) for(auto it=l;it!=r;it++) (*it)=x
using namespace std;
typedef long long ll;
typedef double db;
const ll N=505,INF=1e18;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
ll n,m,x,y,z,ans;
ll A[N],a[N],lx[N],ly[N],fa[N],s[N];
ll W[N][N];
bool f[N];
void bfs(ll h){
	ll x=0,u=0,id=0,t;
	a[x]=h;
	while(a[x]){
		f[x]=1;
		u=a[x];
		t=INF;
		for(int v=1;v<=n;v++){
			if(f[v])
			  continue;
			if(s[v]>lx[u]+ly[v]-W[u][v]){
				s[v]=lx[u]+ly[v]-W[u][v];
				fa[v]=x;
			}
			if(s[v]<t){
				t=s[v];
				id=v;
			}
		}
		for(int i=0;i<=n;i++){
			if(f[i]){
				lx[a[i]]-=t;
				ly[i]+=t;
			}
			else
			  s[i]-=t;
		}
		x=id;
	}
	while(x){
		a[x]=a[fa[x]];
		x=fa[x];
	}
}
void KM(){
	ans=0;
	full(lx+1,lx+n+1,0);
	full(ly+1,ly+n+1,0);
	full(a+1,a+n+1,0);
	for(int i=1;i<=n;i++){
		full(f+1,f+n+1,0);
		full(fa+1,fa+n+1,0);
		full(s+1,s+n+1,INF);
		bfs(i);
	}
	for(int i=1;i<=n;i++)
	  ans+=W[a[i]][i];
}
int main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++){
		full(W[i]+1,W[i]+n+1,INF);
	    A[i]=read();
	}
	while(m--){
		x=read(),y=read(),z=read();
		W[x][y]=z;
	}
    for(int k=1;k<=n;k++)
      for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
          if(W[i][k]!=INF&&W[k][j]!=INF)
            if(W[i][j]>W[i][k]+W[k][j])
              W[i][j]=W[i][k]+W[k][j];
    for(int i=1;i<=n;i++)
      W[i][i]=A[i];
    for(int i=1;i<=n;i++)
      for(int j=1;j<=n;j++)
	    W[i][j]*=-1; 
	KM();
	write(-ans);
	return 0;
}
```
