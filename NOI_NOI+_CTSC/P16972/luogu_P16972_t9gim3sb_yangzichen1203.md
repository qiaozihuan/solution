生成函数好题。

发现总情况数为 $C_{n-1}\times2^n$，所以计算概率等价于计算合法情况数。

对每个 $X$ 及其子树进行编号，令两棵树编号相同当且仅当其同构。

对每个编号维护 $req=\max C$，表示树内最少选点数量。

进行树形 DP，我们将其刻画成多项式形式以方便后续分析，转移为

$$f_u=(x+1)\prod_{v\in son_u}dp_v$$

$$[x^i]dp_u=\begin{cases}0&i<req_u\\ [x^i]f_u&i\ge req_u\end{cases}$$

$$ans_u=[x^\text{最小的非零位置}]dp_u$$

组合意义显然。

不妨设 $[x^i]F$ 表示 $sz_Y=i$ 的方案数，发现如果没有 $X$ 的限制，则

$$F=x\prod_{k=0}^{\infty}F^k$$

$$F=\dfrac{x}{1-F}$$

考虑 $X$，一棵树受到限制当且仅当其与某个 $X$ 同构，其限制前后为

$$\left(\prod_{v=son_u}ans_v\right)\to ans_u$$

设

$$[x^i]D=\sum_{sz_u=i}\left(ans_u-\prod_{v\in son_u}ans_v\right)$$

则修正后

$$F=\dfrac{x}{1-F}-D$$

设 $P=\dfrac{1}{1-F}$ 辅助转移，发现

$$F=xP-D$$

$$P=1+FP$$

所以

$$[x^i]F=[x^{i-1}]P-[x^i]D$$

$$[x^i]P=\sum_{j=1}^{i}F_jP_{i-j}$$

初值 $[x^0]F=0,[x^0]P=1$。

