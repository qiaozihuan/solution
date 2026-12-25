upd 26.5.6: 修复了几处笔误。

---

同余最短路好题一道。

由于询问的 $V$ 很大，一个符合直觉的想法是将性价比最大的物品作为基准物品，也即满足 $\frac cv$ 最大。令基准物品体积为 $m$，价值为 $w$。我们的策略就是拼到一定程度后，就一直用基准物品一劳永逸。下文默认第一步拼凑出来的体积小于询问的体积，最后再解释为什么。

所以现在的问题是，对于处于相同剩余系的几种（不妨设为两种）方案 $(V_1,C_1),(V_2,C_2)$，其中 $V_1\equiv V_2 \pmod m$，哪个方案更好。

我们不妨列一列式子，设此时询问的体积为 $V$（当然 $V\equiv V_1\equiv V_2 \pmod m$），对于第一种方案价值为 $C_1+\frac {V-V_1}{m} \times w$，第二种方案价值为 $C_2+\frac{V-V_2}{m} \times w$。不难发现对于相同剩余系的一些方案，$C+\lfloor\frac{V}m\rfloor $ 最大的 $(V,C)$ 一定更优。

那么我们跑同余最短路的每条边即为：$p\rightarrow (p+v_i)\mod m$，边权为 $c_i-\lfloor \frac{p+v_i}{m}\rfloor \times w$。边权可以根据上面推的式子理解，最后显然是求最长路。

到此，整个题目的算法就讲完了。但是为什么求出最优方案种的体积一定小于询问的体积呢？由于 $\frac wm$ 最大，因此最短路不可能出现正环（否则就可以用若干个物品替换基准物品，矛盾）。这意味着最短路就不会经过相同的点，也即至多经过 $m$ 个点，配合 $\max v_i\le 10^5,m\le 10^5,V\ge 10^{11}$，得到 $V>m\times (\max v_i)$。

希望对大家有帮助！如果有任何笔误，疑问或想法，请私信笔者😜😜😜

``` cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define int long long
#define pii pair<int,int>
#define fr first
#define sc second
#define mkp make_pair
#define gtc getchar
#define ptc putchar
#define dbug puts("owo");
#define lsrt rt<<1
#define rsrt rt<<1|1
#define root 1,1,n
ll read(){
	ll x=0,f=1;char ch=gtc();
	while(ch<48||ch>57) {if(ch=='-') f=-1; ch=gtc();}
	while(ch>=48&&ch<=57) x=x*10+ch-48,ch=gtc();
	return x*f;
}
void write(ll x){
	if(x<0) x=-x,ptc('-');
	if(x>9) write(x/10);
	ptc(x%10+'0');
}
inline void printsp(ll x){write(x),ptc(' ');}
inline void println(ll x){write(x),ptc('\n');}
const int maxn=1e5+5,inf=1e18;
int n,q,v[55],c[55],dis[maxn],vis[maxn]; 


signed main(){
	n=read(),q=read();
	int m=1,w=0;
	for(int i=1;i<=n;i++){
		v[i]=read(),c[i]=read();
		if(m*c[i]>w*v[i])
			m=v[i],w=c[i]; 
	}
	memset(dis,-0x3f,sizeof(dis));
	dis[0]=0;
//	cout<<m<<" "<<w<<" owo\n";
	for(int i=1;i<=n;i++){
//		cout<<i<<" ::\n";
		int d=__gcd(v[i],m);	
		for(int st=0;st<d;st++){ 
//			cout<<st<<" stst\n"; 
			int len=m/__gcd(v[i],m);
			vector<int> vc;
			for(int j=0;j<len;j++)
				vc.push_back((st+j*v[i])%m);
			for(int r=0;r<2;r++)
				for(int j=0;j<len;j++){
					int now=vc[j],nxt=vc[(j+1)%len];
//					cout<<j<<" "<<now<<" "<<nxt<<" kkk\n";
					dis[nxt]=max(dis[nxt],dis[now]+c[i]-(now+v[i])/m*w);
				}
		}
	}
//	cout<<dis[20]<<" d20"; 
	while(q--){
		int V=read();
		if(dis[V%m]<-1e17) puts("-1");
		else println(dis[V%m]+V/m*w);
	} 
	return 0;
} 
```
