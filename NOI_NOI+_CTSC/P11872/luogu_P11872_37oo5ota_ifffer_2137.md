### 题意
单点改全局加 $1$ 全局 xor。
### 分析
01-trie 板子，oi-wiki 上有相关介绍。

  考虑直接 01-trie 比较难实现的只有全局加 $1$，由于加 $1$ 的特殊性，本质只需要找到极长后缀 $1$，所以我们考虑反转所有数字，这样就变成了极长前缀 $1$，在 trie 上就比较好做了，直接交换左右儿子单侧递归下去。

实现参考了 oi-wiki，维护每条边被经过的次数和子树 xor。

@IceKylin 暴力循环展开/指令集都通过了此题，根本不是人。
### 代码

```cpp
//From: ifffer_2137
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
using ull=unsigned long long;
using pii=pair<int,int>;
#define mkpr make_pair
#define x first
#define y second
#define popcnt __builtin_popcountll
inline int read(){
	char ch=getchar();int x=0,w=1;
	while(ch<'0'||ch>'9'){if(ch=='-')w=0;ch=getchar();}
	while(ch>='0'&&ch<='9')x=x*10+(ch^48),ch=getchar();
	return w?x:-x;
}
template<class T1,class T2>inline bool Cmn(T1 &x,T2 y){return y<x?x=y,1:0;}
template<class T1,class T2>inline bool Cmx(T1 &x,T2 y){return y>x?x=y,1:0;}
template<class T>inline void Dbg(T *a,int l,int r){for(int i=l;i<=r;i++)cout<<a[i]<<' ';cout<<'\n';}
mt19937 rnd(time(NULL));
constexpr int inf=0x3f3f3f3f;
constexpr int maxn=1e5+5;
constexpr int maxm=5e3+5;
constexpr int mod=998244353;
constexpr int base=2137;
constexpr int V=1e9;
constexpr int H=18;
constexpr int W=20;
constexpr int Z=26;
constexpr double eps=1e-9;
inline int Redu(int x){return x-(x>=mod)*mod;}
inline void Add(int &x,int y){x=x+y-(x+y>=mod)*mod;}
inline void _Add(int &x,ll y){x=(x+y)%mod;}
inline void Del(int &x,int y){x=x-y+(x-y<0)*mod;}
inline void _Del(int &x,ll y){x=(x-y)%mod;x+=(x<0)*mod;}
inline int Mul(int x,int y){return 1ll*x*y%mod;}
inline int Pow(int a,int x){int s=1;for(;x;x>>=1,a=1ll*a*a%mod)if(x&1)s=1ll*s*a%mod;return s;}
bool Mem1;
int n,q,t;
int a[maxn];
class Bit_Trie{
private:
	int ch[maxn*W*2][2],w[maxn*W*2],val[maxn*W*2];
	int tot;
public:
	int rt;
	void init(){rt=tot=0;}
	void pushup(int u){
		w[u]=val[u]=0;
		if(ch[u][0]) w[u]^=w[ch[u][0]],val[u]^=val[ch[u][0]]<<1;
		if(ch[u][1]) w[u]^=w[ch[u][1]],val[u]^=(val[ch[u][1]]<<1)|(w[ch[u][1]]);
	}
	void insert(int &u,int x,int d){
		if(!u) u=++tot;
		w[u]^=1;
		if(d<0) return;
		insert(ch[u][x&1],x>>1,d-1);
		pushup(u);
	}
	void erase(int u,int x,int d){
		if(!u) return;
		w[u]^=1;
		if(d<0) return;
		erase(ch[u][x&1],x>>1,d-1);
		pushup(u);
	}
	void add(int u){
		if(!u) return;
		swap(ch[u][0],ch[u][1]);
		add(ch[u][0]);
		pushup(u);
	}
	int query(){return val[rt];}
}tr;
void Init(){}
void Clear(){}
void Mymain(){
	Clear();
	n=read(),q=read();
	for(int i=1;i<=n;i++) tr.insert(tr.rt,a[i]=read(),W-1);
	while(q--){
		int op=read();
		if(op==0){
			int x=read(),k=read();
			tr.erase(tr.rt,a[x]+t,W-1),tr.insert(tr.rt,k,W-1);
			a[x]=k-t;
		}else if(op==1){
			tr.add(tr.rt);
			t++;
		}else{
			cout<<tr.query()<<'\n';
		}
	}
}
bool Mem2;
signed main(){
	#ifdef LOCAL
	assert(freopen("data.in","r",stdin));
	assert(freopen("test.out","w",stdout));
	#endif
	cin.tie(0),cout.tie(0);
	Init();int _=1;
	while(_--) Mymain();
	cerr<<"Time: "<<1000.0*clock()/CLOCKS_PER_SEC<<" ms\n";
	cerr<<"Memory: "<<(&Mem1-&Mem2)/1024.0/1024.0<<" MB\n";
	return 0;
}
```
