先将操作和 $a$ 离散化，考虑根号重构，每次存下来根号个操作，每次询问我们存下来根号重构前所有操作答案，然后后面根号次操作重新跑一遍，操作的那些数的权值和个数我们需要重构的时候，看看有没有数的权值或者个数变了，这样子我们就能求出当前答案。

假设 $n,q$ 同阶，你发现这样子做是 $O(n\sqrt{n}\log n)$ 的，并不能通过，于是考虑优化，你发现时间复杂度瓶颈在于我们每根号次操作我们都需要处理出需要操作的数的个数，于是考虑在每次重构的时候直接预处理出每个询问每个需要操作的数在询问区间的个数，然后你发现由于我们只有 $\sqrt{n}$ 个询问，操作的数也只有 $\sqrt{n}$ 个，于是我们考虑使用双指针，就可以维护出每个需要操作的数在每个询问的个数。

然后还有个问题就是我们需要求出在重构前所有询问的答案，这个最暴力的方法肯定是扫描线然后用树状数组维护，但是可以发现询问只有 $\sqrt{n}$ 个，这个树状数组只需要查询 $\sqrt{n}$ 次，于是考虑将这些查询离散化，然后只需要暴力处理即可（在前一个有离散化的位置加上贡献，然后查询就是将离散化的位置中大于等于查询的位置存的贡献）。

时间复杂度：$O(n\sqrt{n})$。

