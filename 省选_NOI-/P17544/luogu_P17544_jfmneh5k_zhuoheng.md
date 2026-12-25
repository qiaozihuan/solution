首先我们考虑这个题的选择路径应当长什么样子。                         
一定是两个人一起走一段路，然后再分别独自选走某些商品。            
那两个人一起走的那一段路一定可以全部放到最前面先选完，不选的的部分可以都放到最后。

考虑独自选走部分的商品。若满足 $c_{i-1}<c_i$，则一定无法满足他们分别被两人选走。所以先对整体按照 $c_i$ 降序排序。排完序后的处理顺序一定可以达到最优。                 
后面的部分就是背包。三维 $f_{i,j,k}$ 分别表示一起走的路还剩下多少，分别走的。            
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define pll pair<ll,ll>
#define fir first
#define sec second
#define e_b emplace_back
#define zzz ios::sync_with_stdio(0),cin.tie(0)
using namespace std;
const int N=160;
int n,A,B;
struct node{
	int a,b,c;
}z[N];
bool cmp(node x,node y){return x.c>y.c;}
ll f[N][N][N];
void solve(){
	cin>>n>>A>>B;
	for(int i=1;i<=n;i++)cin>>z[i].c>>z[i].a>>z[i].b;
	sort(z+1,z+n+1,cmp);
	memset(f,-0x3f,sizeof f);
	for(int i=0;i<=min(A,B);i++)f[i][A-i][B-i]=0;
	for(int x=1;x<=n;x++)
		for(int i=0;i<=min(A,B);i++)
			for(int j=0;j+i<=A;j++)
				for(int k=0;k+i<=B;k++){
					if(i>=z[x].c)f[i-z[x].c][j][k]=max(f[i-z[x].c][j][k],f[i][j][k]+z[x].a+z[x].b);
					if(j>=z[x].c&&z[x].c>k)f[i][j-z[x].c][k]=max(f[i][j-z[x].c][k],f[i][j][k]+z[x].a);
					if(k>=z[x].c&&z[x].c>j)f[i][j][k-z[x].c]=max(f[i][j][k-z[x].c],f[i][j][k]+z[x].b);
				}
	ll ans=0;
	for(int j=0;j<=A;j++)
		for(int k=0;k<=B;k++)
			ans=max(ans,f[0][j][k]);
	cout<<ans<<'\n';
	
}
signed main(){
	zzz;solve();
}

```
