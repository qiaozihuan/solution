考虑到其中的一组只能有一种数，设红色集合为 $R$，蓝色集合为 $B$，若将 $B$ 中一个元素移至 $R$，则最少会让 $\gcd(R)$ 减半，当 $B$ 中增加的贡献大于 $R$ 中减少的贡献时，仅当减少后 $B$ 集合仅存在一个元素，所以一定有一个集合只存在一个元素。

为了让贡献更大，只有一个元素的集合的贡献一定要大，可以尝试把最大值放进去，其余的全部放到另一个集合，但这是不一定对的，可以想到 $[20,19,16]$，这时若放最大值则贡献为 $21$，实际上是 $19+4=23$。

那究竟可以放到第几大值呢？设第 $k$ 大值为 $a_k$，另一集合的最大公约数为 $g=\gcd(B \setminus\set{a_k} )$，当 $k>2$ 时则 $g\mid a_1,g\mid a_2$，所以贡献 $a_k+d<a_2+(a_1-a_2)=a_1$。因此，要使贡献最大一定是最大值或者次大值单独放到一个集合。

只需要维护一个 ST 表即可，维护最大值、次大值以及去掉最大值次大值之后的 GCD。

:::success[code]
```
#include<bits/stdc++.h>
#define ll long long

using namespace std;
const int N=2e5+10;
const int LOG=23;

struct node{
	ll mx,lmx,o;
}st[LOG][N];
inline node merge(node &a,node &b){
	ll v[5]={a.mx,a.lmx,b.mx,b.lmx,0};
	sort(v,v+5,[&](ll x,ll y){return x>y;});
	int m=unique(v,v+5)-v;
	ll o=__gcd(a.o,b.o);
	while(m>2){o=__gcd(o,v[m-1]);m--;}
	return {v[0],v[1],o};
}
int n,q;
int lg[N];
ll a[N];
inline ll query(int x,int y){
	int lg2=lg[y-x+1];
	node ans=merge(st[lg2][x],st[lg2][y-(1<<lg2)+1]);
	if(ans.lmx) return max(ans.mx+__gcd(ans.lmx,ans.o),ans.lmx+__gcd(ans.mx,ans.o));
	else return ans.mx*2;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	lg[0]=lg[1]=0;
	for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		st[0][i]={a[i],0ll,0ll};
	}
	for(int i=1;i<=lg[n];i++){
		for(int j=1;j<=n-(1<<i)+1;j++){
			st[i][j]=merge(st[i-1][j],st[i-1][j+(1<<(i-1))]);
		}
	}
	cin>>q;
	while(q--){
		int x,y;
		cin>>x>>y;
		cout<<query(x,y)<<'\n';
	}
	return 0;
}
```
:::
