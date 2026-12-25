还好我见过这种题。

---

设 $b_i=a_i \oplus a_{i-1}$，其中 $b_1=a_1$。

发现这个操作，其实等价于交换两个 $b_i$，但是 $b_1$ 不能被交换。

也就是说，我们能够达到任意重排 $b_{2...n}$，然后根据 $b$ 生成回 $a$，并要求其单调递增（你可以选择忽略到 $b$ 中的 $0$ 项）。

当然如果你做过方差或者[这道题](https://yukicoder.me/problems/no/1209)，就可以秒发现这个性质。

然后就变得简单了。根据直觉可以发现每次从低到高遍历剩余的元素最高位，能选就选。用个 `vector` 之类的就可以维护。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define ld long double
#define ull unsigned long long
#define rep(i,n) for(register int32_t i=1;i<=(n);++i)
#define re0d(i,n,d) for(int32_t i=0;i<=(n);i+=d)
#define reb(i,n) for(int32_t i=0;i<(n);++i)
#define re0(i,n) for(int32_t i=0;i<=(n);++i)
#define re2(i,n) for(int32_t i=2;i<=(n);++i)
#define lop(i,n) for(int32_t i=(n);i;--i)
#define lob(i,n) for(int32_t i=(n);~i;--i)
#define hh(i,a,b) for(register int32_t i=(a);i<=(b);++i)
#define hp(i,a,b) for(register int32_t i=(a);i>=(b);--i)
#define pb push_back
#define eb emplace_back
#define mem(a,b) memset(a,b,sizeof a)
#define cpy(a,b) memcpy(a,b,sizeof a)
#define ppct __builtin_popcount
#define pii pair<int,int>
#define X first
#define Y second
#define FILEIN(s) freopen(s".in","r",stdin)
#define FILEOUT(s) freopen(s".out","w",stdout)
#define FILE(s) freopen(s".in","r",stdin),freopen(s".out","w",stdout)
#define ls rt<<1
#define rs rt<<1|1
#define lson l,m,ls
#define rson m+1,r,rs
#define mod wqx
#define prq priority_queue
#define mkp make_pair
#define pair32 pair<int32_t,int32_t>
#define lb lower_bound
using namespace std;
int INDEX__;
const int mod=1e9+7;
void cmax(int&a,int b){if(a<b)a=b;}
void cmin(int&a,int b){if(a>b)a=b;}
double Time(){return 1.*clock()/CLOCKS_PER_SEC;}
inline void Add(int&a,int b){((a+=b)>=mod)&&(a-=mod);}
void Del(int&a,int b){((a-=b)<0)&&(a+=mod);}
int p2w(int a){return a*a;}
int qp(int a,int b=mod-2){int s=1;a%=mod;for(;b;b>>=1,(a*=a)%=mod)if(b&1)(s*=a)%=mod;return s;}
const int N=5e5+7,INF=3e18;
struct clearablearray{
	int a[N],col[N];
	int&operator[](int x){if(col[x]!=INDEX__)col[x]=INDEX__,a[x]=0;return a[x];}
};
int b[N],a[N],n;
vector<int>fk[60];
int solve(){
	cin>>n;
	rep(i,n){
		cin>>a[i],b[i]=a[i]^a[i-1];
		if(b[i]==0&&i!=1){--i;--n;continue;}
	}
	// rep(i,n)cout<<b[i]<<"\n";
	if(n<=1)return cout<<"YES\n",0;
	reb(i,60)fk[i].clear();
	re2(i,n)fk[__lg(b[i])].pb(b[i]);
	int now=n-1,lol=b[1];
	while(now--){
		bool flag=0;
		reb(bit,60)
		if(!((1ll<<bit)&lol)&&fk[bit].size()){
			lol^=fk[bit].back();
			fk[bit].pop_back();
			flag=1;
			break;
		}
		if(!flag)return cout<<"NO\n",0;
	}
	cout<<"YES\n";
	return 0;
}
main(){
	// FILEOUT("txt");
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	int T = 1;
	cin >> T;
	while(T--)++INDEX__,solve();
	// cerr<<Time()<<'\n';
	return 0;
}
```
:::

~~怎么这么多人切了？看来这个观察的性质已经被用烂了。~~
