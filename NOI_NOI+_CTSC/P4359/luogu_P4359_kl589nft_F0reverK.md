### 思路

观察数据范围发现 $K$ 只有 $8\times10^5$，从大往小枚举 $N$ - 伪光滑数显然是可行的。

考虑如何做到补充不漏地枚举，考虑开一个优先队列贪心地维护当前最大的 $N$ - 伪光滑数、其最大质因子、幂次、下个可能的次小伪光滑数的最大质因子，每次取出当前最大的伪光滑数，把其最大的质因子除掉一个并乘上一个较小的质因子放入优先队列。

由于 $a_k<128$，最多只有 $31$ 个质因子，时间可以接受。

### AC Code

```cpp
#include<bits/stdc++.h>
//#pragma GCC optimize("Ofast")
bool M1;
#define look_memory cerr<<abs(&M2-&M1)/1024.0/1024<<" MB\n"
#define look_time cerr<<(clock()-Time)*1.0/CLOCKS_PER_SEC<<'\n'
#define File(x) freopen(x".in","r",stdin);freopen(x".out","w",stdout)
#define int long long
using namespace std;
namespace FreedomKing_qwq{};
using namespace FreedomKing_qwq;
const int N=3e5+5,mN=1e2+5,mod=1e9+7;
namespace FreedomKing_qwq{
#define lowbit(_) (_&-_) 
	struct Tree{
		int tree[N];
		inline void add(int x,int j){
			for(int i=1;i<=x;i+=lowbit(i)) tree[i]+=j;
			return;
		}
		inline int query(int x){
			int ans=0;
			for(int i=x;i>1;i-=lowbit(i)) ans+=tree[i];
			return ans;
		}
	};
	struct Dset{
		int fa[N];
		inline void init(int x){
			for(int i=1;i<=x;i++) fa[i]=i;
			return;
		}
		inline int find(int x){
			return (fa[x]==x?x:fa[x]=find(fa[x]));
		}
		inline void update(int x,int y){
			x=find(x);y=find(y);
			fa[y]=x;
			return;
		}
	};
#define lc (p<<1)
#define rc (p<<1|1)
	inline int qread(){
#define qr qread()
		int x=0,c=getchar(),t=1;
		while(c<'0'||c>'9'){
			t^=(c=='-');
			c=getchar();
		}
		while(c>='0'&&c<='9'){
			x=(x<<3)+(x<<1)+c-'0';
			c=getchar();
		}
		return (t?x:-x);
	}	
	inline void qwrite(int x){
#define qw(_) qwrite(_)
#define qws(_) qw(_),putchar(' ')
#define qwe(_) qw(_),putchar('\n')
		if(x<0) x=-x,putchar('-');
		if(x>9) qwrite(x/10);
		putchar(x%10+'0');
		return;
	}
	inline int qpow(int x,int p,int mod){
		x=(p?x:1);
		mod=(mod?mod:LONG_LONG_MAX);
		int t=1;
		while(p>1){
			if(p&1) t=(t*x)%mod;
			x=(x*x)%mod;
			p>>=1;
		}
		return (x*t)%mod;
	}
	inline int gcd(int x,int y){return (x%y==0?y:gcd(y,x%y));}
	inline int lcm(int x,int y){return (x/gcd(x,y)*y);}
	inline int abss(int x){return (x>=0?x:-x);}
}
const int prime[]={0,2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97,101,103,107,109,113,127};
struct node{
	int val,maxn,p,x;
	inline bool operator<(const node qwq)const{return val<qwq.val;}
};
priority_queue<node>pq;
bool M2;signed main(){
	int n=qr,k=qr;
	for(int i=1;i<=31;i++){
		int cnt=prime[i];
		for(int j=1;cnt<=n;j++){
			pq.push({cnt,prime[i],j,i-1});
			cnt*=prime[i];
		}
	}
	while(k--){
		node cnt=pq.top();
		pq.pop();
		if(!k) return qw(cnt.val),0;
		if(cnt.p>1) for(int i=1;i<=cnt.x;i++) pq.push({cnt.val/cnt.maxn*prime[i],cnt.maxn,cnt.p-1,i});
	}
	return 0;
}
```
