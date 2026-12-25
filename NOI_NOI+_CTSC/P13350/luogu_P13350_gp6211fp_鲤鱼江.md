这种题不是最多评蓝吗？

大常数线性做法，不依赖随机性质但是要求一次乘法逆元。如果不随机不确定会不会被卡。

考虑条件概率定义是：$P(A| B)=\frac{P(AB)}{P(B)}$。

考虑 $P(B)$ 咋求，用 $f_{i,0/1/2/3}$ 表示第 $i$ 个点的为 $aa,aA,Aa,AA$ 且子树内的点满足条件的概率。

直接树形 DP 一下就好了，考虑 $P(AB)$ 是什么。

就是我们钦定节点 $i$ 是某个状态，然后要求根的 DP 值。

由于数据随机，直接每次钦定完之后更新 $i$ 到根的链就是 $O(n\log n)$ 的，但是这样太菜了。

考虑使用倒推贡献系数，具体地，设 $gx_{i,j}$ 表示如果 $f_{i,j}=1$，根的 DP 值是多少，再从上往下 DP 一下贡献系数就行，$O(n)$。

```
#include<bits/stdc++.h>

using namespace std;

namespace Fread {
	const int SIZE=1<<21;char buf[SIZE],*S,*T;
	inline char getchar() {if(S==T){T=(S=buf)+fread(buf,1,SIZE,stdin);if(S==T)return '\n';}return *S++;}
}
namespace Fwrite {
	const int SIZE=1<<21;
	char buf[SIZE],*S=buf,*T=buf+SIZE;
	inline void flush(){fwrite(buf,1,S-buf,stdout);S=buf;}
	inline void putchar(char c){*S++=c;if(S==T)flush();}
	struct POPOSSIBLE{~POPOSSIBLE(){flush();}}ztr;
}
#define getchar Fread :: getchar
#define putchar Fwrite :: putchar
namespace Fastio{
	struct Reader{
	    template<typename T>
    	Reader& operator >> (T& x) {
        	char c=getchar();T f=1;
        	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}x=0;
        	while(c>='0'&&c<='9'){x=x*10+(c-'0');c=getchar();}x*=f;
	        return *this;
    	}
	    Reader(){}
	}cin;
	struct Writer{
	    template<typename T>
	    Writer& operator << (T x) {
	        if(x==0){putchar('0');return *this;}
	        if(x<0){putchar('-');x=-x;}
	        static int sta[45];int top=0;
	        while(x){sta[++top]=x%10;x/=10;}
	        while(top){putchar(sta[top]+'0');--top;}
	        return *this;
    	}
    	Writer& operator << (char c) {putchar(c);return *this;}
    	Writer(){}
	}cout;
}
#define cin Fastio :: cin
#define cout Fastio :: cout

const int N=1e6+10,mod=1e9+7,inv4=(mod+1)/4;
struct modint {
    int val;
    static int norm(const int& x) { return x < 0 ? x + mod : x; }
    inline int Mod(int x){return x>=mod?x-mod:x;}
    modint inv() const {
        int a = val, b = mod, u = 1, v = 0, t;
        while (b > 0) t = a / b, swap(a -= t * b, b), swap(u -= t * v, v);
        return modint(u);
    }
    modint expow(int y){
    	modint res=1,x=val;
    	for(;y;y>>=1,x*=x) if(y&1) res*=x;
    	return res;
	}
    modint() : val(0) {}
    modint(const int& m) : val(norm(m)) {}
    modint(const long long& m) : val(norm(m % mod)) {}
    modint operator-() const { return modint(norm(-val)); }
    modint& operator+=(const modint& o) { return val = Mod(val + o.val), *this; }
    modint& operator-=(const modint& o) { return val = norm(1ll * val - o.val), *this; }
    modint& operator*=(const modint& o) { return val = static_cast<int>(1ll * val * o.val % mod), *this; }
    modint operator-(const modint& o) const { return modint(*this) -= o; }
    modint operator+(const modint& o) const { return modint(*this) += o; }
    modint operator*(const modint& o) const { return modint(*this) *= o; }
	friend std::ostream& operator<<(std::ostream& os, const modint a) { return os << a.val; }
}f[N][4],p,g[N][4],gx[N][4];
int n,L[N],R[N],op[N],ct[N],rt,a,b,T;

inline void maintain(int x){
	if(op[x]==2) return ;
	if(T){
		if(!op[x]) f[x][1]=f[x][2]=f[x][3]=0;
		else f[x][0]=0;
	}else {
		if(!op[x]) f[x][0]=0;
		else f[x][1]=f[x][2]=f[x][3]=0;
	}
}
inline void init(int x){
	for(int v:{0,1,2,3}) g[x][v]=1;
	if(op[x]==2) return ;
	if(T){
		if(!op[x]) g[x][1]=g[x][2]=g[x][3]=0;
		else g[x][0]=0;
	}else {
		if(!op[x]) g[x][0]=0;
		else g[x][1]=g[x][2]=g[x][3]=0;
	}
}
void DP(int x){
	if(!L[x]){
		f[x][0]=(-p+1)*(-p+1);
		f[x][1]=f[x][2]=(-p+1)*p;
		f[x][3]=p*p;
		return maintain(x);
	}
	DP(L[x]);DP(R[x]);int u=L[x],v=R[x];
	for(int v:{0,1,2,3}) f[x][v]=0;
	for(int l:{0,1,2,3}) for(int r:{0,1,2,3}){
		modint w=f[u][l]*f[v][r]*inv4;
		f[x][(l&2)|(r&1)]+=w;
		f[x][(l&1)<<1|(r&1)]+=w;
		f[x][(l&2)|((r&2)>>1)]+=w;
		f[x][(l&1)<<1|((r&2)>>1)]+=w;
	}
	maintain(x);
}
void dfs(int x){//倒推贡献系数 
	for(int v:{0,1,2,3}) gx[x][v]*=g[x][v];
	if(!L[x]) return ;
	int u=L[x],v=R[x];
	for(int l:{0,1,2,3}) for(int r:{0,1,2,3}){
		gx[u][l]+=gx[x][(l&2)|(r&1)]*f[v][r]*inv4;
		gx[v][r]+=gx[x][(l&2)|(r&1)]*f[u][l]*inv4;
		gx[u][l]+=gx[x][(l&1)<<1|(r&1)]*f[v][r]*inv4;
		gx[v][r]+=gx[x][(l&1)<<1|(r&1)]*f[u][l]*inv4;
		gx[u][l]+=gx[x][(l&2)|((r&2)>>1)]*f[v][r]*inv4;
		gx[v][r]+=gx[x][(l&2)|((r&2)>>1)]*f[u][l]*inv4;
		gx[u][l]+=gx[x][(l&1)<<1|((r&2)>>1)]*f[v][r]*inv4;
		gx[v][r]+=gx[x][(l&1)<<1|((r&2)>>1)]*f[u][l]*inv4;
	}
	dfs(L[x]);dfs(R[x]);
}

int main(){
	cin>>n>>T>>a>>b;p=modint(b).inv()*a;
	for(int i=1;i<=n;++i) cin>>op[i]>>L[i]>>R[i],++ct[L[i]],++ct[R[i]],(op[i]<2)&&(op[i]^=1);
	for(int i=1;i<=n;++i) if(!ct[i]) rt=i;
	DP(rt);modint P=f[rt][0]+f[rt][1]+f[rt][2]+f[rt][3];
	P=P.inv();for(int i=1;i<=n;++i) init(i);
	for(int v:{0,1,2,3}) gx[rt][v]=1;
	dfs(rt);
	for(int i=1;i<=n;++i){
		cout<<(f[i][3]*gx[i][3]*P).val<<' ';
		cout<<((f[i][1]*gx[i][1]+f[i][2]*gx[i][2])*P).val<<' ';
		cout<<(f[i][0]*gx[i][0]*P).val<<' ';
		cout<<'\n';
	}
	return 0;
}
```