## Code
```cpp
#include<bits/stdc++.h>
//#pragma GCC optimize("Ofast,no-stack-protector,unroll-loops,fast-math")
//#pragma GCC optimize(2)
//#pragma GCC optimize(3)
//#pragma GCC optimize("Ofast,unroll-loops")
//#pragma GCC target("sse,sse2,sse3,ssse3,sse4.1,sse4.2,avx,avx2,popcnt,tune=native")
//#include <immintrin.h>
//#include <emmintrin.h>
#define ls(x) (tr[x].l)
#define rs(x) (tr[x].r)
#define fi first
#define se second
#define pii pair<int,int>
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=6e5+5,base=999983,Mod=998244353;
char buf[(1<<21)+5],*p1,*p2;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
inline void Add(int &x,int y){(x=x+y+Mod)%=Mod;}
inline int read(){
	int f=0,x=0;
	char ch=getchar();
	while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return f?-x:x;
}
void print(int n){
    if(n<0){
        putchar('-');
        n*=-1;
    }
    if(n>9) print(n/10);
    putchar(n%10+'0');
}
int n,B,Q,a[N];
int type[N];
int gg[N],tot;
int z1[N],z2[N];
int qzh[N];
pii qu[N];
vector<int>q[N];
vector<pii>query[N];
int nxt[N],to[N];
bool vis[N];
int ANS[N];
int hzh[N],cnt1,cnt2; 
pii o[N];
int F[5005][5005];
int F1[5005][5005];
int F2[5005][5005];
int BK[N],z[N];
int mp[N];
int sum[N];
bool vis1[N];
bool vis2[N];
bool vis3[N];
inline void init(int I){
	For(i,1,cnt1){
		vis[qu[z1[i]].fi]^=1; 
	} cnt1=0;
	For(i,1,cnt2){
		a[qu[z2[i]].fi]=qu[z2[i]].se;
	} cnt2=0;
	For(i,1,n) nxt[a[i]]=n+1;
	Rof(i,n,1){
		 to[i]=nxt[a[i]];
		 nxt[a[i]]=i;
	}
	For(j,I,min(Q,I+B-1)){
		if(type[j]==1){
			BK[qu[j].fi]=1;
		}else if(type[j]==3){
			BK[qu[j].se]=1;
			BK[a[qu[j].fi]]=1;
		}
	}
	Rof(i,n,1)if(BK[a[i]])q[a[i]].emplace_back(i);
	//---------------------------- 
	int TOT=0;
	For(j,I,min(Q,I+B-1)){
		int l=qu[j].fi,r=qu[j].se;
		if(type[j]==2){
			o[++TOT]={l,j};
			o[++TOT]={r+1,-j};
		}
	}
	sort(o+1,o+TOT+1);
	int CNT=0;
	CNT=0;
	For(i,1,tot) vis1[i]=vis2[i]=vis3[i]=0;
	For(j,I,min(Q,I+B-1)){
		int t=TOT;
		if(type[j]==1){CNT++;
			int res=0;
			if(!vis1[qu[j].fi]){
			vis1[qu[j].fi]=1;
			for(auto v:q[qu[j].fi]){
				while(t&&o[t].fi>v){
					
					if(j<=abs(o[t].se)){
						
						if(o[t].se>=0) F[CNT][o[t].se%B]+=res;
						else F[CNT][(-o[t].se)%B]=-res;
					}
					t--;
				}
				res++;
			}
			while(t){
				if(j<=abs(o[t].se)){
					if(o[t].se>=0) F[CNT][o[t].se%B]+=res;
					else F[CNT][(-o[t].se)%B]=-res;
				}
				t--;
			}
			}
		}
	}CNT=0;
	For(j,I,min(Q,I+B-1)){
		if(type[j]==3){CNT++;
			int res=0;
			int t=TOT;
			
			if(!vis2[qu[j].se]){
				vis2[qu[j].se]=1;
				for(auto v:q[qu[j].se]){
					while(t&&o[t].fi>v){
						if(j<=abs(o[t].se)){
							if(o[t].se>=0) F1[CNT][o[t].se%B]+=res;
							else F1[CNT][(-o[t].se)%B]=-res;
						}
						t--;
					}
					res++;
				}while(t){
					if(j<=abs(o[t].se)){
						if(o[t].se>=0) F1[CNT][o[t].se%B]+=res;
						else F1[CNT][(-o[t].se)%B]=-res;
					}
					t--;
					
				}
			}
			t=TOT;res=0;
			if(!vis3[a[qu[j].fi]]){
				vis3[a[qu[j].fi]]=1;
				for(auto v:q[a[qu[j].fi]]){
					while(t&&o[t].fi>v){
						if(j<=abs(o[t].se)){
							if(o[t].se>=0) F2[CNT][o[t].se%B]+=res;
							else F2[CNT][(-o[t].se)%B]=-res;
						}
						t--;
					}
					res++;
				}while(t){
					if(j<=abs(o[t].se)){
						if(o[t].se>=0) F2[CNT][o[t].se%B]+=res;
						else F2[CNT][(-o[t].se)%B]=-res;
					}
					t--;
					
				}
			}
		}
	}
	//----------------------------------------- 
	int ss=0;
	For(j,I,min(Q,I+B-1)){
		int l=qu[j].fi,r=qu[j].se;
		if(type[j]==2){
			query[l].push_back({r+1,j});
			z[++ss]=r+1;
		}
	}
	z[++ss]=1;sort(z+1,z+ss+1);
	ss=unique(z+1,z+ss+1)-z-1;
	For(i,0,ss+1) sum[i]=0;
	z[ss+1]=n+2;
	For(i,1,ss){
		For(j,z[i],z[i+1]-1)mp[j]=i;
	}
	Rof(i,n,1){
		hzh[i]=hzh[i+1];
		if(vis[a[i]])sum[mp[to[i]]]++,hzh[i]++;
		
		for(auto v:query[i]){
			ANS[v.se]=-hzh[v.fi];
			For(j,mp[v.fi],ss) ANS[v.se]+=sum[j]; 
		}
	}
		For(j,I,min(Q,I+B-1)){
			int l=qu[j].fi,r=qu[j].se;
			if(type[j]==2){
				query[l].clear();
			}
		}
	For(j,I,min(Q,I+B-1)){
		if(type[j]==1){
			BK[qu[j].fi]=0;
			q[qu[j].fi].clear();
		}else if(type[j]==3){
			BK[qu[j].se]=0;
			BK[a[qu[j].fi]]=0;
			q[a[qu[j].fi]].clear();
			q[qu[j].se].clear();
		}
	}
}
int CNT[N],VIS[N],A[N]; 
signed main(){
//	freopen("P15094_92.in","r",stdin);
//	freopen("P15094.out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	n=read(),Q=read();
	For(i,1,n) a[i]=read(),gg[++tot]=a[i];
	For(i,1,Q){
		type[i]=read();
		if(type[i]==1){
			qu[i].fi=read();
			gg[++tot]=qu[i].fi;
		}else if(type[i]==2){
			qu[i]={read(),read()};
		}else qu[i]={read(),read()},gg[++tot]=qu[i].se;
	}sort(gg+1,gg+tot+1);
	tot=unique(gg+1,gg+tot+1)-gg-1;
	For(i,1,tot) vis[i]=1; 
	For(i,1,n) a[i]=lower_bound(gg+1,gg+tot+1,a[i])-gg;
	For(i,1,Q){
		if(type[i]==1){
			qu[i].fi=lower_bound(gg+1,gg+tot+1,qu[i].fi)-gg;
		}else if(type[i]==2);
		else qu[i].se=lower_bound(gg+1,gg+tot+1,qu[i].se)-gg;
	}
	B=(int)sqrt(Q)*5/3;B=max(B,1);
	For(i,1,Q){
		if((i-1)%B==0){
			init(i);
		}
		if(type[i]==1){
			z1[++cnt1]=i;
		}else if(type[i]==2){
			int l=qu[i].fi,r=qu[i].se;
			int ans=ANS[i];
			Rof(j,cnt1,1){
				int x=qu[z1[j]].fi;VIS[x]=vis[x];A[x]=a[x];
				CNT[x]=F[j][i%B];
			}
			Rof(j,cnt2,1){
				int x=qu[z2[j]].se;VIS[x]=vis[x];
				A[qu[z2[j]].fi]=a[qu[z2[j]].fi];
				VIS[a[qu[z2[j]].fi]]=vis[a[qu[z2[j]].fi]];
				CNT[x]=F1[j][i%B];
				CNT[a[qu[z2[j]].fi]]=F2[j][i%B];
			}
			For(i,1,cnt1){
				int x=qu[z1[i]].fi;
				VIS[x]^=1;
				if(VIS[x]&&CNT[x]) ans++;
				if(!VIS[x]&&CNT[x])ans--;
			}
			For(i,1,cnt2){
				int x=qu[z2[i]].fi,k=qu[z2[i]].se;
				if(l<=x&&x<=r){
					CNT[A[x]]--;
					if(!CNT[A[x]]&&VIS[A[x]]) ans--;
					A[x]=k;
					if(!CNT[k]&&VIS[k]) ans++;
					CNT[k]++;
				}
			}printf("%d\n",ans);
			
		}
		else z2[++cnt2]=i;
		
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}
/*
10 5
3 4 3 4 3 2 3 1 2 1
2 2 5
1 3
2 2 5
3 4 3
2 2 5
*/
```
