稍微有点难写，又有点细节的题。

考虑相邻的空位直接填，那么没有相邻的，考虑我们如何去调整，首先由于我们要求挪动的办公室最少，考虑最优的一定是找到两个空位，然后将他们两个之间相连的办公室给调整，如下：

```
.####
<><>^
####v
##.<>
```
可以变成
```
^####
v<><>
####^
##<>v
```

于是你考虑建边，一个点 $u$ 到另一个点 $v$ 有边，意味着假设 $u$ 为空位，可以和 $u$ 在同一个办公室的位置成为新的办公室，让 $v$ 变成空位。

然后你需要找到这个图任意的最短路，于是你考虑 BFS，就是将所有空位都加入，然后一直搜每个点到空位的最短路，直到处于同一个办公室都被搜到了，就意味着我们找到了一组解，然后记录一下前驱就可以还原答案了。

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
#define int long long
#define ls(x) ((x)*2)
#define rs(x) ((x)*2+1)
#define pii pair<int,int>
#define fi first
#define se second
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=1e6+5,base=999983,Mod=998244353;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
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
int n,m;
string mp[N];
inline int getid(pii x){
	return (x.fi-1)*m+x.se;
}
inline pii GET(int x){
	return {(x-1)/m+1,(x-1)%m+1};
}
inline char get(int x){
	return mp[GET(x).fi][GET(x).se];
}
vector<int>q[N];
int fx[4]={1,0,-1,0};
int fy[4]={0,1,0,-1};
pair<int,int> nxt(pii a){
	int x=a.fi,y=a.se;
	if(mp[x][y]=='<')return {x,y+1};
	if(mp[x][y]=='>')return {x,y-1};
	if(mp[x][y]=='^')return {x+1,y};
	if(mp[x][y]=='v')return {x-1,y};
	return {-1,-1};
}
pair<pii,pii>z[N];int cnt;
inline void pei(pii x,pii y){z[++cnt]={x,y};
}
inline void work(pii x,pii y){
	
	if(x.fi==y.fi+1){
		mp[x.fi][x.se]='v';
		mp[y.fi][y.se]='^';
		return ;
	}
	if(x.fi==y.fi-1){
		mp[x.fi][x.se]='^';
		mp[y.fi][y.se]='v';
		return ;
	}
	if(x.se==y.se+1){
		mp[x.fi][x.se]='>';
		mp[y.fi][y.se]='<';
		return ;
	}
	if(x.se==y.se-1){
		mp[x.fi][x.se]='<';
		mp[y.fi][y.se]='>';
		return ;
	}
}
int lst[N];
map<pii,bool>MP;
signed main(){
//	freopen("P15777_2.in","r",stdin);
//	freopen("P15777.out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	int T=read();
	while(T--){
		n=read(),m=read();MP.clear();cnt=0;
		For(i,1,n*m) q[i].clear(),lst[i]=-2;
		
		For(i,1,n){
			cin>>(mp[i]);mp[i]=' '+mp[i];
		}bool flag=0;
		For(i,1,n)For(j,1,m){
			if(mp[i][j]=='.')
			For(t,0,3){
				if(flag) break;
				int x=i+fx[t],y=j+fy[t];
				if(x<1||y<1||x>n||y>m) continue;
				if(mp[x][y]=='.'){
					flag=1;
					work({i,j},{x,y});
					break;
				}
			}
			
		}
		if(flag){
			puts("Yes");
			For(i,1,n){
				For(j,1,m) cout<<mp[i][j];puts("");
			}continue;
		}
		For(i,1,n)For(j,1,m){
			if(mp[i][j]=='#') continue;
			For(t,0,3){
				int x=i+fx[t],y=j+fy[t];
				if(x<1||y<1||x>n||y>m) continue;
				if(mp[x][y]=='#') continue;
				if(nxt({x,y}).fi==-1) continue;
				if(getid(nxt({x,y}))!=getid({i,j})){
					if(!MP[{getid(nxt({x,y})),getid({i,j})}]){
						MP[{getid(nxt({x,y})),getid({i,j})}]=1;
						q[getid({i,j})].push_back(getid(nxt({x,y})));
//						cout<<i<<" "<<j<<" "<<nxt({x,y}).fi<<" "<<nxt({x,y}).se<<endl;
						
					}
				}
			}
		}
		queue<pii>Q;
		For(i,1,n)For(j,1,m) if(mp[i][j]=='.') Q.push({getid({i,j}),-1});
		while(!Q.empty()){
			int x=Q.front().fi,last=Q.front().se;Q.pop();
			if(lst[x]!=-2) continue;
			lst[x]=last;
//					cout<<"ADD"<<GET(x).fi<<" "<<GET(x).se<<endl;
			if(get(x)!='.'){
				if(lst[getid(nxt(GET(x)))]!=-2){
					int l=getid(nxt(GET(x)));
//					cout<<GET(x).fi<<" "<<GET(x).se<<endl;
//					cout<<GET(lst[x]).fi<<" "<<GET(lst[x]).se<<endl;
					while(1){
						if(get(lst[l])=='.'){
							pei(GET(lst[l]),nxt(GET(l)));
							break;
						}
						pei(GET(lst[l]),nxt(GET(l)));
						l=lst[l];
					}
					l=x;
					while(1){
						if(get(lst[l])=='.'){
							pei(GET(lst[l]),nxt(GET(l)));
							break;
						}
						pei(GET(lst[l]),nxt(GET(l)));
						l=lst[l];
					}
					flag=1;
					break; 
				}
			}for(auto v:q[x]){
				Q.push({v,x}); 
			}
		}
		For(i,1,cnt) work(z[i].fi,z[i].se);
		if(flag){
			puts("Yes");
			For(i,1,n){
				For(j,1,m) cout<<mp[i][j];puts("");
			}continue;
		}puts("No");
	}
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}

```