时间复杂度 $O(n^2)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define N 5000
#define MAXN (N+5)
#define Mod 998244353
namespace Math{
    inline int md(int x){
        return x>=Mod?x-Mod:x;
    }
    inline void add(int &x,int k){
        x=md(x+k);
    }
    int Pow(int x,int y){
        int ans=1;
        while(y){
            if(y&1){
                ans=1ll*ans*x%Mod;
            }
            x=1ll*x*x%Mod;
            y>>=1;
        }
        return ans;
    }
    int fra[MAXN*2],ifra[MAXN*2];
    void init(){
        fra[0]=1;
        For(i,1,N*2){
            fra[i]=1ll*fra[i-1]*i%Mod;
        }
        ifra[N*2]=Pow(fra[N*2],Mod-2);
        dFor(i,N*2-1,0){
            ifra[i]=1ll*ifra[i+1]*(i+1)%Mod;
        }
    }
    inline int C(int n,int m){
        if(m>n||m<0||n<0) return 0;
        else return 1ll*fra[n]*ifra[m]%Mod*ifra[n-m]%Mod;
    }
}
using namespace Math;
int n,k;
int tot=0;
struct Node{
    vector<int> e,dp;
    int id,sz,min,ans;
}a[MAXN];
map<vector<int>,int> mp;
int cnt=0;
int get(int u){
    vector<int> s;
    a[u].sz=1;
    for(int v:a[u].e){
        s.push_back(get(v));
        a[u].sz+=a[v].sz;
    }
    auto it=mp.find(s);
    if(it==mp.end()){
        int id=++cnt;
        mp[s]=id;
        a[u].id=id;
    }else{
        a[u].id=it->second;
    }
    return a[u].id;
}
int req[MAXN];
vector<int> root;
void dfs(int u){
    int min=0;
    vector<int> f(2,1);
    for(int v:a[u].e){
        dfs(v);
        min+=a[v].min;
        vector<int> g(f.size()+a[v].dp.size()-1,0);
        For(i,0,(int)f.size()-1){
            For(j,0,(int)a[v].dp.size()-1){
                add(g[i+j],1ll*f[i]*a[v].dp[j]%Mod);
            }
        }
        f.swap(g);
    }
    int r=req[a[u].id];
    For(i,0,r-1){
        f[i]=0;
    }
    a[u].min=max(min,r);
    a[u].ans=f[a[u].min];
    a[u].dp.swap(f);
}
bool vis[MAXN];
int D[MAXN],F[MAXN],P[MAXN];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    init();
    cin>>n>>k;
    For(t,1,k){
        int m,c;
        cin>>m>>c;
        For(u,1,m){
            int s;
            cin>>s;
            For(i,1,s){
                int v;
                cin>>v;
                a[tot+u].e.push_back(tot+v);
            }
        }
        int rt=tot+1;
        int id=get(rt);
        tot+=m;
        req[id]=max(req[id],c);
        root.push_back(rt);
    }
    for(int rt:root){
        dfs(rt);
    }
    for(int rt:root){
        int id=a[rt].id;
        if(vis[id]) continue ;
        vis[id]=1;
        int base=1;
        for(int v:a[rt].e){
            base=1ll*base*a[v].ans%Mod;
        }
        int d=md(a[rt].ans-base+Mod);
        add(D[a[rt].sz],d);
    }
    P[0]=1;
    For(i,1,n){
        F[i]=md(P[i-1]+D[i]);
        For(j,1,i){
            add(P[i],1ll*F[j]*P[i-j]%Mod);
        }
    }
    int cat=1ll*C((n-1)*2,n-1)*Pow(n,Mod-2)%Mod;
    int ans=1ll*F[n]*Pow(1ll*cat*Pow(2,n)%Mod,Mod-2)%Mod;
    cout<<ans<<'\n';
    return 0;
}
```
:::
利用多项式科技，可以进一步优化时间复杂度。

首先对于

$$F=\dfrac{x}{1-F}-D$$

$$F(1-F)=x-D(1-F)$$

$$F-F^2=x-D+DF$$

$$F^2+(D-1)F+(x-D)=0$$

$$\Delta=(D-1)^2-4(x-D)$$

$$=(D+1)^2-4x$$

$$[x^0]F=0$$

$$F=\dfrac{-(D-1)-\sqrt{\Delta}}{2}$$

用多项式 sqrt 即可做到 $O(n\log n)$。

现在瓶颈在于前面 $dp$ 的求解，我们希望在每个节点处能使用分治 NTT 以优化时间复杂度。

然而 $\sum sz$ 会达到 $O(n^2)$ 的级别，如一棵大小为 $O(n)$ 的子树上面连一条 $O(n)$ 长的链。

设 $X$ 的根为关键节点，我们对这些关键节点建虚树，由于非关键节点没有次数截断的操作，所以一条长为 $len$ 的链可以压缩成 $(1+x)^{len}$。

此时发现 $\sum sz$ 被控制在 $O(n)$ 级别了，分治 NTT 即可做到 $O(n\log^2 n)$。

:::success[Code(by ChatGPT)]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;

#define Mod 998244353
#define G 3
#define I2 499122177

inline void add(int &x,int y){
	x+=y;
	if(x>=Mod) x-=Mod;
}
int Pow(int x,int y){
	int ans=1;
	while(y){
		if(y&1) ans=1ll*ans*x%Mod;
		x=1ll*x*x%Mod;
		y>>=1;
	}
	return ans;
}

namespace Poly{

using poly=vector<int>;

void NTT(poly &a,bool inv){
	int n=a.size();
	for(int i=1,j=0;i<n;i++){
		int bit=n>>1;
		for(;j&bit;bit>>=1) j^=bit;
		j^=bit;
		if(i<j) swap(a[i],a[j]);
	}
	for(int len=2;len<=n;len<<=1){
		int wn=Pow(G,(Mod-1)/len);
		if(inv) wn=Pow(wn,Mod-2);
		for(int i=0;i<n;i+=len){
			int w=1;
			for(int j=0;j<(len>>1);j++){
				int x=a[i+j];
				int y=1ll*a[i+j+(len>>1)]*w%Mod;
				a[i+j]=x+y;
				if(a[i+j]>=Mod) a[i+j]-=Mod;
				a[i+j+(len>>1)]=x-y;
				if(a[i+j+(len>>1)]<0) a[i+j+(len>>1)]+=Mod;
				w=1ll*w*wn%Mod;
			}
		}
	}
	if(inv){
		int iv=Pow(n,Mod-2);
		for(int &x:a) x=1ll*x*iv%Mod;
	}
}

poly Mul(poly a,poly b,int lim=-1){
	if(a.empty()||b.empty()) return {};
	int need=a.size()+b.size()-1;
	if(lim!=-1) need=min(need,lim);
	if(1ll*a.size()*b.size()<=256){
		poly c(need);
		for(int i=0;i<(int)a.size()&&i<need;i++){
			int up=min((int)b.size(),need-i);
			for(int j=0;j<up;j++){
				c[i+j]=(c[i+j]+1ll*a[i]*b[j])%Mod;
			}
		}
		return c;
	}
	int n=1;
	while(n<(int)a.size()+(int)b.size()-1) n<<=1;
	a.resize(n);
	b.resize(n);
	NTT(a,0);
	NTT(b,0);
	For(i,0,n-1){
		a[i]=1ll*a[i]*b[i]%Mod;
	}
	NTT(a,1);
	a.resize(need);
	return a;
}

poly Inv(const poly &a,int n){
	poly r(1,Pow(a[0],Mod-2));
	for(int m=1;m<n;m<<=1){
		int len=min(m<<1,n);
		poly f(len);
		For(i,0,min(len,(int)a.size())-1){
			f[i]=a[i];
		}
		poly t=Mul(f,r,len);
		t.resize(len);
		t[0]=(2-t[0]+Mod)%Mod;
		For(i,1,len-1){
			if(t[i]) t[i]=Mod-t[i];
		}
		r=Mul(r,t,len);
		r.resize(len);
	}
	return r;
}

poly Sqrt(const poly &a,int n){
	poly r(1,1);
	for(int m=1;m<n;m<<=1){
		int len=min(m<<1,n);
		poly f(len);
		For(i,0,min(len,(int)a.size())-1){
			f[i]=a[i];
		}
		poly ir=Inv(r,len);
		poly t=Mul(f,ir,len);
		t.resize(len);
		r.resize(len);
		For(i,0,len-1){
			r[i]=1ll*(r[i]+t[i])*I2%Mod;
		}
	}
	return r;
}

poly Product(vector<poly> &a,int l,int r){
	if(l==r) return move(a[l]);
	int mid=(l+r)>>1;
	poly L=Product(a,l,mid);
	poly R=Product(a,mid+1,r);
	return Mul(move(L),move(R));
}

}

struct Node{
	vector<int> e;
	int id=0;
	int sz=0;
};

vector<Node> tr(1);

map<vector<int>,int> mp;

vector<int> shpSz(1);
vector<int> req(1);
vector<int> rep(1,-1);

int scnt=0;

int getId(int u){
	vector<int> s;
	tr[u].sz=1;
	for(int v:tr[u].e){
		s.push_back(getId(v));
		tr[u].sz+=tr[v].sz;
	}
	auto it=mp.find(s);
	if(it==mp.end()){
		int id=++scnt;
		mp.emplace(move(s),id);
		shpSz.push_back(tr[u].sz);
		req.push_back(0);
		rep.push_back(-1);
		return tr[u].id=id;
	}
	return tr[u].id=it->second;
}

vector<vector<int>> son;

void collect(int u,int rt){
	for(int v:tr[u].e){
		int id=tr[v].id;
		if(req[id]){
			son[rt].push_back(id);
		}else{
			collect(v,rt);
		}
	}
}

int main(){

	ios::sync_with_stdio(0);
	cin.tie(0);

	int n,k;
	cin>>n>>k;

	int tot=0;

	For(t,1,k){

		int m,c;
		cin>>m>>c;

		int off=tot;

		tr.resize(tot+m+1);

		For(i,1,m){

			int s;
			cin>>s;

			while(s--){
				int v;
				cin>>v;
				tr[off+i].e.push_back(off+v);
			}

		}

		tot+=m;

		int rt=off+1;
		int id=getId(rt);

		req[id]=max(req[id],c);

		if(rep[id]==-1){
			rep[id]=rt;
		}

	}

	int FN=max(2*n+5,tot+5);

	vector<int> fac(FN),ifac(FN);

	fac[0]=1;

	For(i,1,FN-1){
		fac[i]=1ll*fac[i-1]*i%Mod;
	}

	ifac[FN-1]=Pow(fac[FN-1],Mod-2);

	dFor(i,FN-1,1){
		ifac[i-1]=1ll*ifac[i]*i%Mod;
	}

	auto C=[&](int x,int y)->int{
		if(y<0||y>x) return 0;
		return 1ll*fac[x]*ifac[y]%Mod*ifac[x-y]%Mod;
	};

	son.resize(scnt+1);

	vector<int> ids;

	For(id,1,scnt){

		if(!req[id]) continue;

		ids.push_back(id);

		collect(rep[id],id);

	}

	sort(ids.begin(),ids.end(),[&](int x,int y){
		return shpSz[x]<shpSz[y];
	});

	vector<Poly::poly> dp(scnt+1);

	vector<int> omega(scnt+1);
	vector<int> g(scnt+1,1);

	vector<int> D(n+1);

	for(int id:ids){

		int r=shpSz[id];

		int sumw=0;
		int base=1;

		for(int v:son[id]){

			r-=shpSz[v];

			sumw+=omega[v];

			base=1ll*base*g[v]%Mod;

		}

		vector<Poly::poly> fs;

		Poly::poly bin(r+1);

		For(i,0,r){
			bin[i]=C(r,i);
		}

		fs.push_back(move(bin));

		for(int v:son[id]){
			fs.push_back(dp[v]);
		}

		Poly::poly q=
			Poly::Product(fs,0,(int)fs.size()-1);

		q.resize(shpSz[id]+1);

		For(i,0,req[id]-1){
			q[i]=0;
		}

		omega[id]=max(req[id],sumw);

		g[id]=q[omega[id]];

		dp[id]=move(q);

		if(shpSz[id]<=n){

			int d=g[id]-base;

			if(d<0) d+=Mod;

			add(D[shpSz[id]],d);

		}

	}

	Poly::poly B(n+1);

	B[0]=1;

	For(i,1,n){
		if(D[i]){
			B[i]=Mod-D[i];
		}
	}

	Poly::poly A=
		Poly::Mul(B,B,n+1);

	A.resize(n+1);

	if(n>=1){
		A[1]-=4;
		if(A[1]<0) A[1]+=Mod;
	}

	Poly::poly S=
		Poly::Sqrt(A,n+1);

	Poly::poly H(n+1);

	H[0]=1ll*(1-S[0]+Mod)*I2%Mod;

	For(i,1,n){

		int x=D[i]-S[i];

		if(x<0) x+=Mod;

		H[i]=1ll*x*I2%Mod;

	}

	int m=n-1;

	int cat=
		1ll*C(2*m,m)
		*Pow(m+1,Mod-2)%Mod;

	int den=
		1ll*cat
		*Pow(2,n)%Mod;

	cout
		<<1ll*H[n]
		*Pow(den,Mod-2)%Mod
		<<'\n';

	return 0;
}
```

:::
