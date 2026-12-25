#### 思路分析

recollector 来的。

首先前缀和把问题转化为 $4$ 个形如 $\sum_{i,j(i\le l,r\le j)}f(S\setminus\{i,j\})$，考虑计算它们。

先考虑 $f(S\setminus \{i\})$ 怎么做，这是比较简单的，但是直接退背包不可行，因为是取模意义下的，但可以缺一分治，单 $\log $ 内可以求完。

对于原问题，考虑猫树分治，那么考虑在 $\rm mid$ 处做背包合并，由于我们只需求出 $0$ 点的值，则是 $\mathcal{O}(m)$ 而不是平方的。


具体地，设现在区间为 $[L,R]$，我们将 $i$ 的位置分为 $[1,L)$ 和 $[L,l]$，右边同理，对于第一部分，考虑预处理出 $f_{i,j}$ 为前 $i$ 个数体积为 $j$ 的答案，再处理 $F_{i,j}$ 为前 $i$ 个点，有一个被钦定不选的数组和，那么有 $F_i\leftarrow F_{i-1}\times \{i\}+f_{i-1}$，然后用 $F_{L-1}$ 加入 $[L,mid]$ 的数，对于第二部分，考虑缺一分治，我们令初始值为 $f_{l-1}$ 然后对 $[L,mid]$ 做缺一分治最后前缀和即可，右边同理。


这样的总复杂度为 $\mathcal{O}(nm\log n^2+q\log n+qm)$，未经卡常没有通过的风险。



#### 完整代码

给出未卡常版本。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=(k);i<=(n);i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e4+10;
const int M=1e6+10;
const int K=210;
const int inf=1e18;
const int mod=1e9+7;
struct node{
	int l,r,d,id;
};
int f[N][K],g[N][K];
int sf[N][K],sg[N][K];
int gf[N][K],gg[N][K];
int kf[N][K],kg[N][K];
int n,m,q,l1,r1,l2,r2;
int a[N],b[N];
int ans[M];

struct Mod{
    int m,p;
    inline void init(int pp){
        m=((__int128)1<<64)/pp;
        p=pp;
    }
    inline int operator ()(int x){
        int r=x-((__int128(x)*m)>>64)*p;
        if (r>=p) return r-p;
        return r;
    }
}fm;

void dfs(int l,int r,int now[K],bool p){
	if (l==r){
		F(i,0,m-1){
			if (!p) kf[l][i]=now[i];
			else kg[l][i]=now[i];
		}
		return;
	}
	int mid=(l+r)>>1;
	int fnow[K];
	F(j,0,m-1) fnow[j]=now[j];
	F(i,l,mid){
		int gnow[K];
		F(j,0,m-1) gnow[j]=fnow[j],fnow[j]=0;
		F(j,0,m-1){
			gnow[j]=fm(gnow[j]);
			fnow[(j+a[i])%m]+=gnow[j];
			fnow[(j+b[i])%m]+=gnow[j];
			fnow[j]+=gnow[j];
		}
	}
	dfs(mid+1,r,fnow,p);
	F(j,0,m-1) fnow[j]=now[j];
	F(i,mid+1,r){
		int gnow[K];
		F(j,0,m-1) gnow[j]=fnow[j],fnow[j]=0;
		F(j,0,m-1){
			gnow[j]=fm(gnow[j]);
			fnow[(j+a[i])%m]+=gnow[j];
			fnow[(j+b[i])%m]+=gnow[j];
			fnow[j]+=gnow[j];
		}
	}
	dfs(l,mid,fnow,p);
}

