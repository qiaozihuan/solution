好题。

如果没有初始的代价 $t$，那么对于每种轮胎其代价关于使用圈数是单调的。直接做一个归并排序，取前 $m$ 大之和就行了。

可以有了 $t$ 之后，相当于对于第一次的代价进行了 $+t$，这样子本来单调递增的一系列点中的第一个点发生了抬升，出现了一个悬浮点，也就不满足单调性了。我们就无法执行上述的归并排序的贪心了。

但是由于有 $x^2$ 这一项这个点列的增长速度是很快的，经过 $O(\sqrt t)$ 次增长之后，后续的点就都是在第一个点之上了。因此考虑对于 $\sqrt t$ 之前的点特殊考虑，对于后续的点进行贪心。

具体来说，我们对于前 $\sqrt t$ 个点跑一次 dp 的背包。对于后面的点跑一次贪心。分别求出两种的代价，合并一下即可。

时间复杂度 $O(n^2t+m\log n)$。




```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int B=25;
const int maxn=510;
const int maxm=2e5+10; 
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(ll &x,ll y){ x=x<y?x:y; }
int n,m,T,a[maxn],b[maxn]; ll ans;
ll g[maxn][B+3],f[maxm],tf[maxm];
ll S(int x){ return 1ll*(x-1)*(x-1); }
struct node{
	int a,b,t; ll V;
	void get(){ V=a+b*S(t); }
	bool operator < (const node &rhs) const { return V>rhs.V; }
}; priority_queue<node> q; ll h[maxm];
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n>>m>>T; ans=4e18;
	memset(f,0x3f,sizeof(f)); f[0]=0;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		g[i][1]=a[i]+T; q.push((node){a[i],b[i],B+1,a[i]+1ll*b[i]*S(B+1)});
		for(int j=2;j<=min(m,B);j++)
			g[i][j]=g[i][j-1]+a[i]+b[i]*S(j);
		for(int j=0;j<=min(m,i*B);j++) tf[j]=4e18;
		for(int j=0;j<=min(m,(i-1)*B);j++)
			for(int k=0;k<=min(m-j,B);k++)
				cmin(tf[j+k],f[j]+g[i][k]);
		for(int j=0;j<=min(m,i*B);j++) f[j]=tf[j];
	}
	for(int i=1;i<=m;i++){
		node z=q.top(); q.pop();
		h[i]=h[i-1]+z.V;
		z.t++; z.get(); q.push(z);
	}
	for(int i=0;i<=min(n*B,m);i++) cmin(ans,f[i]+h[m-i]);
	cout<<ans-T;
	return 0;
}
```
