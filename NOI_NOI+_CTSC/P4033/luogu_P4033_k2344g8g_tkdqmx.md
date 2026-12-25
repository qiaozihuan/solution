将花园的每个格子看作一个点，将花园外也看做一个点 $u$。

对于每个格子，如果指向的其它格子，就向对应格子连边，指向花园外就向 $u$ 连边。

如果一个格子没有箭头，就向四个方向各连一条边。

然后发现题目要求的就是以 $u$ 为根的根向生成树数目，上矩阵树定理即可。

但是我们如果直接将每个格子看做一个点，时间复杂度 $O(n^3m^3)$ 是爆炸的，所以考虑优化。

发现一个不定向点确定好向哪边走后到达的下个不定向点是确定的。

所以只保留不定向的点，记搜一下下个不定向点是谁复杂度就是 $O(k^3)$ 正确的了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 305
#define int long long
#define del(x,y) (x)=((x)-(y)+mod)%mod
char ch[N][N];
bool vis[N][N];
const int mod=1000000007;
const int dx[]={0,0,1,-1},dy[]={1,-1,0,0};
int t,n,m,cnt,ans,A[N][N],D[N][N],L[N][N],f[N][N],num[N][N];
int quick_pow(int x,int y,int res=1){
	for(;y;x=x*x%mod,y>>=1)  if(y&1)  res=res*x%mod;
	return res;
}
int inv(int x){return quick_pow(x,mod-2);}
void add(int x,int y){D[x][x]++,A[x][y]++;}
int getnext(int i,int j){
	if(!i||!j||i>n||j>m)  return f[i][j]=0;
	if(ch[i][j]=='.')  return f[i][j]=num[i][j];
	if(f[i][j]!=-1)  return f[i][j];
	if(vis[i][j])  return -1;vis[i][j]=1;
	if(ch[i][j]=='L')  return f[i][j]=getnext(i,j-1);
	if(ch[i][j]=='R')  return f[i][j]=getnext(i,j+1);
	if(ch[i][j]=='U')  return f[i][j]=getnext(i-1,j);
	if(ch[i][j]=='D')  return f[i][j]=getnext(i+1,j);
}
void solve(){
	for(int i=1;i<=cnt;i++)  fill(D[i],D[i]+cnt+1,0);
	for(int i=1;i<=cnt;i++)  fill(A[i],A[i]+cnt+1,0);
	cin>>n>>m,cnt=0,ans=1;
	for(int i=1;i<=n;i++)  for(int j=1;j<=m;j++){
		cin>>ch[i][j];
		if(ch[i][j]=='.')  num[i][j]=++cnt;
	}
	for(int i=1;i<=n;i++)  fill(f[i]+1,f[i]+m+1,-1);
	for(int i=1;i<=n;i++)  fill(vis[i]+1,vis[i]+m+1,0);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++)  for(int k=0;k<4;k++){
			int tmp=getnext(i+dx[k],j+dy[k]);
			if(tmp==-1)  return cout<<"0\n",void();
			if(ch[i][j]=='.')  add(num[i][j],tmp);
		}
	}
	for(int i=1;i<=cnt;i++)
		for(int j=1;j<=cnt;j++)
			L[i][j]=(D[i][j]-A[i][j]+mod)%mod;
	for(int i=1;i<=cnt;i++){
		int pos=i;
		while(pos<cnt&&!L[pos][i])  pos++;
		if(pos!=i)  swap(L[pos],L[i]),ans=mod-ans;
		for(int j=i+1;j<=cnt;j++){
			int tmp=L[j][i]*inv(L[i][i])%mod;
			for(int k=i;k<=cnt;k++)
				del(L[j][k],L[i][k]*tmp%mod);
		}
		ans=ans*L[i][i]%mod;
	}
	return cout<<ans<<"\n",void();
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	cin>>t;while(t--)  solve();
}
```