void solve(int l,int r,vector<node>c){
	if (!(int)c.size()){
		return;
	}
	if (l==r) return;
	int mid=(l+r)>>1;
	vector<node>c1,c2;
	int h=0;
	F(i,0,(int)c.size()-1){
		if (c[i].l<=mid && mid+1<=c[i].r) h++;
	}
	if (!h){
		F(i,0,(int)c.size()-1){
			if (c[i].r<=mid) c1.pu(c[i]);
			else if (c[i].l>mid) c2.pu(c[i]);
		}
		solve(l,mid,c1);
		solve(mid+1,r,c2);
		return;
	}
	F(i,0,m-1) gf[l-1][i]=fm(sf[l-1][i]);
	F(i,0,m-1) gg[r+1][i]=fm(sg[r+1][i]);
	F(i,l-1,mid-1){
		F(j,0,m-1) gf[i+1][j]=0;
		F(j,0,m-1){
			gf[i][j]=fm(gf[i][j]);
			gf[i+1][(j+a[i+1])%m]+=gf[i][j];
			gf[i+1][(j+b[i+1])%m]+=gf[i][j];
			gf[i+1][j]+=gf[i][j];
		} 
	}
	R(i,r+1,mid+2){
		F(j,0,m-1) gg[i-1][j]=0;
		F(j,0,m-1){
			gg[i][j]=fm(gg[i][j]);
			gg[i-1][(j+a[i-1])%m]+=gg[i][j];
			gg[i-1][(j+b[i-1])%m]+=gg[i][j];
			gg[i-1][j]+=gg[i][j];
		}
	}
	dfs(l,mid,f[l-1],0);
	dfs(mid+1,r,g[r+1],1);
	F(i,0,m-1) kf[l-1][i]=0;
	F(i,0,m-1) kg[r+1][i]=0;
	F(i,l,mid){
		F(j,0,m-1) kf[i][j]=fm(kf[i][j]+kf[i-1][j]);
	}
	R(i,r,mid+1){
		F(j,0,m-1) kg[i][j]=fm(kg[i][j]+kg[i+1][j]);
	}
	F(i,0,(int)c.size()-1){
		if (c[i].r<=mid) c1.pu(c[i]);
		else if (c[i].l>mid) c2.pu(c[i]);
		else{
			if (c[i].l==0 || c[i].r==n+1) continue;
			F(j,0,m-1){
				int k=(m-j)%m;
				ans[c[i].id]+=fm(
					fm(c[i].d*(gf[mid][j]+kf[c[i].l][j]))
					*(gg[mid+1][k]+kg[c[i].r][k])
				);
			}
		}
	}
	solve(l,mid,c1);
	solve(mid+1,r,c2); 
}

signed main(){	
	ios::sync_with_stdio(0);
	cin.tie(0);
	vector<node>c;
	cin>>n>>m>>q;
	fm.init(mod);
	F(i,1,n) cin>>a[i]>>b[i];
	f[0][0]=1;
	F(i,0,n-1){
		F(j,0,m-1){
			f[i][j]=fm(f[i][j]);
			sf[i][j]=fm(sf[i][j]);
			f[i+1][(j+a[i+1])%m]+=f[i][j];
			f[i+1][(j+b[i+1])%m]+=f[i][j];
			f[i+1][j]+=f[i][j];
			sf[i+1][(j+a[i+1])%m]+=sf[i][j];
			sf[i+1][(j+b[i+1])%m]+=sf[i][j];
			sf[i+1][j]+=sf[i][j];
			sf[i+1][j]+=f[i][j]; 
		}
	}
	g[n+1][0]=1;
	R(i,n+1,2){
		F(j,0,m-1){
			g[i][j]=fm(g[i][j]);
			sg[i][j]=fm(sg[i][j]);
			g[i-1][(j+a[i-1])%m]+=g[i][j];
			g[i-1][(j+b[i-1])%m]+=g[i][j];
			g[i-1][j]+=g[i][j];
			sg[i-1][(j+a[i-1])%m]+=sg[i][j];
			sg[i-1][(j+b[i-1])%m]+=sg[i][j];
			sg[i-1][j]+=sg[i][j];
			sg[i-1][j]+=g[i][j];
		}
	}
	F(i,1,q){
		cin>>l1>>r1>>l2>>r2;
		c.pu({r1,l2,1,i});
		c.pu({l1-1,l2,-1,i});
		c.pu({r1,r2+1,-1,i});
		c.pu({l1-1,r2+1,1,i});
	} 
	solve(1,n,c);
	F(i,1,q) cout<<fm(ans[i])<<'\n';
	return 0;
}
```
